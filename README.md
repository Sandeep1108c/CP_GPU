# Custom FPGA-Based 2D GPU & Edge AI Console — *"Find the Thief"*

**Institution:** Woxsen University — School of Technology  
**Supervisor:** Dr. Bhanu Prakash  
**Hardware Targets:** Sipeed Tang Nano 20K (Gowin `GW2AR-LV18QN88C8/I7`) + ESP32-S3-DevKitC-1  

A custom 2D graphics card built from scratch in **synthesizable Verilog RTL**, paired over SPI with an **ESP32-S3** host running a custom **4.79M-parameter INT8 nanoGPT** model completely offline. Together, they power *"Find the Thief"*, an interactive 640×480 @ 60 Hz HDMI mystery RPG.

---

## Project Highlights

- **Custom 2D GPU in Verilog (`rtl/`):** Built without soft-core CPUs or vendor GPU IP — includes clock generation (`rPLL`), 640×480 @ 60 Hz VESA timing, a 256-color RGB palette LUT, 3-channel DVI/HDMI TMDS encoders, a hardware sprite blitter, a Bresenham line/rectangle rasterizer, and an 8 MB SDR SDRAM controller with a 4-port priority arbiter.
- **Burst-Read SDRAM Bandwidth Fix:** Uses sequential `BL=4` burst prefetching into dual ping-pong line buffers, keeping display scanout under 45% of scanline time so >55% of SDRAM bandwidth stays free for real-time rendering and tear-free double-buffered page flips.
- **10/10 Hardware Testbenches (`sim/tb/`):** Verified in Icarus Verilog across unit and full-frame integration tests (including 546 SDRAM timing/stress vectors).
- **Offline Edge AI (`ai/`):** Custom 4.79M-parameter Transformer (`nanoGPT`) conditioned on `<|culprit|>` tokens across 4 alternate mystery storylines, quantized to INT8 (~4.78 MB) for embedded execution.
- **Complete 2D Art Pipeline (`game_assets/`, `assets/`):** Custom pixel-art spritesheets, portraits, world tiles, and clue props compiled into 256-color indexed binary/C header formats.

---

## System Architecture

![System Architecture Diagram](docs/system_architecture_diagram.png)

```mermaid
flowchart LR
    ESP["ESP32-S3 Host (240 MHz)<br/>Game Loop + INT8 nanoGPT"]
    SPI["4-Wire SPI Bus (4 MHz)<br/>MOSI: Draw Commands<br/>MISO: Busy & Buffer Telemetry"]
    DEC["SPI Slave & Command Decoder<br/>(spi_slave.v, cmd_decoder.v)"]
    ENG["2D Engines<br/>Blitter + Rasterizer"]
    ARB["4-Port SDRAM Arbiter<br/>(Scanout Priority 0)"]
    MEM["8 MB 32-bit SDR SDRAM<br/>Front / Back Buffers + Sprites"]
    OUT["Video Scanout -> Palette LUT -> TMDS PHY<br/>(640x480 @ 60 Hz HDMI)"]

    ESP --> SPI --> DEC --> ENG --> ARB --> MEM --> OUT
    DEC -.->|"Telemetry"| ESP
```

### Hardware Interconnect (ESP32-S3 ↔ Tang Nano 20K)

| Signal | ESP32-S3 | Tang Nano 20K | Purpose |
| :--- | :--- | :--- | :--- |
| `SPI_CS_N` | GPIO 10 | Pin 86 | Active-low chip select |
| `SPI_SCLK` | GPIO 12 | Pin 49 | 4 MHz SPI clock (Mode 0) |
| `SPI_MOSI` | GPIO 11 | Pin 48 | Host → FPGA draw commands |
| `SPI_MISO` | GPIO 13 | Pin 51 | FPGA → Host status & buffer telemetry |
| `OSC_CLK` / `RST_BTN` | — | Pin 4 / Pin 88 | 27 MHz oscillator & active-low reset |
| `HDMI_CLK±`, `HDMI_D0..2±` | — | Pins 33–40 | Differential DVI/HDMI video output |

---

## Repository Guide (Where Everything Lives)

```text
CP_GPU/
├── rtl/                        # Synthesizable Verilog RTL for the custom 2D GPU (15 modules)
│   ├── top_board.v             # Physical board wrapper (pins, reset, diagnostic LEDs)
│   ├── gpu_top.v               # Top-level GPU core wiring all engines together
│   ├── gowin_rpll.v            # PLL: 27 MHz -> 126 MHz serial & 25.2 MHz pixel clocks
│   ├── vga_timing.v            # 640x480 @ 60 Hz VESA sync generator
│   ├── video_scanout.v         # BL=4 burst SDRAM scanout + ping-pong line buffers
│   ├── palette_lut.v           # 256 x 24-bit RGB Color Lookup Table (BRAM)
│   ├── tmds_encoder.v          # DVI 1.0 8b->10b TMDS encoder (3 channels)
│   ├── hdmi_tx.v               # Differential TMDS serializer / PHY output
│   ├── sdram_ctrl.v            # 64 Mbit (8 MB) 32-bit SDR SDRAM controller
│   ├── sdram_arbiter.v         # 4-port priority arbiter (Scanout > Blitter > Rasterizer > Upload)
│   ├── blitter.v               # Hardware 2D sprite blitter (flip X/Y, transparency)
│   ├── rasterizer.v            # Hardware Bresenham line, rectangle & screen clear engine
│   ├── spi_slave.v             # 4-wire SPI slave interface
│   ├── cmd_decoder.v           # Command parser & GPU register/telemetry controller
│   └── color_generator.v       # 8-bar test pattern generator
│
├── sim/                        # Icarus Verilog verification suite
│   ├── tb/                     # 10 Verilog testbenches (unit + full-system tests)
│   ├── models/                 # Behavioral SDRAM & rPLL simulation models
│   ├── reference/              # Open-source SDRAM reference designs
│   └── waves/                  # GTKWave signal layout config (gpu_waves.gtkw)
│
├── constraints/
│   └── tang_nano_20k.cst       # Physical pinout & I/O constraints for Tang Nano 20K
│
├── gowin/                      # Gowin EDA project & synthesis/PnR timing reports
│   └── tang_nano_20k_gpu.gprj  # Gowin IDE project file
│
├── firmware/                   # ESP32-S3 host firmware (Arduino + C drivers)
│   ├── esp32_gpu_demo/         # Ready-to-flash Arduino sketch, SPI GPU driver & tables
│   ├── include/                # Shared C headers (command opcodes, sprites, dialogue)
│   └── src/                    # Core C SPI command encoder & main firmware logic
│
├── ai/                         # Custom 4.79M-param nanoGPT model & game runtime
│   ├── model.py                # Transformer architecture (nanoGPT)
│   ├── tokenizer.py            # BPE tokenizer
│   ├── prepare_data.py         # Dataset preparation pipeline
│   ├── train.py                # Training script
│   ├── export_int8.py          # INT8 quantization exporter (model_int8.bin + C header)
│   ├── generate.py / intent.py # Constrained dialogue generation & intent routing
│   ├── play_game.py            # Interactive RPG runner (PC / hardware bridge)
│   ├── checkpoints/            # Trained model weights (best.pt, final.pt)
│   ├── export/                 # Quantized INT8 binary & nanogpt_config.h
│   └── test_*.py               # Automated dialogue, clue-chain & intent verification scripts
│
├── game_assets/                # LibreSprite (.aseprite/.ase) sources & PNG sprite exports
├── assets/                     # Indexed binary palette/sprites & showcase renders
├── docs/                       # Full engineering reports (PDF, DOCX, MD) & architecture visuals
└── tools/                      # Build, simulation, flashing & asset conversion scripts
```

### Quick File Reference for Evaluators

| Want to inspect... | Open this file |
| :--- | :--- |
| Complete engineering report & test results | [`docs/Final_Presentation_Project_Report.md`](docs/Final_Presentation_Project_Report.md) or [`.pdf`](docs/Final_Presentation_Project_Report.pdf) |
| Core GPU Verilog modules | [`rtl/gpu_top.v`](rtl/gpu_top.v), [`rtl/sdram_arbiter.v`](rtl/sdram_arbiter.v), [`rtl/video_scanout.v`](rtl/video_scanout.v), [`rtl/blitter.v`](rtl/blitter.v), [`rtl/rasterizer.v`](rtl/rasterizer.v) |
| Hardware verification (10 testbenches) | [`tools/run_all_sims.ps1`](tools/run_all_sims.ps1) and [`sim/tb/`](sim/tb/) |
| Gowin FPGA pinout & synthesis reports | [`constraints/tang_nano_20k.cst`](constraints/tang_nano_20k.cst) and [`gowin/impl/pnr/`](gowin/impl/pnr/) |
| ESP32-S3 SPI command driver & demo | [`firmware/esp32_gpu_demo/esp32_gpu_demo.ino`](firmware/esp32_gpu_demo/esp32_gpu_demo.ino) and [`firmware/src/gpu_commands.c`](firmware/src/gpu_commands.c) |
| Custom nanoGPT model & INT8 quantization | [`ai/model.py`](ai/model.py) and [`ai/export_int8.py`](ai/export_int8.py) |
| Sprite assets & showcase | [`assets/raw/master_spritesheet_overview.png`](assets/raw/master_spritesheet_overview.png) |

---

## How to Run & Verify

### 1. Run All 10 Hardware Simulations (Icarus Verilog)
Requires `iverilog` and `vvp` installed on your PATH:
```powershell
powershell -ExecutionPolicy Bypass -File tools/run_all_sims.ps1
```
Waveforms (`.vcd`) are saved to `sim/waves/` and can be opened in GTKWave (e.g., `gtkwave sim/waves/gpu_waves.gtkw`).

### 2. Synthesize & Flash the FPGA (Tang Nano 20K)
- Open `gowin/tang_nano_20k_gpu.gprj` in **Gowin EDA** to inspect RTL synthesis, placement, routing, and timing reports.
- Flash the generated bitstream using `tools/flash_board.ps1` (or Gowin Programmer).

### 3. Flash ESP32-S3 Host Firmware
- Open `firmware/esp32_gpu_demo/esp32_gpu_demo.ino` in Arduino IDE, select **ESP32S3 Dev Module**, and upload.

### 4. Test the Edge AI & Game Loop on PC
```bash
cd ai
python test_chains.py      # Verify deterministic clue chains across all 4 culprit storylines
python play_game.py        # Run the interactive RPG dialogue loop
```
