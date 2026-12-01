# Kernel Image Signing

The kernel image (`vmlinuz` on x86, `Image` on arm64) is the most privileged piece of software on the system. Once it starts executing, it has complete control — it manages all memory, all devices, all processes. If an attacker replaces the kernel image on disk with a malicious one, and the system boots it without verification, every security mechanism that the kernel is supposed to enforce becomes meaningless.

Verifying the kernel's authenticity before execution is therefore critical — and to understand how that verification works, we first need to look at what the kernel image actually *is* at the file-format level.

## The EFI Stub Kernel Image as a PE/COFF Binary

We saw in the [Secure Boot guide](01_secure_boot.md#the-pecoff-format) that UEFI executables (`.efi` files) use the PE/COFF format. The Linux kernel is no exception — when built with `CONFIG_EFI_STUB=y` (which virtually all distribution kernels enable), the kernel image gets a valid PE/COFF header, making it a native EFI application that firmware can load directly.

> **Note:** Not every kernel build artifact is a PE/COFF binary. The uncompressed `vmlinux` is an ELF binary. It is the final bootable images — `bzImage`/`vmlinuz` on x86 and `Image` on arm64 — that carry PE/COFF headers when the EFI stub is enabled.

When the kernel is signed, the signature is embedded in the binary's **Attribute Certificate Table** — a designated area within the PE format for storing cryptographic signatures (specifically, PKCS#7 signed data — a standard format for bundling cryptographic signatures with signer certificates). **Authenticode** is Microsoft's code-signing standard for PE executables; it defines how the signature is computed and stored.

Authenticode computes a cryptographic hash of the PE image according to the PE/COFF image-hashing rules: sections are hashed in order, and the **checksum field**, the **Certificate Table directory entry**, and the **Attribute Certificate Table** itself are excluded from the calculation. This design allows a digital signature to be embedded into the binary without invalidating the image digest.

## Who Verifies the Kernel

There is no single answer to "who verifies the kernel." It depends on which boot path the system uses — these paths are introduced in the [Secure Boot guide](01_secure_boot.md#after-bds-the-bootloader-handoff). The table below summarizes the signing format and trust anchors for each:

| Path  | Components           | Who Verifies the Kernel                   | Signature Format | Trust Anchors | Initramfs Covered? |
|-------|----------------------|-------------------------------------------|---|---|---|
| **A** | firmware → shim → GRUB → kernel | shim (GRUB delegates to shim)             | PE Authenticode | UEFI **db**, shim's embedded cert, **MOK** | No (separate file) |
| **B** | firmware → GRUB → kernel        | GRUB (GPG) and/or firmware (Authenticode) | GPG detached and/or PE Authenticode | GPG key embedded in GRUB; UEFI **db** if Secure Boot is active | Possible (with GRUB GPG config) |
| **C** | firmware → EFI stub kernel      | UEFI firmware                             | PE Authenticode | UEFI **db** | No (separate file or none) |

### Path A: Common Distribution Path (firmware → shim → GRUB → kernel)

This is the path used by most Linux distributions, including Ubuntu, Fedora, and SUSE. The firmware loads [shim](01_secure_boot.md#the-shim-bootloader) — a small, special-purpose bootloader signed by Microsoft. shim then loads **GRUB** (signed by the distribution), and GRUB loads the **Linux kernel**.

When GRUB loads the kernel, the cryptographic verification is performed by **shim**, not by GRUB itself. How this delegation works has evolved over time:

- **Older shim versions** — GRUB explicitly calls shim's verification through the **shim_lock protocol**, a shim-specific interface.

- **shim 16.1 and later** — shim overrides the UEFI system table's `LoadImage()`/`StartImage()` functions with its own implementations. GRUB simply calls the standard UEFI image services, and shim transparently intercepts and verifies the image — no shim-specific code is needed in GRUB.

Both mechanisms remain relevant because distributions ship different shim and GRUB versions. shim checks the kernel's Authenticode signature against three trust sources:

1. The UEFI Secure Boot database (**db**)
2. shim's own embedded certificate (the distribution's signing key)
3. The Machine Owner Key list (**MOK**) — user-enrolled keys stored via `mokutil`

However, a valid signature alone does not guarantee acceptance. shim also enforces **revocation policies** — even a correctly signed image is rejected if it matches an entry in:

- **dbx** — firmware-level revocation list
- **MOKX** — owner-defined revocation list
- **SBAT** — component-generation-based revocation (revokes entire classes of outdated bootloaders/kernels)

If the kernel passes both signature verification and revocation checks, it loads. Otherwise, the boot fails.

> **What about grub.cfg and the initramfs?** shim only verifies the **kernel**. It does not check `grub.cfg`, the initramfs, or other files that GRUB loads. This is a [known gap](#the-initramfs-gap) in the boot chain. Two approaches address it: [GRUB's GPG file verification](#grubs-gpg-file-verification) can independently verify every file GRUB loads, and [Unified Kernel Images (UKIs)](#the-solution-unified-kernel-images-ukis) bundle everything into a single signed binary.

### Path B: Custom Secure Boot Keys (firmware → GRUB → kernel)

On systems where the owner has enrolled their own Secure Boot keys in the firmware's **db**, the firmware can verify **GRUB directly** — no shim needed. This path is common in security-conscious environments (Gentoo, Arch with custom keys, enterprise appliances) where the machine owner controls the entire key hierarchy.

In the simplest version of this path — assuming a Secure Boot–compatible GRUB build that loads the kernel through the standard UEFI `LoadImage()`/`StartImage()` services — the firmware performs all verification:

```
Firmware verifies GRUB (Authenticode against db) → runs GRUB
    │
    ▼
GRUB loads grub.cfg, initramfs, etc.          ← no verification
    │
    ▼
GRUB calls LoadImage() to load the kernel
    │
    └── Firmware checks: kernel's embedded       ← firmware's check
        Authenticode signature against db
    │
    ▼
Kernel runs
```

The firmware verifies two things: GRUB's Authenticode signature (before running it) and the kernel's Authenticode signature (when GRUB calls `LoadImage()`). The kernel is protected — an attacker cannot replace it without the firmware rejecting the boot.

However, the firmware only checks EFI executables loaded through `LoadImage()`. It does not authenticate ordinary data files that GRUB reads from disk — `grub.cfg`, the initramfs, and separate microcode images remain unverified. This is the same [unverified-files gap](#the-initramfs-gap) as in Path A. See [GRUB's GPG File Verification](#grubs-gpg-file-verification) for how to close it.

### Path C: Direct EFI Stub Kernel (firmware → kernel)

As described [above](#the-efi-stub-kernel-image-as-a-pecoff-binary), an EFI stub kernel is a valid EFI application on its own. This means it can be placed directly on the EFI System Partition (ESP) and registered as a UEFI boot entry, with no bootloader in between. When the system powers on, the firmware loads the kernel and verifies it directly against the Secure Boot database (**db**), exactly as it would for any other EFI application.

Because there is no shim in this path, the firmware must already trust the kernel. This can happen in two ways: the kernel is signed with a certificate enrolled in **db** (certificate-based authorization), or the kernel's image digest is enrolled directly in **db** (hash-based authorization). Both methods are subject to **dbx** revocation checks. Distribution signing certificates are not enrolled in factory-provisioned firmware databases (which is why distributions use shim in Path A), so this path typically requires the platform owner to enroll a signing certificate or image hash in the firmware.

This is the most minimal boot path: just firmware and kernel, nothing else. The fewer components in the chain, the smaller the attack surface.

## How Distributions Sign Their Kernels

Most major Linux distributions — including Ubuntu, Debian, Fedora, RHEL, and SUSE — use **Path A** (shim → GRUB → kernel). The reason is practical: most PCs ship with only Microsoft's certificates in the firmware's **db**. Distributions cannot get every PC vendor to add their own keys, so they rely on shim — which Microsoft signs — to bridge into their own trust chain. Some distributions take different approaches: Arch Linux supports owner-managed Secure Boot configurations (Path B or C), and Ubuntu Core uses a UKI-based architecture.

Each distribution has its own signing infrastructure. The kernel is signed as part of the distribution's build and release process, long before it reaches your machine. For distributions using Path A, the chain of trust follows the same pattern:

**Microsoft signs shim → shim trusts the distribution's certificate → the distribution signs the kernel with that certificate.**

| Distribution | Signing Key | Common Signing Tool | Notes |
|---|---|---|---|
| **Ubuntu / Canonical** | Canonical's UEFI signing key (embedded in shim) | `sbsign` | Kernel is signed with Authenticode |
| **Fedora / RHEL** | Red Hat's Secure Boot key (embedded in shim) | `pesign` | Uses an NSS certificate database; supports hardware tokens |
| **SUSE / openSUSE** | SUSE's Secure Boot key (embedded in shim) | `pesign` | Signs kernel and also the GRUB binary |
| **Arch Linux** | Not signed by default | `sbsign`, `sbctl` | Arch provides tools but not pre-signed images; users must manage their own keys (Path B or C) |

## Signing Your Own Kernel

On distributions using shim-based Secure Boot (Path A), distribution kernels are already signed — shim verifies them automatically using the distribution's embedded certificate. But if you compile a **custom kernel from source**, it has no signature. You need to sign it yourself and enroll your signing certificate so that the boot chain will accept it.

For Path A, this means enrolling the certificate in the **MOK** database using `mokutil`. For Paths B and C (no shim), the certificate or image hash must be enrolled directly in the firmware's **db**. The signing process itself is the same in all paths: generate a signing key pair and sign the kernel with `sbsign` or `pesign`.

> **Important:** The signing certificate must be suitable for EFI image signing. Some distributions (notably Ubuntu) generate MOK certificates with a restrictive Extended Key Usage OID (`1.3.6.1.4.1.2312.16.1.2`) that limits them to **kernel module signing only**. Such a certificate — including one automatically generated by DKMS (Dynamic Kernel Module Support) — cannot be used to authorize a custom kernel image through shim. When generating your own signing key, ensure it does not carry this module-signing-only restriction.

> For the step-by-step walkthrough, see [Lab: Signing Your Own Linux Kernel](05_lab_kernel_signing.md).


## GRUB's GPG File Verification

As described in Paths A and B, GRUB does not verify most of the files it loads — only the kernel receives a cryptographic check (by shim or firmware). GRUB has its own file verification system to close this gap, completely separate from UEFI Secure Boot.

The idea is straightforward: before GRUB uses any file, it checks a companion **signature file** (`.sig`) that proves the file was signed by someone you trust. This system uses **GPG** (GNU Privacy Guard) **detached signatures**. "Detached" means the signature lives in a separate `.sig` file alongside the original, rather than being embedded inside it.

When GRUB is built with `check_signatures=enforce`, it refuses to load any file that lacks a valid `.sig`. GRUB verifies each `.sig` against a GPG public key that was embedded into the GRUB binary at build time (using the `--pubkey` flag during `grub-install`). As of GRUB 2.12, only RSA and DSA keys are supported.

With GPG verification enabled, every file GRUB loads is checked. The kernel now passes **two independent checks** — GPG by GRUB and Authenticode by shim or firmware — and therefore needs **two signatures**:

```
Path A: Firmware → shim → GRUB          Path B: Firmware → GRUB
(shim verifies GRUB)                    (firmware verifies GRUB)
         │                                       │
         └──────────┬───────────────────────────-┘
                    │
                    ▼
      GRUB loads grub.cfg + grub.cfg.sig             ← GPG verified ✓
      GRUB loads initramfs + initramfs.sig           ← GPG verified ✓
                    │
                    ▼
      GRUB finds kernel + kernel.sig
                    │
                    ├── GRUB checks: kernel.sig (GPG)           ← GRUB's check ✓
                    │
                    ▼
      GRUB calls LoadImage() to load the kernel
                    │
                    ├── Path A: shim checks kernel's Authenticode    ← shim's check ✓
                    │           signature against db / MOK
                    │
                    └── Path B: firmware checks kernel's Authenticode ← firmware's check ✓
                                   signature against db
                    │
                    ▼
              Kernel runs
```

Now every file is verified. GRUB checks everything via GPG, and the kernel is independently Authenticode-verified — by shim in Path A, or by firmware in Path B. An attacker cannot tamper with the initramfs, the configuration, or the kernel without being caught.

**Signing the kernel (order matters).** When the kernel needs both an Authenticode and a GPG signature (Paths A and B on UEFI systems), you must apply them in the correct order:

1. **First**, sign with `sbsign` (Authenticode) — this embeds the signature inside the PE binary, changing its bytes.
2. **Second**, sign with `gpg --detach-sign` (GPG) — this creates the `.sig` file over the already-signed binary.

```bash
# Step 1: Authenticode signature (modifies the binary)
sbsign --key db.key --cert db.crt --output vmlinuz-signed vmlinuz

# Step 2: GPG detached signature (over the already-signed binary)
gpg --detach-sign vmlinuz-signed
# Creates vmlinuz-signed.sig
```

If you reverse this order, the Authenticode step modifies the file and the GPG `.sig` becomes invalid.

> GRUB's GPG verification is only effective if the GRUB configuration, available commands, and verification policy are themselves protected against unauthorized modification — which is why `grub.cfg` must also be signed. GRUB's interactive command line and boot-entry editor must also be password-protected (via `set superusers` and `password_pbkdf2`), since an attacker with console access could otherwise drop to the GRUB shell and disable signature enforcement. Without these protections, merely enabling `check_signatures=enforce` does not establish a complete verified boot chain.

> GRUB GPG verification is technically available in both Path A and Path B, but most distributions ship without it. The main reasons are practical: every kernel update, initramfs rebuild, and `grub.cfg` regeneration would need to produce a matching `.sig` file, and the GPG signing key would need to be securely available on the machine for local operations like `update-grub` or `dracut`. Distributions are instead investing in [Unified Kernel Images (UKIs)](#the-solution-unified-kernel-images-ukis) as the long-term solution, which eliminate the separate files entirely.

> On **BIOS systems** (no UEFI), there is no `LoadImage()` and no firmware Authenticode check, so the kernel only needs the GPG signature. Additionally, some older distribution-patched GRUB builds used the now-deprecated **EFI handover protocol**, which bypassed `LoadImage()` entirely — but this mechanism is being phased out in favor of the standard `LoadImage()` path described above.

## The Initramfs Gap

The initramfs is a temporary root filesystem loaded alongside the kernel at boot. It contains the tools and kernel modules needed to bring up the real root filesystem — disk drivers, filesystem modules, decryption utilities for encrypted disks, and early boot scripts. Its initial process runs with **full root privileges**, before the real root filesystem is mounted and before many of the operating system's normal userspace security services are established.

> For a deeper look at what the initramfs is, see [Kernel Boot Process — Temporary Root Filesystem](https://github.com/ManiAm/linux-kernel/blob/master/docs/13_kernel_boot.md#temporary-root-filesystem).

In a traditional `shim → GRUB → kernel` boot, the kernel image is signed, but the initramfs is a separate file loaded without any signature verification. An attacker who can modify the initramfs can:

- **Run arbitrary code as root** — inject backdoors, rootkits, or surveillance tools that execute before userspace security services start
- **Capture disk encryption passwords** — replace decryption utilities (e.g., `askpass` helpers) to intercept passphrases in the clear
- **Alter system configuration** — modify boot scripts, udev rules, or modprobe settings that shape the real root filesystem setup

Note that kernel module signature verification is *not* vulnerable here — it is enforced by the kernel itself and applies equally to modules loaded from the initramfs and from the root filesystem. A malicious initramfs cannot load unsigned kernel modules when signature enforcement is active. The danger is in the userspace code the initramfs executes, not in module loading.

This is a well-known gap. The mainline Linux kernel does not provide built-in signature verification for externally supplied initramfs archives. [RFC patches](https://lkml.indiana.edu/hypermail/linux/kernel/2410.1/12397.html) proposing native initramfs signature verification using the existing `sign-file` infrastructure were submitted in October 2024, but have not been merged. In conventional boot configurations, initramfs authentication must therefore be established through another mechanism — such as bootloader-level verification or inclusion within a signed UKI.

### The Solution: Unified Kernel Images (UKIs)

A **Unified Kernel Image (UKI)** solves the initramfs gap by bundling everything into a **single PE binary**, so that one Authenticode signature covers all of it:

<img src="../pics/UKI.png" alt="segment" width="550">

> **Note:** Per the [UAPI UKI specification](https://uapi-group.org/specifications/specs/unified_kernel_image/), `.linux` is the only mandatory payload section. In practice, most UKIs include at least `.initrd` and `.cmdline` to be useful on real systems. The specification defines additional optional sections not shown above — including `.uname` (kernel release string), `.sbat` (revocation metadata), `.pcrsig` and `.pcrpkey` (TPM PCR signatures), `.dtbauto` (automatic device tree selection), and `.hwids` (hardware identification) — as well as support for multi-profile UKIs and PE addons.

Each component is stored as a **PE section** inside the binary. The entry point is **systemd-stub** — a small EFI stub program that extracts the embedded kernel, initramfs, and command line, then boots the kernel. Because everything lives in one file, signing the file once protects every component inside it.

A UKI is not a separate boot path — it is a **packaging format** that uses the same Authenticode verification as any other PE binary. It can be loaded in several ways:

- **Directly by UEFI firmware** — the UKI is registered as a boot entry on the ESP. The firmware verifies its Authenticode signature against **db**, just like any other EFI application.

- **Via shim** — shim verifies the UKI against **db**, its embedded certificate, and **MOK**. With shim 16.1+, once the outer UKI is verified, the inner kernel (which systemd-stub extracts from a PE section) is checked only against deny-lists (**dbx**/**MOKX**/**SBAT**), not against allow-lists — because the outer image's signature already covers it.

- **Via a boot manager** (e.g., systemd-boot) — the boot manager discovers UKIs on the ESP and calls `LoadImage()`/`StartImage()`, delegating the actual signature check to the firmware or shim.

Beyond closing the initramfs gap, UKIs provide **command-line injection protection**. When Secure Boot is active and the UKI contains an embedded `.cmdline` section, systemd-stub ignores attempts to override it through normal EFI invocation parameters. This prevents attacks where an attacker modifies kernel parameters (e.g., `init=/bin/sh`) to bypass security policies.

There is one exception: systemd-stub supports **authenticated UKI addons** — separately signed PE binaries that can append additional command-line parameters. Unsigned addons are rejected when Secure Boot is active.

> **Note:** A UKI's signature covers the resources **embedded within** that UKI. It does not automatically cover external companion files. Depending on the systemd version and configuration, systemd-stub can also consume external credentials, system extensions, and configuration extensions — these have their own separate verification or measurement requirements.

### Other Mitigations

For environments where UKIs are not yet adopted, other mechanisms can partially address the initramfs gap:

| Mitigation | How It Helps | Limitation |
|---|---|---|
| **GRUB GPG verification** | With `check_signatures=enforce`, GRUB verifies detached signatures for the kernel, initramfs, and all loaded files | Requires protected GRUB configuration and trusted keys; not enabled by default in most distributions |
| **Built-in initramfs** | The initramfs can be compiled directly into the kernel image (`CONFIG_INITRAMFS_SOURCE`), so the kernel's signature covers both | Updating the initramfs requires rebuilding and re-signing the kernel. The kernel will still unpack an externally supplied initramfs on top of the built-in one unless `CONFIG_INITRAMFS_FORCE` is also enabled |
| **dm-verity on root filesystem** | Verifies the real root filesystem against a trusted root hash, detecting unauthorized modifications | Does not protect the initramfs — it is loaded by GRUB *before* dm-verity is established |
| **TPM PCR sealing** | Secrets are sealed to TPM Platform Configuration Register (PCR) values; a modified initramfs changes the measurement, so the TPM refuses to release the secret | The PCR policy must include initramfs measurements (e.g., PCR 9). Binding only to PCR 7 (Secure Boot policy) does not detect initramfs tampering. Does not prevent boot — only blocks access to sealed secrets |
| **Encrypted `/boot`** | Provides confidentiality for boot files at rest | Requires compatible bootloader support (e.g., GRUB with LUKS). Encryption provides confidentiality, not integrity or authenticity. The ESP typically remains unencrypted |

> **Bottom line:** Unified Kernel Images provide a practical approach to closing the traditional initramfs verification gap by placing the kernel, initramfs, and embedded command line within a single signed EFI executable. When combined with a trusted firmware chain, appropriate revocation policies, verified root filesystem mechanisms such as dm-verity, and kernel runtime security enforcement, UKIs form the foundation of a comprehensive verified boot architecture.

---

[← Previous: UEFI Secure Boot](01_secure_boot.md) · [Next: Secure Boot in Practice →](03_secure_boot_in_practice.md)
