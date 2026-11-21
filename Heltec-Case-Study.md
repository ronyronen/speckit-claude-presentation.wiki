# 🌡️ Heltec Case Study

> 📌 **TL;DR:** A real temperature monitor on a **Heltec WiFi Kit V3** (ESP32-S3), built with the full Spec Kit workflow from a one-line vague prompt. It warns above **27 °C**, clears only below **25 °C** (hysteresis), and shows **SENSOR ERROR** after 3 failed reads in a row. The decision logic has **11/11 native unit tests** passing, and the **DHT22 path is verified on the physical board**.

| OK state | WARNING state |
|---|---|
| ![OLED showing OK and 24.0C, DHT22 wired to GPIO4](images/hardware-dht22-ok.jpg) | ![OLED showing WARNING and 26.6C](images/hardware-dht22-warning.jpg) |

## 🧩 Meet the hardware

> 🟢 **Level: beginner.** No electronics background needed.

**The board.** The Heltec WiFi Kit V3 is a small **microcontroller** board. A microcontroller is a whole tiny computer on one chip: processor, memory and pins to talk to the outside world. It runs one program, over and over, from the moment it gets power. (A *microprocessor*, like the one in your laptop, is only the brain. It needs a whole computer built around it.) The chip on this board is an **ESP32-S3** with 8 MB of storage, running at 240 MHz. The board also has a USB-C port, for power and for uploading code, and a small 0.96" **OLED** screen. Wi-Fi is built in, but this project does not use it.

**The sensor.** We use a **DHT22** (also sold as **AM2302**). It is a small module with three pins: power (VCC), ground (GND) and DATA. It measures temperature and sends the value to the board over that single DATA wire. It is slow on purpose: it can only be read about once every 2 seconds, which is why the spec reads it every 2 seconds. The firmware also supports a **BME280**, which shares the screen's I2C wires. That build compiles, but it has not been re-tested on the board yet.

<details>
<summary>📖 Five words you will meet</summary>

- **GPIO**: a numbered pin the program can switch on and off or read from.
- **I2C**: a two-wire "bus" that lets several parts (screen, sensor) share the same wires.
- **OLED**: the small screen. Each pixel lights itself, so there is no backlight.
- **Firmware**: the program that lives on the board.
- **Flashing**: copying the firmware onto the board over USB.

</details>

| What | Connected to |
|---|---|
| DHT22 DATA | `GPIO4` |
| OLED screen (I2C) | `SDA = GPIO17`, `SCL = GPIO18`, `RST = GPIO21` |
| Power for the screen and sensor | `Vext = GPIO36` (switched on by setting it LOW) |

> ⚠️ **Heads-up:** most ESP32 tutorials use pins 21/22 for I2C. On this board the screen is on **17/18**. Use the wrong pins and the screen stays blank.

New to the build tools? See [PlatformIO in brief](Try-It-Yourself#-platformio-in-brief).

## 🔍 Look closely at the WARNING photo

It shows **26.6 °C and still says WARNING**. That is not a bug, it is the spec. The reading went above 27, the warning switched on, and it stays on until the temperature drops below 25. That is the hysteresis band, visible on real hardware. The warm-up came from a hand around the sensor.

## ✅ Hardware status

| Path | Status |
|---|---|
| **DHT22 / AM2302** (default build) | ✅ Verified on the physical board (checkpoint `09-hardware-verified`) |
| **BME280** | ⏳ Builds cleanly; physical re-verification still pending |

Verified on the DHT22: temperature and state on the OLED, the 27.0 °C / 25.0 °C hysteresis band, and sensor disconnect/reconnect recovery, per `quickstart.md` steps 3 to 5.

## 🤔 Implicit vs explicit

| The vague prompt guessed | The spec decided |
|---|---|
| Sensor: DHT22, guessed | Chosen deliberately, both sensors supported at build time |
| Sampling: 1 second, arbitrary | Every 2 seconds (DHT22 needs ~2 s between reads) |
| "Too high": hardcoded `30` | WARNING strictly above 27.0 °C (FR-003) |
| Clears as soon as it dips below | Clears only strictly below 25.0 °C (FR-004) |
| Shows "Sensor error", no debounce | 3 consecutive failures, last reading kept and marked stale |
| Logic inline in `loop()`, untestable | Hardware-independent `monitor_logic`, unit tested |

Compare [examples/prompt-only](https://github.com/ronyronen/speckit-claude-presentation/tree/main/examples/prompt-only) with the [firmware](https://github.com/ronyronen/speckit-claude-presentation/tree/main/firmware). The fair reading is **implicit assumption vs explicit decision**, not "wrong vs right": both use the same verified Heltec pins.

## 🎯 Hysteresis: decided, not guessed

Writing the code for a warning is trivial; deciding it is the hard part. With one threshold, a reading hovering at the limit would flip the warning every cycle. Like a thermostat, you need one number to switch on and a lower one to switch off.

Clarify then asked what happens at exactly the threshold. Answer: **strictly**. Exactly 27.0 does not trigger; exactly 25.0 does not clear.

![Hysteresis: why one threshold is not enough](images/diagram-hysteresis-en.svg)

*This diagram shows the original 30 °C / 28 °C band. During hardware bring-up the band was lowered to 27 / 25 so a cupped hand can trigger it, and that change was recorded as a new clarification, not a quiet code edit.*

## 🕵️ What `/speckit-analyze` caught

Clarify had decided that 3 failed reads in a row are needed before SENSOR_ERROR (FR-005). But an older success criterion, SC-004, still promised the error would be visible "within one sampling interval". Two sentences, one file, two different devices. Analyze flagged it as **HIGH** (finding I1), and SC-004 was fixed to "within 3 sampling intervals" before any code was written.

![How /speckit-analyze caught the SC-004/FR-005 contradiction](images/diagram-analyze-catch-en.svg)

It also flagged two MEDIUM gaps: the "never crash" rule had no automated test, and the hardware-free rule was not checked automatically. Tasks were added for both. Full record: [analysis-report.md](https://github.com/ronyronen/speckit-claude-presentation/blob/main/specs/001-heltec-monitor/analysis-report.md).

<details>
<summary>🏗️ Architecture: logic apart from hardware</summary>

![Heltec monitor architecture](images/diagram-architecture-en.svg)

*Drawn with the BME280; the DHT22 adapter implements the same `SensorAdapter` interface, and `main.cpp` is identical for both.*

`monitor_logic` is a pure state machine (OK / WARNING / SENSOR_ERROR) with no hardware includes (constitution Principle I). The sensor, OLED and Serial are thin adapters around it. That is what lets the 11 tests run on a laptop with `pio test -e native`.

</details>

<details>
<summary>🔌 Verified hardware facts</summary>

| Fact | Value |
|---|---|
| MCU | ESP32-S3FN8, 8 MB flash, USB-C |
| OLED | 0.96" 128×64 SSD1306, I2C `0x3C` |
| OLED pins | `SDA=17`, `SCL=18`, `RST=21` (**not** the generic ESP32 21/22) |
| Power rail | `Vext=GPIO36`, active LOW, gates OLED and sensor |
| DHT22 | DATA on `GPIO4`, env `heltec_wifi_kit_32_V3_dht22` (default) |
| BME280 | I2C `0x76` (fallback `0x77`), env `heltec_wifi_kit_32_V3` |

The board has **no onboard temperature sensor**, the first thing the vague prompt left open.

</details>

<details>
<summary>📟 Serial output format</summary>

One line per cycle: `<millis>,<state>,<temperature_or_dash>`, for example `2000,OK,26.4`. In SENSOR_ERROR the last valid reading is still printed, so Serial never goes silent. See the [contract](https://github.com/ronyronen/speckit-claude-presentation/blob/main/specs/001-heltec-monitor/contracts/serial-diagnostic-line.md).

</details>

📂 All artifacts: [specs/001-heltec-monitor](https://github.com/ronyronen/speckit-claude-presentation/tree/main/specs/001-heltec-monitor) · [constitution](https://github.com/ronyronen/speckit-claude-presentation/blob/main/.specify/memory/constitution.md) · [firmware/README.md](https://github.com/ronyronen/speckit-claude-presentation/blob/main/firmware/README.md)

---

➡️ **Next:** [[Git Checkpoints]]
