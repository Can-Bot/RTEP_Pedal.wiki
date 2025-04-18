The **SHRED Pedal** is designed to be **modular** and **extensible**, allowing you to easily add new digital effects and customise your signal chain using a simple configuration file.

---

## 🧠 Digital Effects

Digital effects are modular signal processors that inherit from the `Effect` interface. Each effect processes audio samples independently and can be configured at runtime through the `assets/config.cfg` file.

### ✅ To Add a New Digital Effect

Follow these steps to implement and integrate your effect:

1. **Create the Effect Source File**
   - Add a new `.cpp` and `.h` file in the `src/effects/` directory.
   - Your class **must inherit from `Effect`** and override:
     - `float process(float sample, float setting)`
     - `void parseConfig(const std::string& line)`

2. **Register the Effect**
   - Add a `REGISTER_EFFECT_AUTO(YourEffectName);` macro at the bottom of your effect `.cpp` file.
   - Force link it by calling it explicitly inside `src/dsp/ForceEffects.cpp`:
     ```cpp
     std::make_shared<YourEffectName>();  // Ensures linker includes it
     ```

3. **Update Configuration File**
   - Open `assets/config.cfg`.
   - Add a line to toggle and configure your effect:
     ```
     YourEffectName,true,2.0
     ```
     - **First field**: Name (must match class name used in the factory)
     - **Second field**: Whether it's enabled (`true` or `false`)
     - **Third field**: The default control value (e.g., gain factor or transposition setting)

4. **Hot Reload the Chain**
   - The system uses **double-buffered hot-swappable chains**, so you can update the effect list by editing the config and reloading at runtime (if supported in your frontend).

---

## 🔧 Advantages of This Architecture

- 🔄 **Hot-swapping** of effect chains with zero downtime
- 🧱 **Modular** C++ design using interfaces and factories
- 💡 **Dynamic configuration** via `config.cfg` (ideal for web UI control or presets)
- 🧪 **Testable**: Effects are independently unit-tested
- ⚡ **Real-time friendly**: Pre-allocated memory and lock-free runtime signal path
