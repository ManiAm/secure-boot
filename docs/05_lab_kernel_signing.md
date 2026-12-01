# Lab: Signing Your Own Linux Kernel


## When You Need This

As covered in [How the Kernel Gets Signed](02_kernel_verify.md#how-the-kernel-gets-signed), distribution kernels arrive already signed — you do not need to do anything. This lab applies when you have compiled a custom kernel from source. That kernel has no distribution signature, so shim will refuse to load it. You need to:

1. Generate your own signing key pair
2. Sign the kernel with your private key
3. Enroll the public certificate in the **MOK** (Machine Owner Key) database so shim will trust it

> **Note:** This section covers key management for **kernel image signing**. Kernel modules have their own signing mechanism built into the kernel build system (`scripts/sign-file`). For key management practices specific to kernel module signing, see the [dedicated page](https://github.com/ManiAm/linux-runtime-integrity/blob/master/docs/02_kernel_module_signing.md).


## Protecting the Private Signing Key

The private key used to sign kernels is a critical security asset. Anyone who holds it can sign a kernel that your system will trust and boot. How you store and manage this key depends on the environment.

### Development Keys

Development keys are used for testing and lab work — like this lab. They let you sign kernels quickly during the build-test cycle. Because these keys are only trusted on lab hardware, a compromise has limited impact.

| Aspect | Typical practice |
|---|---|
| **Generation** | `openssl req -new -x509` on the developer's machine |
| **Storage** | PEM files on disk, readable only by root |
| **Lifetime** | Short-lived and replaceable |
| **Access** | Individual developers or the team |

Development keys should be **cryptographically distinct** from production keys — different key pairs, different certificates, different Common Names. Never reuse a development key on production systems. If a development key is compromised, only lab devices are affected.

The steps in this lab use development keys stored as PEM files on disk.

### Production Keys

Production keys protect deployed systems. A compromised production key could allow an attacker to sign a malicious kernel that every enrolled system would trust. These keys require much stronger protections.

| Aspect | Typical practice |
|---|---|
| **Generation** | Inside an HSM or on an air-gapped machine |
| **Storage** | Hardware Security Module (HSM) — the private key never leaves the hardware |
| **Lifetime** | Planned for the product lifecycle, with rotation and revocation procedures defined in advance |
| **Access** | Restricted to a small group of authorized operators; all signing operations are audited |

A **[Hardware Security Module (HSM)](https://github.com/ManiAm/HSM)** is a dedicated hardware device that generates and stores private keys internally. When you ask it to sign something, it performs the cryptographic operation on-chip and returns the signature — the private key is never exposed to the host operating system or network. This is the recommended way to store production signing keys.

Signing tools communicate with HSMs through the **PKCS#11** standard interface. Both `sbsign` and `pesign` support this:

```bash
# sbsign with an HSM via PKCS#11 engine
sbsign --engine pkcs11 \
       --key "pkcs11:object=My Signing Key;type=private" \
       --cert db.crt \
       vmlinuz

# pesign with an HSM via NSS/PKCS#11 token
pesign -i vmlinuz -o vmlinuz.signed \
       --nss-token="My HSM Token" \
       -c "My Signing Cert" -s
```

For environments where the signing machine must be fully **air-gapped** (no network connection at all), `systemd-sbsign` supports **offline signing** — a three-step workflow where the data to be signed is extracted, carried to the air-gapped signer, and the resulting signature is attached back:

```bash
# Step 1: On the build machine — extract the data to be signed
systemd-sbsign sign --certificate=cert.pem \
    --output=data.bin --prepare-offline-signing vmlinuz

# Step 2: On the air-gapped signer — sign the data
openssl dgst -sha256 -sign private.key -out data.sig data.bin

# Step 3: Back on the build machine — attach the signature
systemd-sbsign sign --certificate=cert.pem \
    --output=vmlinuz.signed \
    --signed-data=data.bin --signed-data-signature=data.sig vmlinuz
```

### How Distributions Handle Key Protection

Major Linux distributions keep their kernel-signing private keys in HSMs accessed through dedicated **signing servers**. Build systems never touch the private key directly — they submit signing requests over internal channels. For example:

- **Red Hat / Fedora** use `pesign` with an HSM-backed signing service. Build agents in Koji send PE binaries to the signing server through a Unix socket; the server performs the signing via PKCS#11 and returns the signed binary.

- **SUSE / openSUSE** use `obs-signd`, the Open Build Service signing daemon, which follows the same principle — builds request signatures from a central service that holds the HSM.

This architecture ensures that even if a build machine is compromised, the signing key remains safe inside the HSM.


## What You Need

| Tool | Package | Purpose |
|------|---------|---------|
| `openssl` | `openssl` | Generate the signing key pair |
| `sbsign` | `sbsigntools` | Sign the kernel binary (Authenticode) |
| `sbverify` | `sbsigntools` | Verify the signature |
| `mokutil` | `mokutil` | Enroll the certificate in the MOK database |

Install them:

```bash
sudo apt install openssl sbsigntools mokutil    # Debian / Ubuntu
sudo dnf install openssl sbsigntools mokutil    # Fedora / RHEL
```

## Step 1: Generate a Signing Key Pair

Create a self-signed X.509 certificate and private key:

```bash
openssl req -new -x509 -newkey rsa:2048 -sha256 \
    -keyout kernel-sign.key -out kernel-sign.crt \
    -nodes -days 3650 \
    -subj "/CN=My Kernel Signing Key/"
```

This creates two files:

| File | What It Is | Who Uses It |
|------|-----------|-------------|
| `kernel-sign.key` | Private key — used to sign binaries | You (keep this safe, never share it) |
| `kernel-sign.crt` | Public certificate — proves a signature came from your key | shim (after you enroll it in MOK) |

> **Note:** The `-nodes` flag stores the private key unencrypted on disk. This is fine for a development key in a lab environment. For production key handling, see [Protecting the Private Signing Key](#protecting-the-private-signing-key) above.

## Step 2: Sign the Kernel Image

Use `sbsign` to embed an Authenticode signature into the kernel binary:

```bash
sbsign --key kernel-sign.key --cert kernel-sign.crt \
    --output /boot/vmlinuz-custom.signed \
    /boot/vmlinuz-custom
```

This reads the unsigned kernel, computes a hash over it, signs the hash with your private key, and embeds the signature in the PE binary's Attribute Certificate Table — the same location that distribution kernels store their signatures.

Verify that the signature is valid:

```bash
sbverify --cert kernel-sign.crt /boot/vmlinuz-custom.signed
```

Expected output:

```
Signature verification OK
```

You can also list the signature details:

```bash
sbverify --list /boot/vmlinuz-custom.signed
```

### Alternative: Using pesign

Red Hat's `pesign` tool can be used instead of `sbsign`. It stores keys in an NSS certificate database rather than PEM files, which makes it suitable for environments that use hardware tokens:

```bash
# Initialize an NSS database (if you don't have one)
mkdir -p ~/.pesign
certutil -d ~/.pesign -N

# Import your certificate and key
pk12util -d ~/.pesign -i kernel-sign.p12

# Sign the kernel
pesign --in vmlinuz-custom --out vmlinuz-custom.signed \
    --certificate "My Kernel Signing Key" --sign
```

## Step 3: Enroll Your Certificate in MOK

For shim to accept your signed kernel, your public certificate must be in one of the trust sources shim checks: the UEFI db, shim's embedded certificate, or the MOK database. Since you cannot modify the first two without reflashing firmware or rebuilding shim, **MOK enrollment** is the standard approach.

Convert the certificate to DER format (the binary format that `mokutil` requires):

```bash
openssl x509 -in kernel-sign.crt -outform DER -out kernel-sign.der
```

Import it into the MOK pending list:

```bash
sudo mokutil --import kernel-sign.der
```

`mokutil` will ask you to set a **one-time password**. This password is not stored permanently — it is only used once, during the next reboot, to confirm the enrollment.

## Step 4: Confirm Enrollment at Reboot

Reboot the system:

```bash
sudo reboot
```

During early boot, **MokManager** (a small EFI application bundled with shim) will appear automatically. It detects the pending MOK enrollment request and prompts you to:

1. Select **Enroll MOK**
2. View the certificate details to confirm it is yours
3. Enter the one-time password you set in Step 3
4. Confirm the enrollment

After confirmation, MokManager writes the certificate into the MOK database (stored in a UEFI variable) and continues booting.

## Step 5: Verify

After the system boots, verify that your key is enrolled:

```bash
mokutil --list-enrolled
```

You should see your `My Kernel Signing Key` certificate in the list. shim will now trust any binary signed with this key — including your custom kernel.

To confirm the full chain works, boot your signed custom kernel and verify:

```bash
uname -r    # Should show your custom kernel version
mokutil --sb-state
# Output: SecureBoot enabled
```

## Summary

```
You generate a key pair
    │
    ├── Private key (kernel-sign.key) → used to sign the kernel with sbsign
    │
    └── Public certificate (kernel-sign.crt) → enrolled in MOK via mokutil
                                                    │
                                                    ▼
                                        shim checks MOK at boot
                                                    │
                                                    ▼
                                        Kernel's Authenticode signature
                                        verified against your certificate
                                                    │
                                                    ▼
                                                Kernel loads ✅
```

---

[← Previous: UEFI VM Lab](04_uefi_vm_lab.md)
