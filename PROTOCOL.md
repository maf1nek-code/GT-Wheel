# GT Wheel serial protocol

This is the contract between the wheel firmware (`esp32/gt_wheel/gt_wheel.ino`) and the program on
the computer ([SimDeck](https://github.com/maf1nek-code/SimDeck)). A firmware release and a SimDeck
release must keep understanding each other, so a change here follows the rules at the end.

Described as of firmware **1.1**.

## Connection

- USB serial port (the CP210x or CH340 chip on the ESP32 DevKit), **115200 baud**, 8 data bits, no
  parity, 1 stop bit.
- Plain ASCII text, one message per line. The firmware ends its lines with `\r\n`; it accepts lines
  ending with `\n` or `\r`.
- Commands are not case-sensitive: the firmware turns every incoming line to upper case before
  reading it.
- An incoming line may be at most 375 characters long (`LEDS ` plus 60 LEDs × 6 characters fits).
  A longer line is dropped as a whole.
- An unknown command is ignored without an answer.

## From the wheel

| Line | When | Meaning |
|---|---|---|
| `HELLO KIEROWNICA_GT <version> <buttons>[ LED <max_leds>]` | once at start-up, if the port is open within 1.5 s | the same fields as `PONG` |
| `PONG KIEROWNICA_GT <version> <buttons>[ LED <max_leds>]` | answer to `PING` | identifies the wheel |
| `STATE <bits>` | every 1 s, and as the answer to `STATE?` | one character per button, button 1 first: `1` pressed, `0` released |
| `BTN <nr> ON <pin>` / `BTN <nr> OFF <pin>` | a button changed (after a 15 ms debounce) | `<nr>` from 1, `<pin>` e.g. `GPIO18` |
| `INFO KIEROWNICA_GT <version> <buttons>[ LED <max_leds>]` | first line of the answer to `INFO` | the same fields as `PONG` |
| `INFO BTN <nr> PIN <pin> ON` / `… OFF` | one line per button after it | the pin of every button and its state |

Example of the identification: `PONG KIEROWNICA_GT 1.1 12 LED 60`

- `KIEROWNICA_GT` is the wheel's fixed identifier (Polish for "GT wheel"; kept from the first
  version). The program recognises the wheel only by `PONG KIEROWNICA_GT` or `HELLO KIEROWNICA_GT`
  at the start of the line.
- `<version>` is `FW_VERSION` from the firmware, `major.minor`, e.g. `1.1`.
- `<buttons>` is the number of buttons, 12 on this wheel.
- `LED <max_leds>` is present only when the firmware was built with LED strip support
  (`LED_ENABLED 1`); it gives the longest strip the firmware drives (60).

The `STATE` line every second doubles as a heartbeat: the program treats 5 s without any line from
the wheel as a lost connection and releases all buttons.

## From the computer

| Line | Answer | Meaning |
|---|---|---|
| `PING` | `PONG …` | are you the wheel? |
| `STATE?` | `STATE …` | the state of all buttons now |
| `INFO` | `INFO …` lines | the button and pin list |
| `LEDS <hex>` | none | the LED strip colours |
| `LEDS` | none | the strip off |

`LEDS <hex>`:

- `<hex>` is 6 hexadecimal characters per LED, `RRGGBB`, the first LED first. The computer applies
  the brightness before sending; the firmware shows the values as they are.
- LEDs after the last one sent are switched off. More than 60 LEDs: the rest is ignored.
- A frame with a character that is not hexadecimal is ignored as a whole and the strip keeps the
  previous frame.
- If no `LEDS` line arrives for 3 s, the firmware switches the strip off (the program closed, the
  cable was pulled).

## Finding the wheel

The program does not open every serial port: it sends `PING` only to ports whose USB vendor ID is
one of the USB chips used on ESP32 boards (Silicon Labs CP210x, WCH CH340/CH9102, FTDI, and the
native USB of Espressif and Arduino boards), because opening a stranger's port can reset that device. It waits for a line starting with
`PONG KIEROWNICA_GT` (or `HELLO KIEROWNICA_GT`, sent when the board has just reset).

## Firmware releases

The GitHub Actions workflow (`.github/workflows/firmware.yml`) builds the firmware and, on the main
branch, publishes a release:

- tag `fw-<version>`, `<version>` = `FW_VERSION` from `gt_wheel.ino`;
- one file `gt_wheel-<version>-merged.bin`: bootloader, partition table and program in one image,
  flashed at address `0x0`.

SimDeck looks for the newest `fw-*` release that has a file ending in `-merged.bin`, compares its
version with the one from `PONG` and offers the update. Releases and tags with other names are
ignored by it.

## Changing the protocol

- Do not change `PONG KIEROWNICA_GT` or the order of the fields after it. New fields go at the end
  of the line.
- A new command must be safe to ignore: an older firmware ignores commands it does not know, so the
  program must work (perhaps without the new feature) when there is no answer.
- A new line from the wheel must start with a new first word: the program ignores lines it does
  not know.
- Every change of the firmware bumps `FW_VERSION`, and the change is described here with the
  version that introduced it.
