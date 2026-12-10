# PS2KeyAdvanced (patched copy for NanoEls H5)

Copy of PS2KeyAdvanced 1.0.9 by Paul Carpenter (LGPL 2.1, see LICENSE),
bundled with the sketch so the patch below applies without changing the
globally installed library.

## Change

`PS2KeyAdvanced.cpp`: the automatic `set_lock()` call made when Caps Lock,
Num Lock or Scroll Lock is pressed is disabled.

Sending the LED command is a multi-byte exchange. After the keyboard ACKs the
first byte, the library sends the next byte from inside the PS/2 clock ISR
(`ps2interrupt` -> `send_next` -> `send_now`), which calls
`detachInterrupt()` / `attachInterrupt()` and busy-waits ~70 us from interrupt
context. On ESP32-S3 (arduino-esp32 3.x) this can hang the controller, so
pressing Caps Lock froze H5 until a hard reset.

Side effect: the keyboard's lock LEDs no longer change. Lock state is still
tracked internally and reported by `getLock()`.
