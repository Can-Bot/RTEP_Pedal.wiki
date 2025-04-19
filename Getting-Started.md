## Requirements

Before proceeding, make sure you have:

- Raspberry Pi with a Debian-based OS
- Git and bash
- Internet access for installing packages and dependencies
- A WAV file input for testing (e.g., `input.wav` at 44.1 kHz mono)

> 🎵 The project supports mono WAV files at 44.1 kHz. Stereo and variable sample rates are currently unsupported in real-time mode.

---

## Hardware Needed

This project is designed to run on embedded systems with real-time constraints.

To deploy it on a Raspberry Pi:

- Simply run the `init.sh` script as detailed below.
- Ensure your Pi has:
  - A sound card or USB audio interface
  - A wired or SSH-accessible network connection
  - Adequate cooling (recommended for continuous operation)

---

## Software Setup

The recommended way to get started on **any Linux system** (including Raspberry Pi) is by using the provided setup script:

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/RTEP_Pedal.git
cd RTEP_Pedal/code
```

### 2. Install Dependencies

```bash
chmod +x init.sh
./init.sh
```

This script installs all the necessary packages, including:
- `libsndfile`
- `libasound2-dev`
- `cmake`, `clang-tidy`, `g++`, and more
- Clones the Signalsmith Stretch DSP library

> This script is **idempotent** — safe to run multiple times.

### 3. Build the Project

```bash
chmod +x build.sh
./build.sh
```

### 4. Run Tests (Optional)

You can verify functionality with the included unit and functional tests:

```bash
./unit_test.sh
./test.sh
```

Or clean everything and run fresh:

```bash
./clean_run.sh    # rebuilds and runs from scratch
```

---

That's it! You’re ready to begin processing audio in real-time. For usage examples and chain configuration, visit the **![Getting Started](https://github.com/Can-Bot/RTEP_Pedal/wiki/Expanding-the-Pedal)** wiki page.
