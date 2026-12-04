# TFM-UPM: FPGA Digital Audio Player & LED Controller

RTL implementation of a standalone PCM digital audio player and APA102 LED strip controller on an **AMD/Xilinx Artix-7 (`XC7A100T-1CSG324C`)** using a Digilent **Nexys 4 DDR** board. All protocol handling—SD card initialization, FAT32 traversal, dual-clock buffering, I2C amplifier configuration, and Philips I2S serialization—runs directly in synchronous VHDL/Verilog without a soft-core or external MCU.

Developed as the Master's Thesis (TFM) for the M.Sc. in Electronic Systems Engineering (MUISE) at the Universidad Politécnica de Madrid (UPM).

## Architecture

The design spans three clock domains generated from the board's `100 MHz` oscillator (`E3`) via `clk_wiz_0`: `100 MHz` for user interface/I2C/LED control, `50 MHz` for the 1-bit native SD/FAT32 engine, and `12.288 MHz` for exact `48 kHz` I2S audio framing.

```mermaid
flowchart LR
    CLK["clk_wiz_0\n100 MHz -> 50 MHz + 12.288 MHz"] --> TOP

    subgraph TOP["top_system.vhd (Artix-7 XC7A100T)"]
        SD["sd_file_reader.v\nsd_reader.v + sdcmd_ctrl.v\n(50 MHz · CRC-7 LFSR)"]
        FIFO["16 kB Dual-Clock FIFO\n(CDC 50 MHz -> 12.288 MHz)"]
        PLAY["audio_player.vhd\n(PCM 16-bit extractor)"]
        I2S["i2s_transceiver.vhd\n(Philips I2S TX)"]
        I2C["tas2110_i2c_ctrl.vhd\ni2c_master.vhd (100 kHz)"]
        LED["apa102_ctrl.vhd\n+ 7-seg 125 Hz MUX"]

        SD -->|"8-bit stream (520.8 kB/s)"| FIFO
        FIFO -->|"prog_full @ 15 kB\n96.0 kB/s"| PLAY
        PLAY --> I2S
        I2C -.->|"amp_is_on"| SD
    end

    MICROSD["MicroSDXC (FAT32)"] <-->|"SD 1-bit"| SD
    I2C -->|"Pmod JB"| AMP["TI TAS2110 Class-D Amp"]
    I2S -->|"Pmod JB"| AMP
    LED -->|"Pmod JA"| STRIP["16x APA102 RGB Strip"]
```

## Pinout & Board Controls (`Nexys4DDR.xdc`)

Active constraints for the latest release ([`Nexys4DDR.xdc`](Practica/Prueba1_demo_v2.1.1/Prueba1_demo_v2.1.1.srcs/constrs_1/new/Nexys4DDR.xdc), `LVCMOS33`):

| Interface | Signal | Package Pin | Board Connector / Function |
| :--- | :--- | :---: | :--- |
| Clock / Reset | `clk_100Mhz_0` / `reset_n_0` | `E3` / `C12` | 100 MHz oscillator / `CPU_RESETN` |
| I2C (TAS2110) | `i2c_scl_0` / `i2c_sda_0` | `D14` / `F16` | Pmod JB[1:2] (100 kHz control bus) |
| I2S (TAS2110) | `i2s_bclk_0` / `i2s_lrclk_0` / `i2s_dout_0` | `G16` / `H14` / `E16` | Pmod JB[3,4,7] (PCM 16-bit audio) |
| APA102 LEDs | `led_clk_0` / `led_data_0` | `C17` / `D18` | Pmod JA[1:2] (100 kHz 2-wire RGB) |
| Gain / Limiter | `sw_amp_0[4:0]` / `sw_lim_0` | `L16..T18` / `T13` | `SW[5:1]` (`AMP_LEVEL 01h..14h`) / `SW[11]` (`LIMB_EN`) |
| Audio Clocks | `sw_lrclk_0[1:0]` / `sw_bclk_0[2:0]` | `U18, R13` / `T8, U8, R16` | `SW[7:6]` (`24..192 kHz`) / `SW[10:8]` (`3.072..24.576 MHz`) |
| Telemetry | `LED_out_0[15:0]` | `H17..V11` | SDHCv2 card status, file found, FIFO flags, SD FSM state |

## Design Decisions & Bench Measurements

Experimental bench measurements were taken with Vivado ILA and a Hanmatek DOS1102 oscilloscope (`110 MHz`, `1 GSa/s`). Full derivations and scope traces are documented in [`informe_caracterizacion_i2c_audio_tas2110.md`](informe_caracterizacion_i2c_audio_tas2110.md).

- **I2C SCL Push-Pull vs. Open-Drain:** The Nexys 4 DDR Pmod headers lack external `2.2–4.7 kΩ` pull-ups. Using the Artix-7 internal weak pull-up (`~20 kΩ`) with `~70 pF` bus capacitance yields `t_r ≈ 1.19 µs`, violating the NXP UM10204 `1 µs` limit for Standard-mode (`100 kHz`). Because the FPGA is the sole master and the TAS2110 SCL pin is strictly High-Z input (no clock stretching), driving `i2c_scl` push-pull is contention-free and achieves a measured `t_r = 36 ns` (`Capturas-Osciloscopio/Prueba_1_I2C/`).
- **TAS2110 BTL Output Level:** Sweeping `PB_CFG1` (`AMP_LEVEL` `01h` to `14h`, `3.76 Vpk` to `11.23 Vpk`) confirmed the `10.20 V` Class-H boost rail and showed that `01h` (`3.76 Vpk` / `8.5 dBV`) avoids speaker clipping and `140 °C` OTE thermal shutdowns on a `1 W` transducer (`Capturas-Osciloscopio/Prueba_2_EtapaPotencia/`).
- **FAT32 Track-Switching Fixes (`v2.0+`):** Fixed three hardware bugs found during bring-up: (1) latching `root_dir_cluster` and `root_dir_sector_fat32` so PCM payload bytes cannot overwrite directory metadata; (2) gating track-switch resets on `~rbusy` instead of waiting for `read_done` when the FIFO sits at `prog_full` (~96% of playback time); and (3) fixing byte-8 SFN matching for 8-character filenames (`CHILL.WAV`, `BIANCHE.WAV`, `STARWARS.WAV`).

## Repository Layout

```text
TFM-UPM/
├── informe_caracterizacion_i2c_audio_tas2110.md   # Lab report: I2C SCL integrity & TAS2110 BTL power sweep
├── Capturas-Osciloscopio/                         # Raw .bmp oscilloscope captures
│   ├── Prueba_1_I2C/                              # Open-drain vs. push-pull at 100 kHz / 400 kHz
│   ├── Prueba_2_EtapaPotencia/                    # BTL gain sweeps (Con_limitador / Sin_limitador)
│   └── Prueba_4_I2S_BCLK/                         # I2S BCLK captures
├── Documentacion/                                 # Datasheets (Artix-7, Nexys 4 DDR, TAS2110, APA102, ES8388S)
│   └── Protocolos/                                # NXP I2C/I2S, SD Physical Layer, Microsoft FAT32 specs
└── Practica/
    ├── Prueba1/                                   # Initial BRAM ROM baseline + wav_to_coe.py
    ├── Prueba1_demo_v1.0/                         # BRAM playback (160k samples) + TAS2110 I2C + APA102
    ├── Prueba1_demo_v1.1/                         # Migration to 1-bit SD reader + 16 kB dual-clock FIFO
    ├── Prueba1_demo_v2.0/                         # Full FAT32 multi-track engine + deadlock/SFN fixes
    ├── Prueba1_demo_v2.1/                         # Runtime switch matrix for lab characterization
    └── Prueba1_demo_v2.1.1/                       # Latest Vivado project (start here)
        └── Prueba1_demo_v2.1.1.srcs/
            ├── sources_1/new/                     # RTL: top_system.vhd, audio_player.vhd, i2s_transceiver.vhd,
            │                                      #      tas2110_i2c_ctrl.vhd, i2c_master.vhd, sd_*.v, apa102_ctrl.vhd
            └── constrs_1/new/Nexys4DDR.xdc        # Physical pin & clock constraints
```

**Where to start:** Open [`Practica/Prueba1_demo_v2.1.1/Prueba1_demo_v2.1.1.srcs/sources_1/new/top_system.vhd`](Practica/Prueba1_demo_v2.1.1/Prueba1_demo_v2.1.1.srcs/sources_1/new/top_system.vhd) to follow the full RTL hierarchy, [`informe_caracterizacion_i2c_audio_tas2110.md`](informe_caracterizacion_i2c_audio_tas2110.md) for hardware measurements, or [`Practica/Prueba1/wav_to_coe.py`](Practica/Prueba1/wav_to_coe.py) for the WAV-to-COE converter used in `v1.0`.

## Synthesis & Flashing

**Requirements:** AMD Vivado 2024.x / 2025.x, Digilent Nexys 4 DDR, FAT32 MicroSD card (512-byte sectors) with 16-bit PCM `.WAV` files, TI TAS2110 module (Pmod JB), 4–8 Ω speaker, and 16-LED APA102 strip (Pmod JA).

1. Open `Practica/Prueba1_demo_v2.1.1/Prueba1_demo_v2.1.1.xpr` in Vivado.
2. Run **Synthesis -> Implementation -> Generate Bitstream**.
3. Connect the Nexys 4 DDR over USB-JTAG and program via **Hardware Manager**.
4. Place `CHILL.WAV`, `BIANCHE.WAV`, or `STARWARS.WAV` in the root directory of the FAT32 MicroSD card and verify `SW[5:1]` is set to `00001` (`01h`, `3.76 Vpk`) before enabling playback.
