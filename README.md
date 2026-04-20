# KiCad Custom Components

Custom KiCad symbol and footprint library.
Library prefix: `_myLibrary`

---

## Component List

| # | Component | Type | Added | Description | Datasheet |
|---|-----------|------|-------|-------------|-----------|
| 1 | E104-BT53Ax | BLE Module | 2026-04-20 | Ebyte EFR32BG22 BLE 5.2, 2.4GHz, 120m range, 26-pin SMD | [cdebyte.com](https://www.cdebyte.com/products/E104-BT53A3/) |
| 2 | E104-BT53C3 | BLE Module | 2026-04-20 | Ebyte BLE 5.2, UART, AEC-Q100 automotive grade, 28-pin SMD | [cdebyte.com](https://www.cdebyte.com/products/E104-BT53C3) |

---

## Component Details

### E104-BT53Ax
- **Manufacturer:** Ebyte
- **Chip:** Silicon Labs EFR32BG22
- **Interface:** GPIO (PA/PB/PC/PD series), SWD debug
- **Pins:** 26 (VCC x2, GND x5, GPIO, RST, SWD)
- **Package:** SMD, pad 1.6 x 0.8 mm
- **Frequency:** 2402–2480 MHz (BLE 5.2)
- **Range:** ~120 m
- **Files:** `e104-bt53ax.kicad_sym`, `e104-BT53Ax.kicad_mod`
- **Keywords:** ebyte, BT53, BLE, module

### E104-BT53C3
- **Manufacturer:** Ebyte
- **Interface:** UART (TXD/RXD/RTS/CTS), GPIO, SWD debug, M0D mode pin
- **Pins:** 28 (VCC, GND x2, UART, GPIO, RST, SWD, RESTR)
- **Package:** SMD, pad 1.6 x 0.8 mm, adhesive layer included
- **Certification:** AEC-Q100 (automotive grade)
- **Features:** Master-slave integration, low power
- **Files:** `e104-bt53c3.kicad_sym`, `e104-BT53C3.kicad_mod`
- **Keywords:** BLE, module, ebyte, BT53, E104, automotive

---

## File Overview

| File | Format | Description |
|------|--------|-------------|
| `e104-bt53ax.kicad_sym` | KiCad 9 symbol | Schematic symbol for E104-BT53Ax |
| `e104-BT53Ax.kicad_mod` | KiCad 9 footprint | PCB footprint for E104-BT53Ax |
| `e104-bt53c3.kicad_sym` | KiCad 9 symbol | Schematic symbol for E104-BT53C3 |
| `e104-BT53C3.kicad_mod` | KiCad 9 footprint | PCB footprint for E104-BT53C3 |
