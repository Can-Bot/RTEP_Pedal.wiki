# Hardware Architecture
![Hardware USB flow diagram](https://github.com/Can-Bot/RTEP_Pedal/blob/main/images/Hardware/HW_USBflow.png)
Since the CODEC does not yet function reliably, a USB sound card is connected to the RPi for audio in and out using USB Audio. Attached to the top of the Pi is the harmoniser HAT PCB which contains the currently unused CODEC and audio connectors as well as the encoders for control of the GUI. The GUI is displayed on a separate OLED display HAT attached to the top of the harmoniser HAT.

# Software Architecture

![Software Class Diagram](https://github.com/Can-Bot/RTEP_Pedal/blob/main/images/Software/code_diagram.drawio.png)

## Design Patterns Used

1. Strategy Pattern

* Where: `Effect` base class + derived classes (`Gain`, `Fuzz`, `Harmonizer`)
* Why: Allows runtime selection of DSP algorithms without modifying the processing logic.
* Advantage: Easily extensible. New effects can be plugged in with minimal change to the system.

2. Factory Pattern
* Where: `EffectFactory` creates `Effect` objects based on string identifiers from config.
* Why: Decouples effect creation from the main logic.
* Advantage: Supports loading effect chains dynamically from a file. Centralizes effect registration logic.

3. Command Pattern (Variant)
* Where: `Effect::process()` encapsulates the transformation of a `Sample`.
* Why: Each effect command encapsulates its operation and parameters.
* Advantage: Enables tracing, rollback, and sequential logging of transformations per sample.

4. Double Buffering (Hot Swap)
* Where: `DigitalSignalChain` maintains two buffers (`chains[2]`) and atomically swaps the active one.
* Why: Allows the system to update the effect chain without stopping real-time audio processing.
* Advantage: Ensures zero-latency reconfiguration and avoids race conditions.

5. Decorator (Implicit)
* Where: `Sample` accumulates a history of applied effects via `addEffect()`.
* Why: Provides transparent augmentation of the sample with trace metadata.
* Advantage: Helps in debugging and testing without altering the core processing.