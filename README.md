# 007

My BMW Z3 roadster, unlocked with a fingerprint and started with a fingerprint or Siri. A Seeed XIAO ESP32-S3 reads a fingerprint sensor, connects to Apple Home, and drives eight relays wired into the car's central locking, arming, brake and ignition.

![The roadster](007.png)

# What it does

**Fingerprint.** Each touch switches the car between locked and unlocked. What else happens depends on the print's ID on the sensor:

| Print ID | Light | If locked | If unlocked |
| --- | --- | --- | --- |
| 1–4 | blue | unlock, disarm, start the engine | lock, arm |
| 5–8 | green | unlock, disarm | lock, arm |
| any other | purple | unlock, stay armed | lock, arm |
| no match | flashing red | nothing | nothing |

The board remembers the lock state instead of reading it from the car. After power-up the first touch locks, and after using Siri the next touch unlocks.

**Siri and the Home app.** The car appears as a light named `007Led`. Switching it, on or off, does one of two things:

- **If armed:** disarm and start the engine.
- **If disarmed:** stop the engine and arm.

Siri never moves the door locks, and locking with a fingerprint does not stop the engine.

**Starting and stopping.** To start, the ignition relay closes twice for 0.5 s, then once more with the brake relay held. To stop, it closes once with the brake relay held.

# Circuit

The car locks or unlocks when 12 V reaches one of two signal wires behind the door panel: WS/SW (white/black) to lock, WS/GN (white/green) to unlock. The relays disconnect the door's own switch, put 12 V on one of the wires for 0.5 s, then reconnect the switch.

![Central locking circuit](circuits/circuit2.0.png)

| Pin | GPIO | Name in the code | Job |
| --- | --- | --- | --- |
| D0 | 1 | `rGnln` | sends the 12 V pulse to WS/GN |
| D1 | 2 | `rGn` | disconnects the door switch from WS/GN |
| D2 | 3 | `rSwln` | sends the 12 V pulse to WS/SW |
| D3 | 4 | `rSw` | disconnects the door switch from WS/SW |
| D4 | 5 | `rFPS` | chooses which wire gets the pulse |
| D5 | 6 | `rDisarm` | high is disarmed, low is armed |
| D6 | 43 | `Serial0` TX | to the fingerprint sensor's RX |
| D7 | 44 | `Serial0` RX | from the fingerprint sensor's TX |
| D8 | 7 | `rIgnition` | ignition |
| D9 | 8 | `siri` | follows the switch in the Home app |
| D10 | 9 | `rBrake` | brake |

# Hardware

- Seeed XIAO ESP32-S3
- Fingerprint sensor with a serial connection and a colour light
- 8-relay module
- 12 V to 5 V converter

![The relay board and its cables](circuits/hardware2.0.png)

# Build and upload

The code is a [PlatformIO](https://platformio.org) project: [src/main.cpp](src/main.cpp) is the program and [platformio.ini](platformio.ini) sets the board and library versions. Open the folder in VS Code and click Upload, or run:

```bash
pio run -t upload
```

# First setup

1. Store the fingerprints on the sensor with the `enroll` example from the Adafruit Fingerprint library, with `mySerial` set to `Serial0`. The ID you give each print sets its access in the table above.
2. Upload the program and open the serial monitor:

   ```bash
   pio device monitor
   ```

3. Type `W` to set the Wi-Fi network, `S` followed by eight digits to set your own pairing code, and `O` to set your own password for wireless updates.
4. In the Home app, add the accessory named `007 Bridge`.

If the board can't find the sensor at power-up, the program stops there and Siri won't work either.

# Other files

- [fps.ino](fps.ino): an Arduino IDE version without the Home app switch, with the `rBrake` and `siri` pins swapped.
- [circuits](circuits): earlier drawings and photos, and the Z3 wiring diagrams.
- [007.key](007.key): the Keynote slides.

Build guide: [Smart Retro Vehicle on Instructables](https://www.instructables.com/Accessing-My-Z3-Roadster-With-Fingerprint-Siri/). Licence: [MIT](LICENSE).
