# Secure Boot

A hands-on guide to UEFI Secure Boot — the firmware-level security feature that prevents unauthorized code from running during the boot process.

## Concepts

| # | Topic | Description |
|----|-------|-------------|
| 01 | [UEFI Secure Boot](docs/01_secure_boot.md) | Key hierarchy, trust databases, image signing, verification flow, shim, revocation, and beyond |
| 02 | [Kernel Image Verification](docs/02_kernel_verify.md) | How the kernel is verified in each boot path, distribution signing, GRUB GPG verification, the initramfs gap, and UKIs |

## Hands-On

| # | Topic | Description |
|----|-------|-------------|
| 03 | [Secure Boot in Practice](docs/03_secure_boot_in_practice.md) | Enable Secure Boot with factory keys and custom key ownership on real hardware |
| 04 | [UEFI VM Lab](docs/04_uefi_vm_lab.md) | Build a UEFI test VM with QEMU and OVMF for safe Secure Boot experiments |
| 05 | [Lab: Signing Your Own Kernel](docs/05_lab_kernel_signing.md) | Generate a signing key, sign a custom kernel, and enroll the certificate in MOK |
