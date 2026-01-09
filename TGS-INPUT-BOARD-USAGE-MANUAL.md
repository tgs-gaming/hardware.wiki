# TGS Input Board - Usage Manual

Firmware name: tgs input board  
Firmware version: json-1.0  
Config version: v8  
Inputs supported: 23 (up to 32 supported by firmware)

---

## 1. Overview

The TGS Input Board is a USB-connected input controller designed to read multiple digital inputs (buttons, switches, sensors) and report their state to a host computer.

Each input can:
- Emit JSON events over Serial
- Optionally act as a USB Keyboard key (press/release)

Configuration is persistent and stored in the board internal filesystem.

---

## 2. Electrical Characteristics

### 2.1 Input Mode

- All inputs use INPUT_PULLUP
- Default idle state: HIGH
- Active state: LOW

### 2.2 Wiring

Typical button wiring:

- One terminal connected to the input pin
- Other terminal connected to GND

Electrical state mapping:

| Electrical level | Reported state |
|------------------|---------------|
| HIGH             | open          |
| LOW              | closed        |

IMPORTANT:  
The invert option affects keyboard logic only.  
It does NOT affect the reported open/closed state.

---

## 3. USB and Serial Interface

- USB interfaces:
  - CDC Serial
  - Optional HID Keyboard
- Default baud rate: 9600
- Line-based JSON protocol terminated by newline

---

## 4. Supported Commands

All commands are JSON objects sent over Serial.

### 4.1 board

```json
{"cmd":"board"}
```

### 4.2 version

```json
{"cmd":"version"}
```

### 4.3 configs

```json
{"cmd":"configs"}
```

Returned data includes:
- Baud rate
- Keyboard enabled flag
- Event subscription state
- List of configured inputs

---

### 4.4 subscribe

```json
{"cmd":"subscribe","enabled":true}
```

---

### 4.5 keyboard

```json
{"cmd":"keyboard","enabled":true}
```

---

### 4.6 serial

```json
{"cmd":"serial","baud":115200}
```

The board restarts Serial immediately after this command.

---

### 4.7 add

```json
{
  "cmd": "add",
  "pin": 12,
  "mode": "tap",
  "invert": false,
  "key": "1",
  "debounce": 8,
  "tap": 40
}
```

Parameters:

| Field     | Description |
|----------|-------------|
| pin      | GPIO number (0 to 29) |
| mode     | tap or hold |
| invert   | Inverts keyboard logic |
| key      | Keyboard key or character |
| debounce | Debounce time in ms |
| tap      | Tap duration in ms (tap mode only) |

---

## 5. Input Modes

### 5.1 Tap Mode

- Key is pressed
- Held for the configured tap duration
- Automatically released

### 5.2 Hold Mode

- Key is pressed while input is active
- Released when input becomes inactive

---

## 6. Keyboard Key Mapping

### 6.1 Single Characters

```
a b 1 9 + -
```

### 6.2 Special Keys

```
enter
tab
esc
space
backspace
del
up
down
left
right
f1 to f12
```

Key names are case-insensitive.

---

## 7. Event Format

When event subscription is enabled, the board emits asynchronous JSON messages.

```json
{"event":true,"pin":12,"state":"closed"}
```

```json
{"event":true,"pin":12,"state":"open"}
```

State meanings:
- closed: pin electrically LOW
- open: pin electrically HIGH

---

## 8. Typical Setup Procedure

1. Connect the board via USB
2. Open a Serial terminal at 9600 baud
3. Identify the board

```json
{"cmd":"board"}
```

4. Enable event reporting

```json
{"cmd":"subscribe","enabled":true}
```

5. Configure all 23 input pins using the add command
6. Enable keyboard output if required

```json
{"cmd":"keyboard","enabled":true}
```

7. Verify configuration

```json
{"cmd":"configs"}
```

---

## 9. Troubleshooting

No events received:
- Check the baud rate
- Ensure subscribe is enabled

Button state appears inverted:
- Verify wiring (INPUT_PULLUP expects GND when pressed)
- Use invert only for keyboard logic

Double triggers or noise:
- Increase debounce time

Keyboard output not working:
- Ensure keyboard mode is enabled
- Verify the key name is valid

---

## 10. Notes

- Firmware supports up to 32 inputs
- Hardware exposes 23 inputs
- Configuration file path: /cfg_v8.txt
- All settings persist across reboots

---

End of document
