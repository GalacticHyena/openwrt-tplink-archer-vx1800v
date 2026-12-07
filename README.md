# OpenWrt Support for TP-Link Archer VX1800v (EcoNet EN751627)

Initial OpenWrt port (tested on OpenWrt SNAPSHOT, Linux 6.18.64, target `econet/en751627`) for the **TP-Link Archer VX1800v**.

## Hardware Specifications

| Component | Details |
| :--- | :--- |
| **SoC** | EcoNet EN751627 (MIPS 1004Kc, 4 VPEs, big-endian) |
| **RAM** | 256 MB |
| **Flash** | 128 MB SPI NAND (EcoNet BMT) |
| **Wi-Fi** | MediaTek MT7915D (DBDC, 2.4 GHz + 5 GHz Wi-Fi 6 / 802.11ax, PCIe) |
| **Ethernet** | Integrated MT7530-class GSW + 4× 1 Gbps RJ45 (LAN1–LAN3, LAN4/WAN) |
| **USB** | 1× USB 3.0 (`xhci-mtk`) |
| **Serial (UART)** | 115200 8N1 (`free bootbase` v1.1 `bldr>` bootloader) |

## NAND Flash Layout

| Partition | Offset | Size | Notes |
| :--- | :--- | :--- | :--- |
| `bootloader` | `0x0000000` | `0x0080000` (512 KB) | Read-only |
| `misc` | `0x0080000` | `0x0080000` (512 KB) | Read-only; base MAC at `0x4f100` |
| `factory` | `0x0100000` | `0x0080000` (512 KB) | Read-only |
| `tclinux` | `0x0180000` | `0x1e80000` (30.5 MB) | Stock MASTER firmware (kept untouched!) |
| `tclinux_alt` | `0x2000000` | `0x1e80000` (30.5 MB) | OpenWrt kernel (`512B ptag` + LZMA kernel) |
| `openwrt_ubi` | `0x4000000` | `0x34a0000` (52.6 MB) | OpenWrt SquashFS + UBIFS overlay |

## GPIO Mapping (Verified on Hardware)

### LEDs (all Active-Low)
- `GPIO 1` (`&gpio0 1`): `green:power` (default-state: `on`)
- `GPIO 4` (`&gpio0 4`): `red:wan` (Internet red)
- `GPIO 5` (`&gpio0 5`): `green:dsl`
- `GPIO 6` (`&gpio0 6`): `green:wan` (Internet green)
- `GPIO 9` (`&gpio0 9`): `green:phone`
- `GPIO 24` (`&gpio0 24`): `green:wlan`
- `GPIO 37` (`&gpio1 5`): `green:lan`

### Buttons (`gpio-keys-polled`, Active-Low)
- `GPIO 0` (`&gpio0 0`): `reset` (`KEY_RESTART`)
- `GPIO 20` (`&gpio0 20`): `wps` (`KEY_WPS_BUTTON`)

*(Note: `gpio-keys-polled` is required because the EN751627 GPIO controller does not expose per-pin IRQs.)*

## What Works
- Persistent cold boot from NAND (`tclinux_alt` + `openwrt_ubi`) while preserving stock `tclinux`
- Dual-band Wi-Fi 6 (`MT7915D` 2.4 GHz + 5 GHz via `mt7915e` + `mt7915_eeprom_dbdc.bin`)
- Gigabit Ethernet (`econet,en751221-eth`, MAC read from `misc@0x4f100`)
- PPPoE over 802.1Q VLAN (tested on CETIN VLAN 848 with `0002-econet-eth-tx-pad-and-rx-vlan.patch`)
- All 7 front-panel LEDs and both physical buttons
- USB 3.0 host (`xhci-mtk`), LuCI, Tailscale (with `kmod-tun`)

## Known Limitations / TODO for Upstream PR
1. **VDSL2 / xDSL modem:** Not supported (proprietary EcoNet binary firmware/drivers).
2. **DSA switch (`mt7530`):** `mt7530-mmio` for `econet,en7528-switch` hangs on `EN751627`. Currently uses `econet,en751221-eth` in dumb-switch mode (with `P4` = physical `WAN/LAN`, `P3` = `LAN1`, `P1` = `LAN3`). Full DSA support for EN751627's integrated MT7530 switch is still needed.
3. **Software `reboot`:** Halts the SoC (`-- System halted`) instead of performing a hard reset; power-cycle is required until `syscon-reboot` / watchdog reset is wired in `en751627.dtsi`.
4. **Wi-Fi EEPROM:** Uses default `mt7915_eeprom_dbdc.bin`; mapping the board-specific calibration data from `factory` is TODO.

## Important `econet-eth` Bug Found (`0002-econet-eth-tx-pad-and-rx-vlan.patch`)
- `en75_dev_xmit()` did not pad short TX frames (< 64 bytes). 36-byte PPPoE PADI frames on 802.1Q VLANs were transmitted as runt frames and dropped by upstream ONTs. Adding `skb_put_padto(skb, 64)` fixed PPPoE discovery immediately.
- `en75_qdma_rx_pkt()` did not restore hardware-untagged VLAN TCIs (`is_erx_untag()` / `get_erx_tci()`).

## Files Included
- `0001-econet-en751627-add-tplink-archer-vx1800v.patch` — OpenWrt target patch (`en751627.mk` + DTS)
- `en751627_tplink_archer-vx1800v.dts` — Standalone Device Tree source
- `0002-econet-eth-tx-pad-and-rx-vlan.patch` — Upstream bugfix patch for `econet-eth`
- `vx1800v_slave_kernel.bin` — Reference `tclinux_alt` kernel image (`512B ptag` + LZMA)

## Bootloader (`bldr>`) Notes
- Interrupt boot on UART (`115200 8N1`) at `Press any key`.
- `xmdm` and `jump` take hex addresses/lengths **without** `0x` prefix (e.g., `xmdm 80020000 32e328`, `jump 80020000`) and use 128-byte SOH XMODEM-CRC.
- `tclinux_alt` (`0x2000000`) expects a 512-byte `ptag` header (big-endian: `0x68=0x80020000`, `0x6c=0x80020000`, `0x74=0x200`, `0x78=len(kernel.lzma)`, `0x7c=0x800000`, `0x80=0`) followed by the LZMA-compressed kernel.
