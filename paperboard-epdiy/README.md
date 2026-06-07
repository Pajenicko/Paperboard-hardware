# Sverio Paperboard v1

ESP32-S3 based driver board for E-Paper (E-Ink) displays by [Pajenicko](https://pajenicko.cz), compatible with the [EPDIY](https://github.com/vroland/epdiy) library.

Hardware revision: **v1.5** (board definition in EPDIY: `sverio_paperboard_v1`).

## Highlights

- ESP32-S3 with fast parallel updates via the LCD peripheral
- Support for high-resolution displays with 16 data lines
- TPS65185 E-Paper PMIC, PCA9555 I/O expander
- On-board RTC, LiPo charging

## Contents

- [`schematic-sverio-paperboard-v1.5.pdf`](schematic-sverio-paperboard-v1.5.pdf) — schematic (PDF)
- `kicad/` — KiCad 9 project (`sverio_paperboard_v1.kicad_pro` / `.kicad_sch` / `.kicad_pcb`)
- `kicad/sverio_paperboard_v1.pretty/` — project footprint library
- `kicad/3dmodels/` — component 3D models
- `kicad/sverio_paperboard_v1.step`, `kicad/step/` — board 3D models
- `kicad/production/` — fabrication outputs (JLCPCB)

## Software support

The board is supported by the EPDIY library — initialize with:

```c
epd_init(&sverio_paperboard_v1, &ED097TC2, EPD_LUT_64K);
```

## License

This design is derived from [EPDIY v7](https://github.com/vroland/epdiy-hardware) by Valentin Roland and is licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).
