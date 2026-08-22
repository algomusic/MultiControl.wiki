# MultiControl API Reference

A single-header Arduino library for ESP32 GPIO management. MultiControl provides a unified interface for reading multiple input types — potentiometers, buttons, switches, rotary encoders, capacitive touch, and multiplexed buttons — with built-in debouncing, smoothing, and bank (preset) support.

---

## Table of Contents

- [Control Types](#control-types)
- [Constructor](#constructor)
- [Potentiometer](#potentiometer)
- [Button](#button)
- [Switch](#switch)
- [Rotary Encoder](#rotary-encoder)
- [Touch (ESP32)](#touch-esp32)
- [Multiplexed Button](#multiplexed-button)
- [Banks](#banks)
- [General Methods](#general-methods)

---

## Control Types

| Type | Code | Description |
|------|------|-------------|
| Potentiometer | `1` | Analog dial/knob reading with smoothing |
| Button | `2` | Digital button with debouncing and gesture detection |
| Switch | `3` | On/off digital switch |
| Rotary Encoder | `5` | Rotary encoder with optional push button |
| Touch | `0` | Capacitive touch sensing (ESP32-S3 optimised) |
| Multiplexed Button | `4` | Buttons via CD4051 multiplexer |

---

## Constructor

```cpp
MultiControl control(pin, type);
```

| Parameter | Description |
|-----------|-------------|
| `pin` | GPIO pin number |
| `type` | Control type code (see table above) |

```cpp
MultiControl control;  // default constructor, configure with setPin() and setControl()
```

---

## Potentiometer

### Reading

```cpp
int readPot();
```

Returns a potentiometer reading (0–1023) or a special code:

| Return Value | Meaning |
|--------------|---------|
| `0–1023` | Valid reading |
| `-1` | Below target, stationary (latched) |
| `-2` | Above target, stationary (latched) |
| `-3` | Floating/disconnected pin detected |
| `-4` | Below target, moved since last read (latched) |
| `-5` | Above target, moved since last read (latched) |

```cpp
int readPotChanged();
```

Returns the potentiometer value if changed since last read, otherwise `-1`.

### Smoothing Pipeline

**Based on:** ResponsiveAnalogRead by Damien Clarke (2016) for potentiometer smoothing

Raw readings pass through a 7-stage pipeline:

1. **4-sample median** — Noise rejection via network sort
2. **Floating pin detection** — Rejects erratic samples (spread > 50)
3. **Edge locking** — Snaps to 0 or 1023 near extremes
4. **Responsive smoothing** — EMA-based adaptive algorithm
5. **Hysteresis** — Suppresses small changes (default threshold: 3)
6. **Slewing** — Smooths rapid transitions
7. **Bank checking** — Handles preset values with latching

### Configuration

```cpp
void setSnapMultiplier(float val);    // Response speed (0.0–1.0), lower = smoother
void setActivityThreshold(float val); // Sleep threshold, higher = more aggressive
void setPotHysteresis(int val);       // Minimum change to report (default: 3)
void setSleepEnable(bool enabled);    // Enable sleep mode to reduce jitter
```

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| `snapMultiplier` | `0.05` | `0.0`–`1.0` | Controls response speed. Lower values produce smoother output with more lag. `0.0` = maximum smoothing, `1.0` = no smoothing (raw passthrough). |
| `activityThreshold` | `4.0` | `1.0`–`20.0` | Threshold for sleep mode activation. Higher values require more movement to wake from sleep. Values above ~10 may cause sluggish response. |
| `potHysteresis` | `3` | `0`–`100` | Minimum delta to report a new value. Set to `0` for no hysteresis. Values of `1`–`5` work well for most pots; higher values reduce jitter but mask small movements. |
| `sleepEnable` | `true` | — | Reduces jitter when pot is stationary by entering sleep mode after inactivity. |

---

## Button

### Reading

```cpp
int readButton();
```

Returns the button state (pressed/released).

### Click Detection

```cpp
bool isPressed();          // True while button is held down (continuous)
bool isDoubleClicked();    // True once on second press of double-click
bool wasSingleClicked();   // True once after release + double-click window expires
bool isClickPending();     // True if waiting to confirm single vs double click
```

### Hold / Long-press Detection

```cpp
bool isHeld();             // True once when hold threshold reached (one-shot)
bool isLongPressed();      // True continuously while held past long-press threshold
bool wasHeld();            // True once on release if button was held
```

### Configuration

```cpp
void setDebounceTime(unsigned long ms);    // Default: 20ms
void setHoldTime(unsigned long ms);        // Default: 500ms (one-shot)
void setLongPressTime(unsigned long ms);   // Default: 1000ms (continuous)
void setDoubleClickTime(unsigned long ms); // Default: 350ms
```

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| `debounceTime` | `20` | `5`–`100` ms | Debounce window. Lower values respond faster but may register spurious presses. Below 10ms is rarely useful. |
| `holdTime` | `500` | `200`–`2000` ms | Time held before `isHeld()` triggers. Must be less than `longPressTime`. |
| `longPressTime` | `1000` | `500`–`5000` ms | Time held before `isLongPressed()` activates continuously. Must be greater than `holdTime`. |
| `doubleClickTime` | `350` | `100`–`1000` ms | Window to detect a second press. Lower values make double-clicks harder to register. |

---

## Switch

### Reading

```cpp
int readSwitch();
```

Returns the switch state.

### Status

```cpp
bool isSwitchedOn();  // True if switch is in the ON position
```

---

## Rotary Encoder

### Setup

```cpp
void setEncoderPins(uint8_t pinA, uint8_t pinB, uint8_t buttonPin = 0);
void setEncoderRange(int minVal, int maxVal);
void setEncoderPosition(int pos);
void setStepsPerDetent(int8_t steps);  // 4 (default), 2, or 1
void setEncoderAccel(float factor, unsigned long thresholdMs = 200);
```

| Parameter | Range | Description |
|-----------|-------|-------------|
| `pinA`, `pinB` | Valid GPIO pins | Encoder quadrature output pins |
| `buttonPin` | Valid GPIO pin, or `0` | Push button pin (`0` = no button) |
| `minVal`, `maxVal` | Any integer | Clamps encoder position to this range |
| `pos` | Within range | Initial position value |
| `steps` | `1`, `2`, or `4` | Edges per detent. Use `4` for standard encoders, `2` or `1` for finer resolution |

### Reading

```cpp
int readEncoder();      // Returns absolute position (also updates button state)
int readChanged();      // Returns position if changed, -1 if unchanged
int getEncoderPosition();  // Current position without polling hardware
```

### Push Button

When a button pin is provided to `setEncoderPins()`, all button gesture methods work automatically:

```cpp
bool isPressed();
bool wasSingleClicked();
bool isDoubleClicked();
bool isHeld();
bool isLongPressed();
bool wasHeld();
```

### Acceleration

When enabled, fast turning scales step size from 1 up to `factor`. Slow turning always advances by 1.

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| `factor` | `5.0` | `1.0`–`20.0` | Maximum multiplier at full speed. `1.0` disables acceleration. Values above 10 may feel uncontrollable. |
| `thresholdMs` | `200` | `20`–`500` ms | Intervals below this trigger acceleration. Lower values require faster turning to activate. |

---

## Touch (ESP32-S3 optimised)

Capacitive touch sensing with three layers of protection against capacitive coupling noise.

### Reading

```cpp
bool isTouched();        // True if pad is currently touched
bool wasRetriggered();   // Read-once: true if rapid lift-and-retouch detected
```

### Calibration

```cpp
void calibrateTouch(int readings = 50);  // Call at startup with pads untouched
void resetTouchBaseline();               // Reset baseline to 65535 (re-syncs on next read)
```

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| `readings` | `50` | `10`–`200` | Number of samples to average. Higher values produce a more stable baseline but take longer (~4ms per reading). `50` ≈ 200ms. |

### Configuration

```cpp
void setTouchThresholds(int16_t on, int16_t off);
void setTouchDebounceReads(uint8_t reads);
void setTouchMinHold(uint16_t ms);
void setRetriggerThreshold(int16_t threshold);
```

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| `on` | `22` | `10`–`50` | Delta above baseline to trigger touch. Lower values are more sensitive but may false-trigger from noise. |
| `off` | `16` | `5`–`40` | Delta above baseline to release touch. Must be less than `on`. Wider gap increases hysteresis and reduces oscillation. |
| `debounceReads` | `4` | `1`–`20` | Consecutive consistent reads required. At ~3ms per read, `4` reads = ~12ms. Higher values filter more noise but add latency. |
| `minHoldMs` | `30` | `10`–`100` ms | Minimum time before OFF allowed after touch-ON. Covers coupling transients (~10–20ms). Keep under 50ms for responsive play. |
| `retriggerThreshold` | `15` | `0`–`50` | Dip/rise sensitivity. `0` disables retrigger detection (recommended for multi-pad). Higher values require larger dip to trigger. |

### Protection Layers

1. **Baseline freeze** — Reference frozen while pad is touched, preventing coupling-induced dips from corrupting readings
2. **Minimum hold time** — Suppresses brief OFF transitions after touch-ON (settling time)
3. **Debounce** — Requires N consecutive consistent readings before state change

### Multi-Pad Best Practices

1. Calibrate at startup with pads untouched
2. Set debounce to 4 or higher
3. Disable retrigger with `setRetriggerThreshold(0)` — coupling creates false retriggers
4. Use default min hold (30ms) or increase if coupling is severe

---

## Multiplexed Button

For use with CD4051 multiplexers.

### Setup

```cpp
void setMuxControlPins(uint8_t pin1, uint8_t pin2, uint8_t pin3);
```

### Reading

```cpp
int readMuxButton();          // Read button state on current channel
void setMuxChannel(uint8_t chan);  // Select channel (0–7)
uint8_t getMuxChannel();      // Get current channel
uint8_t getMuxControlPin(int pinNumb);  // Get control pin state
```

| Parameter | Range | Description |
|-----------|-------|-------------|
| `chan` | `0`–`7` | CD4051 channel index (8 channels total) |

---

## Banks

Banks allow storing and recalling preset values per control.

### Setup

```cpp
void initBanks(int numBanks);           // Initialize N banks
void setBank(uint8_t bank);            // Switch to bank (0-indexed)
int getBank();                         // Get current bank index
```

| Parameter | Range | Description |
|-----------|-------|-------------|
| `numBanks` | `1`–`255` | Number of banks to initialize. Typical: `2`–`8`. |
| `bank` | `0` to `numBanks-1` | Bank index to switch to. |

### Value Access

```cpp
void setBankValue(int bank, int val);  // Set value for specific bank
int getBankValue(int bank);            // Get value for specific bank
void setCurrentBankValue(int val);     // Set value for current bank
```

| Parameter | Range | Description |
|-----------|-------|-------------|
| `bank` | `0` to `numBanks-1` | Bank index to access |
| `val` | `0`–`1023` | Value to store (typically potentiometer range) |

### Latching

When switching banks, pot values are "latched" (frozen) until the physical pot position crosses the stored value. This prevents sudden jumps.

```cpp
void setLatchEnabled(bool enabled);    // Enable/disable latching
bool isLatchEnabled();                 // Is latching enabled?
void releaseLatch();                   // Manually release latch
bool isLatched();                      // Is latch currently active?
```

---

## General Methods

### Unified Reading

```cpp
int read();         // Read any control type (dispatches to type-specific method)
int readChanged();  // Return -1 if unchanged, otherwise the new value
```

### Status

```cpp
int getValue();     // Get current value for current bank
```

### Pin and Type

```cpp
void setPin(uint8_t pin);
void setControl(uint8_t type);
```

