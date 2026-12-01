# FeatherWeight GPS power board

A small power-distribution board for the FeatherWeight GPS tracker on Osiris, McMaster Rocketry's 2025-2026 rocket.

This is a personal copy of a team KiCad 9 snapshot from February 2026. The original GitHub history was not available to copy, so the board files are not dated as my work. A STEP export from 5 March 2026 is included beside the project.

## What it does

Shared pack power (`SHARED_PWR`) comes in on J1 and is current-limited by a TPS25974 eFuse (U9) to `SHARED_OUT` / `J_SHARED_OUT1`. A separate solder jumper (JP1) feeds an AMS1117-5.0 (U2) that makes +5 V for `J_CAN1`. A DRV5013 digital-latch Hall sensor (U1) provides `DRVOUT`. Power-good and output-present LEDs sit on the eFuse PG and output rails. The eFuse current limit, slew, and timer are set by R19, R18, R3, R2, and C27; the sheet calls out a 2.4 A ±10% limit as the intended setup.

## Schematic and board

[![FeatherWeight schematic](docs/featherweight-schematic.png)](docs/featherweight-schematic.png)

[PDF schematic](docs/featherweight-schematic.pdf) · [Board render](docs/featherweight-pcb.png)

## Opening the project

KiCad 9.x is required. Open `FeatherWeightPCB.kicad_pro`.

## File map

| Path | What it is |
| --- | --- |
| `FeatherWeightPCB.kicad_pro` / `.kicad_sch` / `.kicad_pcb` | KiCad 9 project, schematic, and board |
| `FeatherWeightPCB-.zip` | Gerber and drill export (5 Feb 2026) |
| `FeatherWeightPCB.step` | 3D board export (5 Mar 2026) |
| `docs/` | Schematic PDF/PNG and a top-side board render |
