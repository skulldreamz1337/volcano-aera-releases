# AERA Recovery — Motorola Razr 2026 (volcano)

Unofficial AERA Recovery builds for the 2026 Motorola Razr (codename **volcano**, MediaTek MT6878).

**Downloads:** see the [Releases](../../releases) page.

## Status (beta)
- Boots to the AERA menu — working display and touch
- AERA plugins supported
- Data decryption: not yet (planned)
- Wi-Fi in recovery: not yet

## Install (summary)
Requires an unlocked bootloader. Recovery lives in `vendor_boot` on this device (there is no separate recovery partition).

1. Disable AVB: `fastboot --disable-verity --disable-verification flash vbmeta_a vbmeta.img`
2. Flash AERA: `fastboot flash vendor_boot_a vendor_boot-aera-volcano.img`
3. Boot recovery: `fastboot reboot recovery`

Full details and discussion: XDA thread (link coming).

Built by **skulldreamz**.
