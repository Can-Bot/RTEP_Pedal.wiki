# Hardware
For any guitar pedal, audio must be sent in, processed depending on a user's chosen settings and then output again. These user inputs (rotary encoders), user outputs (display), and audio in/out must be connected to the Raspberry Pi 5 (RPi) via the 40-pin header.

## Planning
![Diagram showing hardware configuration with stacked boards.](https://github.com/Can-Bot/RTEP_Pedal/blob/main/images/Hardware/HW_I2Sflow.png)
### User Interface
Since the functionality of the pedal from the beginning was nebulous, it was important to have a configurable interface that can adapt to the features that are added. To achieve this, it was decided that a set of rotary encoders with a GUI on a display would allow for many functions on each encoder and clear communication of what the controls do.

Small screens for the Raspberry Pi are plentiful, coming in the HAT format which attaches to the 40-pin header. A small 128x32 OLED display was chosen due to its compact size, great contrast, and low price. This can attach at the top of a "stack" of boards attached to this 40-pin header.

Bourns' PEC11R-4220F-S0024 was chosen due to the low price and availability with a fine 24PPR resolution. The selected model includes detents for a pleasant tactile feel and an embedded switch giving access to more functionality.
Due to the limited number of GPIO pins available on the RPi and with each rotary encoder requiring three, an I2C I/O expander (MCP23017) was chosen to reduce the pin usage while still triggering interrupts for real-time programming. This is achieved by having the state of each of its 16 pins available over the I2C bus, requiring a two-pin connection as opposed to the nine pins before.

### Audio In/Out
Since Raspberry Pis no longer have audio jacks, audio can be sent in or out by means of HDMI or Bluetooth natively which are needlessly complicated solutions when video or wireless capabilities are not required. Alternatively, a USB audio interface can be connected which contains its own amplification for inputs and outputs but must be connected over a USB cable. 
Ultimately, it was decided that I2S audio would be used. This serial protocol is designed specifically for on-board stereo audio signals between ADCs and DACs, but using a single CODEC chip means that stereo audio in and out capabilities can be on a small PCB connected direct to the Raspberry Pi's 40-pin connector. No Cables Required!

Since CODEC packages are small and Glasgow University's PCB manufacturing is limited, the Wolfson (now Cirrus Logic) WM8960 stereo CODEC was selected as Sparkfun sells a breakout board which contains a clock and expands the necessary pins to standard 2.54mm pitch which is easy to solder and probe.

## PCB Design
The Schematic and PCB are available in [Schematics/](https://github.com/Can-Bot/RTEP_Pedal/tree/main/Schematics) as a KiCAD 9.0 project.
![PCB ](https://github.com/Can-Bot/RTEP_Pedal/blob/main/images/Hardware/PCB_nocaption.png)
### Pi HAT+ Standard
https://datasheets.raspberrypi.com/hat/hat-plus-specification.pdf
The Raspberry Pi HAT+ specification expands on the HAT format which was created as a system for anyone to create their own PCB to attach to the RPi's 40-pin header and retain compatibility with different boards. HATs using this standard must connect to the 40-pin header, have at least one mounting hole that matches with the Pi, and contain an EEPROM to store board info. 
As this PCB is large in comparison to a RPi, all four mounting holes are passed through. Additionally, a female connector is on the underside for connecting to the Pi, and a male header on the topside which allows for connecting additional HATs. While a specification exists for stacking HATs such as this, these "stackable" boards must only connect to the `ID` pins which means no I2S or I2C.

### I/O Expander
<img width="833" alt="image" src="https://github.com/user-attachments/assets/82eb29b6-1aaa-4d08-9b65-cc9f44754e8f" />
The 16-bit I/O expander contains two 8-bit banks of GPIO, where each can have separate interrupts. These interrupt pins are connected directly to GPIO17 and 27 on the RPi. Each encoder's "switch pin is connected to the relevant bank B pin meaning that pressing a switch generates interrupt 1, while rotating the encoders generate interrupt 2 as they are all connected in bank A.

### CODEC Connections
<img width="608" alt="image" src="https://github.com/user-attachments/assets/b667eaaf-63bd-426d-af8a-41afb6f647d5" />
Following the default configuration of the breakout board, 5V is supplied to VIN which supplies SPKVDD and AVDD, and 3V3 which supplies the digital circuitry. Since the pedal is unlikely to be connected directly to speakers, the headphone output was used which is a lower voltage signal closer to line out.
I2C is connected to the RPi to allow for changes to registers for configuration and I2S is connected for the audio stream in and out of the CODEC.

### Debug Capabilities
Since something always goes wrong, various headers are included to make debugging easier. Separate headers are included for access to power, I2C, I2S, and the write-protect jumper can be connected to enable writing to the EEPROM.
![Image showing the header pinout on the PCB](https://github.com/Can-Bot/RTEP_Pedal/blob/main/images/Hardware/PCB_headers.png)

## Testing
### Audio Testing (Harvey and Alex)
The WM8960 CODEC has an ALSA SoC Audio driver integrated in Linux which allows control and I/O using ALSA which handles the device configuration and control. In order to communicate with this driver, I2C (for control of the CODEC settings) and I2S (for the audio stream) must be enabled in the boot configuration and the overlay for the WM8960 selected. The below lines were added (or uncommented if already present) to the /boot/firmware/config.txt file.
```shell
dtparam=i2c_arm=on
dtparam=i2s=on
dtoverlay=wm8960-soundcard
```
When using aplay and arecord to test the audio playback and recording functionality, valid I2S data was detected in both directions to and from the CODEC, however no audio was heard at the 3.5mm output. Both left and right output pins were held at -1.86V as shown below, indicating some sort of hardware failure.
![Image of Oscilloscope showing -1.86V on CODEC headphone outputs](https://github.com/Can-Bot/RTEP_Pedal/blob/main/images/Hardware/CODEC_HPout.jpeg)
It was found that the power connections on the schematic were incorrect (AVDD disconnected and regulator not enabled), but fixing these issues unfortunately did not result in usable audio.

At this point, less than a week remained before the deadline due to parts shipment being delayed by a month, so audio recording and playback shifted to the USB audio interface method which is less elegant, but also less error-prone with time running thin. If time allows before the demonstration, additional work will be done to try and get the CODEC working, but this is low priority as the code will be virtually identical for any ALSA output of equal sample rate.

A Lexicon Alpha audio interface was plugged into the RPi with a USB cable and a guitar was plugged into the instrument output. Using the command `arecord -D hw:2,0 -f cd | aplay -D hw:2,0` which plays on audio device 2 (the audio interface) at CD quality. This proved that input and output was functional but the latency was significant, being in the hundreds of milliseconds. This latency was minimised by reducing the buffer size to the point where the effect on audio quality was neglible but with much lower latency.

### Screen Testing (Murray)
Waveshare hosts a wiki for the chosen display at https://www.waveshare.com/wiki/2.23inch_OLED_HAT which contains c demo code for the RPi. When built, this was plug-and-play and development on the GUI could be started. The screen uses the SSD1305 OLED driver to control the display, and it was possible to leverage the libraries provided by Waveshare for configuration and control of the SSD1305. The background of the screen in runtime is a representation of a piano screen which was drawn in Asesprite software and stored as a bitmap in hex format. The SSD1305 has an internal buffer which holds the last state until power is lost, so updates to the display are only required in the event of a change, preventing the need for regular updates. This allowed for the display drivers to only be called when an encoder is manipulated, so the impact on system performance is minimal.

### Encoder Testing (Nicolas)
The encoders used are quadrature stepped encoders with push switches integrated. The encoder output has two pins hat change their state out of phase. The phase difference determines the direction of rotation while the push switch is a simple SPST (Single Pole Single Throw). The IO interface adds a layer of complexity, as the raspberry Pi cannot read the pin states but has to ask the IO interface to get the values over I2C. This adds a driver in-between the encoders and the encoder handler, which holds all the communication to the IO interface.

The IO interface has an interrupt pin that triggers and captures the state of all pins when one pin changes its state. The encoder handler hence holds the interrupt handler and does two things, figure out what pin caused the interrupt and what action should be set to the UI handler. The push switches are straight forward to interpret (on/off) while the encoders need the two pins compared to understand the phase difference and decide the direction of rotation.

The final implementation is a software debounce, as the rotary encoders are quite noisy and their pins are unstable. When the interrupt triggers, it is directly disabled to not trigger from the noise. It then figures out the action, and finally triggers a one-shot timer of around 1 millisecond that re-enables the interrupt at the end of the debounce time.

# Software Development Process

The development of the Real-Time Harmoniser Pedal followed a structured and collaborative process, aligning closely with industry best practices and real-time embedded system principles.

---

## Planning

To ensure efficient workload distribution and high cohesion, the team leveraged the project's software architecture to assign clear responsibilities:

- **Djan**: Developed the `DigitalSignalChain`, implemented standard effects (Gain, Fuzz, OctaveDoubler), handled configuration loading, and led the testing infrastructure.
- **Alex**: Engineered the `Harmonizer` DSP module and designed audio input/output pipelines.
- **Harvey**: Supported the implementation of audio drivers and interfacing with ALSA for real-time audio I/O.
- **Nicolas**: Implemented encoder input handling and system-side UI interaction logic.
- **Murray**: Developed the user interface and display logic for the OLED screen.

**Agile Development**:
- The team used **biweekly scrums** to assess progress and reassign tasks based on blockers or emerging needs.
- **GitHub Issues** and **Milestones** were used to track tasks and document feature completion, ensuring transparency and traceability.

---

## Design

The architecture was purpose-built to align with real-time programming best practices and maximise scores per the RTES course marking scheme. Key decisions include:

- **Modular Class Hierarchies** using polymorphism and an `EffectFactory` for runtime extensibility.
- **Double-buffered hot-swappable signal chains** for zero-downtime configuration reloads.
- **No dynamic memory allocation** in real-time paths, pre-allocating buffers and avoiding STL containers during audio processing.
- **Thread safety** achieved with atomic state flags and design-level lock avoidance.

---

## Testing

The project included a **multi-layered testing strategy**:

- **Unit Tests**:
  - Implemented using GoogleTest and available under `src/test/unit_tests`.
  - All effects and DSP modules were tested in isolation with both value and behaviour checks.

- **Integration & Functional Testing**:
  - A test harness (`func_test`) simulates full sample-by-sample pipeline processing with mock I/O modules.
  - Coverage includes configuration parsing, chain switching, and chained effect application.

- **Continuous Integration (CI)**:
  - GitHub Actions was used to automatically:
    - Build the system
    - Run all unit and functional tests
    - Lint and validate code consistency
    - Upload build artifacts and logs

---

This structured, test-driven, and collaborative approach ensured that the software remained stable, scalable, and real-time capable throughout the development cycle.

---

# Software Architecture

The Real-Time Harmoniser Pedal is built around a modular, layered architecture that rigorously follows real-time system design principles. All components are optimised for deterministic timing, extensibility, and low-latency performance — fulfilling the requirements of the RTES assessment scheme across implementation, correctness, design, and documentation.

---

## Key Modules

| Module                  | Responsibility                                                                 |
|-------------------------|----------------------------------------------------------------------------------|
| **Sampling Layer**      | Real-time audio I/O via ALSA (USB or I2S), handles audio buffers and timing.    |
| **Effect Interface**    | Polymorphic `Effect.h` base class, enables modular DSP effect implementations. |
| **Digital Signal Chain**| Hot-swappable real-time effect pipeline.                                        |
| **Effect Factory**      | Instantiates DSP modules using the Factory pattern.                             |
| **Configuration Loader**| Applies runtime configurations from `assets/config.cfg`.                        |
| **UI Layer**            | Rotary encoders and OLED GUI (via I2C) for local configuration.                 |

---

## Digital Signal Chain Design

The `DigitalSignalChain` class processes audio sample-by-sample using a **double-buffered signal routing design**. This ensures that changes to the effect pipeline (e.g., toggling or reordering effects) never interfere with the real-time thread.

### Double-Buffered Chains

- Internally holds two `Chain` instances:
  - One **active** for real-time processing.
  - One **inactive** for staging new configurations.
- When `loadEffectsFromFile()` is called, it populates the inactive chain.
- Once complete, an atomic pointer swap via `std::atomic<size_t> activeChainIndex` swaps the chains instantly and safely.

> ✅ This approach avoids locks and prevents glitches, aligning with real-time design best practices.

---

### Fixed Memory Allocation

- Each `Chain` has a **pre-allocated fixed-size array** (`MAX_EFFECTS = 4`) to store effects.
- This eliminates all heap allocations during runtime DSP, ensuring **predictable timing and cache performance**.

### Effect Processing Flow

Each incoming audio sample is passed into:

```cpp
applyEffects(Sample& sample, float setting)
```

The function:

- Retrieves the active chain.
- Iterates over enabled effects.
- Applies the `process()` method to transform the sample.
- Records the effect name for debugging/tracing.

```cpp
for (size_t i = 0; i < chain.count; ++i) {
    auto& effect = chain.effects[i].effect;
    float processed = effect->process(sample.getPcmValue(), setting);
    sample.setPcmValue(processed);
    sample.addEffect(chain.effects[i].name);
}
```

---

## Effect Registration via Factory Pattern

All effects (e.g., `Fuzz`, `Gain`, `Harmonizer`) are registered using a custom macro:

```cpp
REGISTER_EFFECT_AUTO(Harmonizer);
```

This expands to:

```cpp
EffectFactory::instance().registerEffect("Harmonizer", []() {
    return std::make_shared<Harmonizer>();
});
```

The factory handles:

- **Modular DSP extensibility** — any effect added to `src/effects/` and registered will automatically become configurable.
- **Linker visibility** — forced inclusion of symbols via `dsp/ForceEffects.cpp`.
- **Safe memory** — using `std::shared_ptr<Effect>` for lifetime management.

---

## Runtime Configuration System

Configuration is loaded from `assets/config.cfg` with lines like:

```
Gain,true,1.2
Harmonizer,true,5
```

- Parsed by the `Config` singleton.
- Each effect uses `parseConfig()` to extract values.
- Type-safe values are stored via `std::any`.
- Reloads can be triggered using `SIGUSR1`.

```bash
kill -SIGUSR1 $(pidof shred_pedal)
```

Internally, config changes are synchronised using a `shared_mutex`, ensuring **real-time safe reads** and deferred updates.

---

## Real-Time Architecture Benefits

| Design Feature             | Real-Time Benefit                                                     |
|----------------------------|------------------------------------------------------------------------|
| Double-buffered chains     | Zero-latency hot swaps without locking.                               |
| Fixed-size effect arrays   | No heap allocations during processing.                                |
| Factory-based effect instancing | Modular, extendable with full encapsulation.                   |
| `std::shared_mutex` usage  | Concurrent-safe config reads with lockless RT paths.                  |
| Atomic chain switching     | Ensures thread-safe live updates.                                     |
| `Effect::process()` pattern| Standardised sample-wise DSP contract for all modules.                |

## Configuration System

To support flexible, real-time reconfiguration of DSP effects and parameters, the pedal includes a thread-safe, extensible configuration module backed by a `Config` singleton class. This module is responsible for:

- Enabling/disabling effects at runtime
- Assigning control values (e.g., semitone shift, gain factor)
- Supporting hot-swapping configurations without interrupting the audio stream

### Format and File Loading

Configuration values are loaded from a human-readable CSV-style text file, typically located at:

```
assets/config.cfg
```

Each line in the config file has the format:

```
effect_name, enabled_flag, value
```

Examples:
```text
Gain,true,1.2
Fuzz,false,0
Harmonizer,true,3
```

- **effect_name**: the string name of the effect class (must match the registration name).
- **enabled_flag**: `true` or `false` (or `1` / `0`) indicating whether the effect is active.
- **value**: numeric or boolean value passed into the `Effect::process()` method.

Lines beginning with `#` or empty lines are ignored. Comments can also be placed at the end of a line.

### Runtime Behavior and Signal Integration

- Configuration reloads can be triggered at runtime via `SIGUSR1` using:

```bash
kill -SIGUSR1 <pid>
```

- This sets an atomic `updated` flag, which can be polled by other system modules (e.g., `main.cpp`, `DigitalSignalChain`) to reload the effects safely.

### Type Handling

Values are auto-parsed as:
- `bool` (if `true/false`)
- `float` (if decimal)
- `int` (if integer)
- `string` (fallback)

Values are stored using `std::any` to allow flexibility in effect-specific interpretation.

### Thread Safety

- Configuration values are protected using a `std::shared_mutex`:
  - Writers (`set()`) acquire exclusive lock.
  - Readers (`get()`, `contains()`) acquire shared locks.
- This design prevents race conditions between the real-time audio thread and UI/config reload logic.

### Integration with Effects

Each `Effect` subclass can query values using:

```cpp
auto config = Config::getInstance();
float gain = config.get<float>("Gain", 1.0f);
bool enabled = config.contains("Gain");
```

To respond to updates:

```cpp
if (Config::getInstance().hasUpdate()) {
    // Reconfigure signal chain
    Config::getInstance().clearUpdate();
}
```

---

## Harmonisation

The primary feature of this guitar harmoniser is the harmoniser itself. Harmonisation was done inside the harmoniser object, creating harmonies through pitch shifting samples directly from a PCM in the form of an ALSA buffer. The audio samples are retrieved from ALSA in real-time, processed for pitch shifting, and then output back to the ALSA buffer.

The pitch shifting processing was done with the help of the signalsmith-stretch library; By providing the desired semitone shift, a wav file can be pitch shifted by a certain number of semitones. Initially the process was to convert ALSA buffers into WAV files, pitch shift them and then convert them back into PCM values. However the time taken converting files into wavs proved to be far too long for the pedal to maintain its real time aspect, and thus the code was then adapted to work with audio buffers instead of WAV files.

![Blank Diagram (1)](https://github.com/user-attachments/assets/91aab6f4-f4ec-4439-8a88-eca6f9d15cf0)

Pitch shifting a buffer once allows the pedal to work somewhat as a virtual Capo, creating an output that is transposed up or down without physically changing the fret positions on the guitar. In order to create the chorus effect, this pitch shifting algorithm was applied multiple times, with the outputs added together in order to simulate the playing of a chord, or a "Chorus". The user has the ability to choose multiple different semitone values to use, and through this they can create a wide variety of effects such as chords, harmonies or octave doubling. All of this is generated in real time; throughout the development process a cpp library known as memory tracker was used in order to determine how much time the pitch shifting took. Any delays under 1ms were classed as being real time, and even with 8 semitones added on the top of the fundamental note, delays were rarely exceeding 0.1ms. Thus, the harmonising algorithm was determined to be a real time algorithm.

![S](https://github.com/user-attachments/assets/b6b4b359-96d5-4958-9383-93caef8c0a4c)


