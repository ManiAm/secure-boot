# Lab: Signing Your Own Linux Kernel

> **Prerequisites:** This lab assumes you have a working Linux system with Secure Boot and shim (Path A). You should be familiar with the concepts from [Kernel Image Verification](02_kernel_verify.md). For setting up a Secure Boot test VM from scratch, see the [UEFI VM Lab](04_uefi_vm_lab.md).

## When You Need This

Distribution kernels (Ubuntu, Fedora, SUSE, etc.) are **already signed** by the distribution. shim verifies them automatically using the distribution's certificate embedded inside shim — you do not need to do anything.

This lab applies when you have compiled a **custom kernel from source**. That kernel has no distribution signature, so shim will refuse to load it. You need to:

1. Generate your own signing key pair
2. Sign the kernel with your private key
3. Enroll the public certificate in the **MOK** (Machine Owner Key) database so shim will trust it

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

> **Security note:** The `-nodes` flag stores the private key unencrypted on disk. This is convenient for a lab but not suitable for production. In production, private signing keys should be stored in an [HSM](https://github.com/ManiAm/HSM) and accessed via PKCS#11.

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
