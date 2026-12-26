
# Viettel VAP-120WD — Keenetic SDK Port

Porting KeeneticOS to the Viettel VAP-120WD router.

## Hardware

| Component | Specification |
|---|---|
| SoC | MediaTek MT7621 |
| Architecture | MIPS little-endian |
| RAM | 128 MB |
| NAND | 128 MB SLC |
| Ethernet switch | MediaTek MT7530 |
| Wi-Fi | MediaTek MT7615 PCIe |
| Wi-Fi driver (OpenWrt) | mt7615e |

## Project status

- [x] Hardware identification
- [x] Live Device Tree collected
- [ ] Device Tree analysis
- [ ] Keenetic SDK target analysis
- [ ] MT7615 driver compatibility
- [ ] VAP-120WD board integration
- [ ] Firmware build
- [ ] Firmware validation

## Safety requirements

- Preserve factory calibration data.
- Preserve original MAC addresses.
- Never overwrite bootloader or factory partitions.
- Verify flash layout before firmware installation.
- Do not flash unverified images.

## Build environment

GitHub Actions — Ubuntu 24.04
