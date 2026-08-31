# MultiControl API Reference

MultiControl is a single-header Arduino library for reading potentiometers,
buttons, switches, rotary encoders, capacitive touch inputs, and multiplexed
buttons. It is designed primarily for ESP32 boards. Capacitive touch requires
an ESP32 with touch-capable GPIO pins.

Potentiometer smoothing is based on ResponsiveAnalogRead by Damien Clarke
(2016).

## Control types

| Type | Code | Notes |
|---|---:|---|
| Touch | `0` | ESP32 only |
| Potentiometer | `1` | Smoothed 12-bit ADC input scaled to `0`–`1022` |
| Button | `2` | Active-low input with internal pull-up |
| Switch | `3` | Active-low input with internal pull-up |
| Multiplexed button | `4` | Active-low button through a CD4051 |
| Rotary encoder | `5` | Quadrature encoder with optional push button |

The type codes are not exposed as public named constants.

## Construction and configuration

```cpp
MultiControl control;
control.setPin(pin);
control.setControl(type);

MultiControl control(pin, type);
```

The default constructor creates one value bank. The two-argument constructor
also configures the pin and type; potentiometers receive ESP32 11 dB ADC
attenuation.

```cpp
void setPin(uint8_t pin);
uint8_t getPin();
void setControl(uint8_t type);
uint8_t getControl();
```

`setControl()` configures buttons, switches, and multiplexed buttons as
`INPUT_PULLUP`. Touch and potentiometer pins use `INPUT`. Configure encoders
with `setEncoderPins()` rather than `setControl(5)`.

> The one-argument `MultiControl(pin)` overload exists in the current header,
> but does not complete normal control or bank initialization. Use the default
> constructor or `MultiControl(pin, type)`.

## Potentiometer

### Reading

```cpp
int readPot();
int readPotChanged();
```

`readPot()` takes four ADC samples, rejects a noisy sample group, applies
responsive smoothing, hysteresis and slew, then applies bank latching.

| Return value | Meaning |
|---:|---|
| `0`–`1022` | Valid reading |
| `-1` | Below a bank target and stationary |
| `-2` | Above a bank target and stationary |
| `-3` | Sample spread exceeded 50; input may be floating or noisy |
| `-4` | Below a bank target and moving |
| `-5` | Above a bank target and moving |

`readPotChanged()` returns a new non-negative value only when the smoothed
output changes. It passes through the negative values from `readPot()`.
Consequently, `-1` can mean either “unchanged” or “latched below target.” Use
`isLatched()` if that distinction matters.

### Configuration

```cpp
void setSnapMultiplier(float multiplier);
float getSnapMultiplier();

void setActivityThreshold(float threshold);
float getActivityThreshold();

void setPotHysteresis(int hysteresis);
int getPotHysteresis();

void setSleepEnable(bool enabled);
bool isSleepEnabled();
```

| Setting | Default | Implementation behavior |
|---|---:|---|
| Snap multiplier | `0.05` | Clamped to `0.0`–`1.0`; lower is smoother and slower |
| Activity threshold | `4.0` | Clamped to a minimum of `0.0`; higher values sleep more readily |
| Pot hysteresis | `3` | Clamped to a minimum of `1`; higher values suppress more jitter |
| Sleep mode | enabled | Reduces stationary-value movement |

The potentiometer output uses a nominal `0`–`1022` range. The upper ADC edge
is explicitly snapped to `1022` by the current implementation.

## Button

Buttons are active-low: connect the input between the configured GPIO and GND.
The internal pull-up keeps a released button high.

```cpp
int readButton();  // 0 = pressed, 1 = released
bool isPressed();  // polls normal and multiplexed buttons
```

Call `readButton()`, `isPressed()`, or `readChanged()` frequently so debouncing
and gesture timers continue to update. For an encoder button, `readEncoder()`
or `readChanged()` performs the polling.

### Click gestures

```cpp
bool isDoubleClicked();   // one-shot event on the second press
bool wasDoubleClicked();  // separate one-shot double-click flag
bool wasSingleClicked();  // one-shot after release and timeout
bool isClickPending();    // waiting for a possible second press
```

Both double-click accessors clear their respective flags when read.
`wasSingleClicked()` is delayed until the double-click window expires.

### Hold gestures

```cpp
bool isHeld();             // one-shot when the hold threshold is reached
bool isLongPressed();      // true continuously after the long-press threshold
bool wasHeld();            // release-state flag for a press that reached hold time
bool wasLongPressed();     // one-shot release-state flag
unsigned long getLastPressDuration();
```

`wasHeld()` remains true until the next press resets it. `wasLongPressed()`
clears its flag when read. `getLastPressDuration()` is updated on release.

### Hold-action tracking

```cpp
void notifyHoldAction();
bool isHeldAndActioned();
bool hadHoldAction();
```

Call `notifyHoldAction()` when another control performs an action while this
button is pressed. `isHeldAndActioned()` is true once the hold threshold has
also been reached. `hadHoldAction()` reports the captured state after release.

### Timing

```cpp
void setDebounceTime(unsigned long ms);
unsigned long getDebounceTime();

void setDoubleClickTime(unsigned long ms);
unsigned long getDoubleClickTime();

void setHoldTime(unsigned long ms);
unsigned long getHoldTime();

void setLongPressTime(unsigned long ms);
unsigned long getLongPressTime();
```

| Setting | Default |
|---|---:|
| Debounce | `20 ms` |
| Double-click window | `350 ms` |
| Hold threshold | `500 ms` |
| Long-press threshold | `1000 ms` |

These setters do not enforce ranges or relationships. In typical use, keep the
hold threshold below the long-press threshold.

`setButtonValue(bool value)` is also public, but it changes only the internal
pressed-state flag; it does not simulate all timing and gesture transitions.

## Switch

Switches use `INPUT_PULLUP` and return the raw active-low level:

```cpp
int readSwitch();     // 0 = connected to GND, 1 = open/high
bool isSwitchedOn();  // true when the stored raw level is 1
```

Despite its name, `isSwitchedOn()` currently treats a high input as on. Reverse
the result in application code if the grounded position should represent on.
Bank latching can also cause `readSwitch()` to return a negative latch code.

## Rotary encoder

### Setup

```cpp
void setEncoderPins(uint8_t pinA, uint8_t pinB, uint8_t buttonPin = 0);
void setEncoderRange(int minVal, int maxVal);  // default range: 0–100
void setEncoderPosition(int position);         // clamped to the range
int getEncoderPosition();

void setStepsPerDetent(int8_t steps);          // default: 4
void setEncoderAccel(float factor, unsigned long thresholdMs = 200);
void setEncoderToWrap(bool enabled);           // default: false
```

Encoder channels and the optional button use internal pull-ups. A `buttonPin`
of `0` means no push button.

`setStepsPerDetent()` does not validate its argument; use `1`, `2`, or `4` to
match the encoder hardware. Acceleration is disabled until
`setEncoderAccel()` is called with a factor greater than `1.0`. The factor is
clamped to a minimum of `1.0`; the threshold is not range-checked.

With wrapping disabled, the position is clamped at the range boundaries. With
wrapping enabled, stepping above the maximum returns to the minimum and vice
versa.

### Reading

```cpp
int readEncoder();  // absolute position; also polls the optional button
int readChanged();  // position on change, otherwise -1
```

Poll rapidly—normally every loop pass—to avoid missing quadrature transitions.
All button gesture methods are available when a button pin was supplied.

## Capacitive touch

Touch reading supports classic ESP32 and newer ESP32 variants such as ESP32-S3.
It returns `0` and reports no touch on unsupported platforms.

```cpp
int readTouch();   // touch strength, clamped to 0–1024
bool isTouched();  // calls readTouch() and returns the debounced state
```

Classic ESP32 touch values decrease when touched; ESP32-S3-style readings
increase. MultiControl normalizes both into a positive touch delta.

### Calibration and reset

```cpp
void calibrateTouch(int readings = 50);
void resetTouchBaseline();
```

Call `calibrateTouch()` during `setup()` while the pad is untouched. It waits
4 ms after each reading, so the default takes approximately 200 ms.
`resetTouchBaseline()` causes the next readings to establish a new baseline and
also resets touch debounce and retrigger state.

### Configuration

```cpp
void setTouchThresholds(int16_t on, int16_t off);
int16_t getTouchOnThreshold();
int16_t getTouchOffThreshold();

void setTouchDebounceReads(uint8_t reads);
uint8_t getTouchDebounceReads();

void setTouchMinHold(uint16_t ms);
uint16_t getTouchMinHold();

void setRetriggerThreshold(int16_t threshold);
int16_t getRetriggerThreshold();
void resetRetriggerState();
bool wasRetriggered();
```

| Setting | Default | Notes |
|---|---:|---|
| Touch-on threshold | `22` | Delta must be greater than this to engage |
| Touch-off threshold | `16` | Delta must fall below this to release |
| Consecutive debounce reads | `4` | Counts calls, not elapsed time |
| Minimum touch hold | `30 ms` | `0` disables this protection |
| Retrigger threshold | `15` | Values `<= 0` disable retrigger detection |

These setters do not enforce recommended ranges or require the on threshold to
exceed the off threshold. Poll timing determines the real debounce duration.

For multiple nearby pads, read every pad on each polling pass and call
`setRetriggerThreshold(0)` to avoid coupling-related false retriggers.
`wasRetriggered()` is a read-once event flag.

## Multiplexed buttons

The multiplexer implementation uses three select pins and is intended for an
8-channel CD4051. Configure the common input pin first, then the select pins:

```cpp
MultiControl button;
button.setPin(commonPin);
button.setMuxControlPins(select0, select1, select2);
button.setMuxChannel(channel);  // normally 0–7
```

```cpp
int readMuxButton();               // 0 = pressed, 1 = released
uint8_t getMuxChannel();
uint8_t getMuxControlPin(int index);  // select-pin number at index 0–2
```

`readMuxButton()` selects the channel, waits 10 microseconds for settling, and
then runs the same debounce and gesture state machine as a normal button.
`setMuxChannel()` does not clamp the channel, although a CD4051 has only
channels `0`–`7`. An invalid `getMuxControlPin()` index returns `255` because
the method's `uint8_t` return type converts its internal `-1` result.

## Banks and latching

Every normally constructed control starts with one dynamically allocated bank.
Banks store an integer value for each control.

```cpp
void initBanks(int numBanks);          // grow if needed, clear all allocated banks
void setBank(uint8_t bank);            // grow automatically if needed
int getBank();

void setCurrentBankValue(int value);
int getCurrentBankValue();
void setBankValue(int bank, int value); // grow automatically if needed
int getBankValue(int bank);             // 0 if bank is beyond current capacity
```

`initBanks()` resets every allocated bank to zero, including existing banks.
`setBankValue()` stores the supplied integer without clamping. Avoid negative
bank indexes. `setBank()` accepts an unsigned 8-bit index.

Changing banks activates latching by default. Potentiometer and switch reads
remain latched until the physical value crosses the stored bank value. This
prevents abrupt jumps when recalling presets.

```cpp
void setLatchEnabled(bool enabled);
bool isLatchEnabled();
void releaseLatch();
bool isLatched();
void setBankChanged(bool changed);
```

`releaseLatch()` immediately allows the physical value to update. A newly
constructed control begins with bank-change state set, so its first pot or
switch readings may report latch codes relative to the initial stored value of
zero.

## Unified value methods

```cpp
int read();         // dispatch according to the configured control type
int readChanged();  // change-filtered reading for most control types
int getValue();     // stored value in the current bank

void setValue(int value);
void setValue(int type, int value);
```

`setValue()` clamps values to `0`–`1024`. The two-argument form also changes
the configured control type. For buttons and multiplexed buttons it updates
the bank value but deliberately leaves the gesture state machine's pressed
flag unchanged.

`readChanged()` uses `-1` as its general no-change sentinel. Potentiometer and
bank-latched reads can also produce negative status codes, so callers that need
to distinguish those states should use the type-specific reader and
`isLatched()`.

For touch controls, the current `readChanged()` implementation compares touch
strength against a fixed zero-valued field rather than updating a previous
reading. It therefore reports every nonzero touch-strength sample, not only
changes. For touch on/off events, poll `isTouched()` and compare the returned
boolean with the state saved by the application.
