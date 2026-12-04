# FPGA Real-Time Digital Audio Processing & Playback System (TFM)

![FPGA](https://img.shields.io/badge/FPGA-AMD%2FXilinx%20Artix--7%20(Nexys%204%20DDR)-ED1C24?style=flat-square)
![HDL](https://img.shields.io/badge/HDL-VHDL%20%7C%20Verilog%20%7C%20SystemVerilog-2B5797?style=flat-square)
![EDA](https://img.shields.io/badge/EDA-AMD%20Vivado%20%7C%20ModelSim%20%7C%20ILA-0070C0?style=flat-square)
![Protocols](https://img.shields.io/badge/Protocols-I2S%20%7C%20I2C%20%7C%20Native%20SD%20%7C%20FAT32%20%7C%20APA102-2E7D32?style=flat-square)
![Institution](https://img.shields.io/badge/UPM-MUISE%20Master's%20Thesis-1565C0?style=flat-square)

> **Master's Thesis (TFM)** — M.Sc. in Electronic Systems Engineering (*Máster Universitario en Ingeniería de Sistemas Electrónicos — MUISE*)  
> **Universidad Politécnica de Madrid (UPM)**

Autonomous, processor-free hardware design, RTL synthesis, and physical laboratory characterization of a **real-time digital audio playback and LED control system** implemented entirely in synchronous RTL logic (**VHDL / Verilog**) on an **AMD/Xilinx Artix-7 FPGA (`XC7A100T`, Digilent Nexys 4 DDR)**.

---

## RTL & Multi-Clock Architecture

```mermaid
flowchart LR
    CLK["Clocking Wizard (clk_wiz_0)\n100 MHz -> 50 MHz (SD) + 12.288 MHz (Audio)"] --> TOP

    subgraph TOP["top_system.vhd — Xilinx Artix-7 (Nexys 4 DDR)"]
        SD["SD Native 1-bit + FAT32 Engine\n(sd_file_reader.v / sd_reader.v / sdcmd_ctrl.v)\nHardware CRC-7 LFSR · 50 MHz Domain"]
        FIFO["16 kB Dual-Clock Elastic FIFO\n(CDC 50 MHz -> 12.288 MHz)\nprog_full Flow Control"]
        PLAY["audio_player.vhd\nOn-Demand PCM 16-bit Extractor"]
        I2S["i2s_transceiver.vhd\nPhilips I2S TX (48 kHz / 3.072 MHz)"]
        I2C["tas2110_i2c_ctrl.vhd + i2c_master.vhd\n100 kHz Push-Pull I2C Master"]
        LED["apa102_ctrl.vhd + 7-Seg MUX\n100 kHz 2-Wire RGB + 125 Hz Display"]
        DBG["Vivado ILA + 16-LED FSM Telemetry\nRuntime SW[11:1] Amp / Clock / Limiter"]

        SD -->|"8-bit Stream\n520.8 kB/s"| FIFO
        FIFO -->|"96.0 kB/s\nSync Read"| PLAY
        PLAY --> I2S
        I2C -.->|"amp_is_on\nSync Startup"| SD
    end

    MICROSD["MicroSDXC Card (FAT32)"] <-->|"SD 1-bit\nCLK/CMD/DAT0"| SD
    I2C -->|"Pmod JB (I2C)"| AMP["TI TAS2110 Class-D Amplifier\n+ 1 W Speaker"]
    I2S -->|"Pmod JB (BCLK/LRCLK/DOUT)"| AMP
    LED -->|"Pmod JA (CLK/DATA)"| STRIP["16x APA102 RGB LED Strip"]
```

---

## Core RTL Subsystems

* **Native 1-Bit SD & Hardware FAT32 Engine (`sd_file_reader.v`, `sd_reader.v`, `sdcmd_ctrl.v`):** Full RTL parsing of MBR, DBR/BPB, root directory, and FAT32 cluster chains with hardware **CRC-7 (LFSR)** generation, supporting dynamic push-button track switching (`CHILL.WAV`, `BIANCHE.WAV`, `STARWARS.WAV`).
* **Dual-Clock Elastic FIFO (`16 kB`, CDC):** Bridges the `50 MHz` SD read domain (`520.8 kB/s`) and the `12.288 MHz` audio domain (`96.0 kB/s`) using programmable full (`prog_full` at `15,000 bytes`) flow control and synchronous purge (`fifo_srst`) on track switch.
* **Philips-Compliant I2S Transmitter (`i2s_transceiver.vhd`, `audio_player.vhd`):** Deterministic PCM 16-bit audio serialization (`LRCLK` selectable via `SW[7:6]`: `24/48/96/192 kHz`; `BCLK` via `SW[10:8]`: `3.072–24.576 MHz`) with automatic digital silence injection during FIFO underflow or purge.
* **I2C Master & TI TAS2110 Amplifier Controller (`tas2110_i2c_ctrl.vhd`, `i2c_master.vhd`):** Configures register pages (`Page 0` TDM/I2S, `Page 2` sine test generator), runtime analog gain (`SW[5:1]`, `AMP_LEVEL` `01h–14h`), and VBAT tracking limiter (`SW[11]`, `LIMB_EN`), synchronizing audio playback startup (`amp_is_on`) with amplifier power-up.
* **APA102 RGB LED Controller & User Interface (`apa102_ctrl.vhd`):** 4-state FSM generating a `100 kHz` 2-wire serial stream (576-bit frames for 16 LEDs in BGR + 5-bit current brightness), paired with a `125 Hz` multiplexed 8-digit 7-segment display and 16-LED real-time SD/FIFO telemetry.

---

## Hardware Characterization & Lab Validation

All critical electrical interfaces were verified physically using **Vivado ILA** and a **Hanmatek DOS1102 digital oscilloscope (`110 MHz`, `1 GSa/s`)**. The complete analytical derivation and lab report is available in **[`informe_caracterizacion_i2c_audio_tas2110.md`](informe_caracterizacion_i2c_audio_tas2110.md)**:

| Bench Test | Objective & Key Result | Evidence Folder |
| :--- | :--- | :--- |
| **Test 1 — I2C Signal Integrity (`SCL`)** | Analytically proved Artix-7 internal pull-up failure (`t_r ≈ 1.19 µs > 1 µs` UM10204 limit) and verified safe single-master Push-Pull operation (`t_r = 36 ns` at `100 kHz`). | `Capturas-Osciloscopio/Prueba_1_I2C/` |
| **Test 2 — TAS2110 BTL Power Stage & Limiter** | Pseudo-differential BTL measurement across `AMP_LEVEL` `01h–14h` (`3.76 Vpk` to `11.23 Vpk`) with/without VBAT Tracking Limiter; verified `10.20 V` Class-H Boost rail and optimal `01h` (`3.76 Vpk`) setting preventing speaker distortion and `140 °C` OTE trips. | `Capturas-Osciloscopio/Prueba_2_EtapaPotencia/` |
| **Test 4 — I2S Bit Clock (`BCLK`)** | Oscilloscope verification of `BCLK` frequency scaling and waveform integrity across switch configurations. | `Capturas-Osciloscopio/Prueba_4_I2S_BCLK/` |

---

## Quick Navigation Guide (Where to Find Everything)

Use this table to jump straight to the exact source files, reports, or captures you need:

| If you want to inspect... | Go directly to... | Key Files |
| :--- | :--- | :--- |
| **Latest Complete RTL Source Code (v2.1.1)** | `Practica/Prueba1_demo_v2.1.1/Prueba1_demo_v2.1.1.srcs/sources_1/new/` | `top_system.vhd`, `audio_player.vhd`, `i2s_transceiver.vhd`, `tas2110_i2c_ctrl.vhd`, `i2c_master.vhd`, `sd_file_reader.v`, `sd_reader.v`, `sdcmd_ctrl.v`, `apa102_ctrl.vhd` |
| **FPGA Pinout & Constraints (`.xdc`)** | `Practica/Prueba1_demo_v2.1.1/Prueba1_demo_v2.1.1.srcs/constrs_1/new/` | `Nexys4DDR.xdc` |
| **Experimental Lab Report (I2C + Power Stage)** | Repository root | [`informe_caracterizacion_i2c_audio_tas2110.md`](informe_caracterizacion_i2c_audio_tas2110.md) |
| **Oscilloscope Captures (`.bmp`)** | `Capturas-Osciloscopio/` | `Prueba_1_I2C/`, `Prueba_2_EtapaPotencia/` (`Con_limitador` / `Sin_limitador`), `Prueba_4_I2S_BCLK/` |
| **WAV-to-COE Python Utility (BRAM Baseline)** | `Practica/Prueba1/` | `wav_to_coe.py`, `Ludovico-Einaudi-Nuvole-Bianche.coe` |
| **Device Datasheets & Protocol Standards** | `Documentacion/` & `Documentacion/Protocolos/` | `Datasheet_Amplificador_TAS2110.pdf`, `ds181_Artix_7_Data_Sheet.pdf`, `nexys4ddr_rm.pdf`, `Especificacion_I2C_NXP_UM10204.pdf`, `Especificacion_I2S_NXP_UM11732.pdf`, SD Physical Layer & FAT32 specs |

---

## Incremental Development Milestones (`Practica/`)

1. **`Prueba1` / `Prueba1_demo_v1.0` (BRAM Baseline):** 160,000-sample 24-bit PCM audio stored in internal Artix-7 BRAM (`blk_mem_gen_0`), initial I2C TAS2110 bring-up (1 kHz internal sine tone + I2S mode), `apa102_ctrl.vhd`, 7-segment display, and `wav_to_coe.py`.
2. **`Prueba1_demo_v1.1` (MicroSD Migration):** Replaced internal BRAM ROM with native 1-bit SD reader (`sd_reader.v`), added `16 kB` dual-clock FIFO, synchronized amplifier power-up (`amp_is_on` ↔ `sd_rstn`), and tuned `PB_CFG1` to `3.76 Vpk`.
3. **`Prueba1_demo_v2.0` (Full FAT32 Multi-Track Player):** Added complete FAT32 engine (`sd_file_reader.v`) and resolved three critical hardware bugs: root-sector register corruption, track-switch deadlock (`~rbusy` check when FIFO is 96% full), and 8-char SFN / attribute filtering.
4. **`Prueba1_demo_v2.1` & `Prueba1_demo_v2.1.1` (Final Hardware Characterization Release):** Added dynamic board-switch controls (`sw_amp`, `sw_lrclk`, `sw_bclk`, `sw_lim`) to characterize I2C signal integrity, BCLK scaling, and TAS2110 BTL power/limiter behavior in laboratory tests.

---

## Repository Structure

```text
TFM-UPM/
├── README.md
├── informe_caracterizacion_i2c_audio_tas2110.md   # Full lab characterization report (I2C SCL + TAS2110 BTL)
├── Capturas-Osciloscopio/                         # Raw oscilloscope captures (.bmp)
│   ├── Prueba_1_I2C/                              # Open-drain vs. Push-Pull (100 kHz / 400 kHz)
│   ├── Prueba_2_EtapaPotencia/                    # TAS2110 output sweeps (Con_limitador / Sin_limitador)
│   └── Prueba_4_I2S_BCLK/                         # I2S BCLK waveform captures
├── Documentacion/                                 # Datasheets (Artix-7, Nexys 4 DDR, TAS2110, APA102, ES8388S)
│   └── Protocolos/                                # Official NXP I2C/I2S, SD Physical Layer & FAT32 specs
└── Practica/                                      # Progressive AMD Vivado projects
    ├── Prueba1/                                   # BRAM baseline + wav_to_coe.py
    ├── Prueba1_demo_v1.0/                         # Demo v1.0 (BRAM + I2C + APA102)
    ├── Prueba1_demo_v1.1/                         # Demo v1.1 (SD 1-bit + 16 kB Dual-Clock FIFO)
    ├── Prueba1_demo_v2.0/                         # Demo v2.0 (FAT32 multi-track + deadlock fixes)
    ├── Prueba1_demo_v2.1/                         # Demo v2.1 (Runtime switches + lab characterization)
    └── Prueba1_demo_v2.1.1/                       # Latest Vivado project (.xpr, RTL sources & Nexys4DDR.xdc)
```

---

## How to Build & Run (AMD Vivado)

### Hardware Setup
* **Board:** Digilent **Nexys 4 DDR** (Xilinx Artix-7 `XC7A100T-1CSG324C`).
* **Storage:** FAT32-formatted MicroSD/MicroSDXC card (512-byte sectors) containing 16-bit PCM `.WAV` tracks (`CHILL.WAV`, `BIANCHE.WAV`, `STARWARS.WAV`).
* **Peripherals:** **TI TAS2110** Class-D amplifier module on **Pmod JB** (driving a `4 Ω` / `8 Ω` speaker) + **16× APA102** RGB LED strip on **Pmod JA**.

### Synthesis & Programming Steps
1. Open `Practica/Prueba1_demo_v2.1.1/Prueba1_demo_v2.1.1.xpr` in **AMD Vivado Design Suite 2024.x / 2025.x**.
2. Review RTL hierarchy starting from `top_system.vhd` and pin mappings in `Nexys4DDR.xdc`.
3. Run **Run Synthesis → Run Implementation → Generate Bitstream**.
4. Program the Nexys 4 DDR via **Hardware Manager** (optionally inspect internal buses and FIFO flags live via **Vivado ILA**).

---

## Author

* **Nizar El Azeouzi Amine** — M.Sc. in Electronic Systems Engineering (MUISE), Universidad Politécnica de Madrid (UPM).
