# 🛠️ Try It Yourself

> 📌 **TL;DR:** Install VS Code, Claude Code and PlatformIO, clone the repo, and run `pio test -e native`: the 11 decision-logic tests run **with no board attached**. Flashing needs a Heltec WiFi Kit V3 and a DHT22. Then try Spec Kit on one small feature of your own. Everything works the same on macOS and Windows.

## 1️⃣ Install the tools

**VS Code** from [code.visualstudio.com](https://code.visualstudio.com/download), or:

- macOS: `brew install --cask visual-studio-code`
- Windows: `winget install Microsoft.VisualStudioCode`

**Claude Code**, easiest from inside VS Code: open Extensions, search **Claude Code** (publisher: Anthropic), install, then sign in. Or install the CLI:

- macOS/Linux: `curl -fsSL https://claude.ai/install.sh | bash`
- Windows (PowerShell): `irm https://claude.ai/install.ps1 | iex`
- Verify: `claude --version`

**PlatformIO**: add the **PlatformIO IDE** VS Code extension. It bundles its own Python and PlatformIO Core.

```bash
code --install-extension anthropic.claude-code
code --install-extension platformio.platformio-ide
code --install-extension ms-vscode.cpptools
```

<details>
<summary>😩 "command not found: claude"</summary>

The native installer puts the binary in `~/.local/bin`, which is not always on your `PATH`. With zsh (the macOS default):

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

Using bash? Append to `~/.bashrc` instead. Then check with `claude --version`.

</details>

## 2️⃣ Clone and open

```bash
git clone https://github.com/ronyronen/speckit-claude-presentation.git
cd speckit-claude-presentation
code speckit-claude-presentation.code-workspace
```

Spec Kit is **already initialized** in this repo (`.specify/`, `.claude/skills/`, `.agents/skills/` are committed), so you do not need to install it just to explore.

## 🧰 PlatformIO in brief

> 🟢 **Level: beginner.** Read this once before step 3.

**PlatformIO** is the tool that turns our C++ code into firmware and puts it on the board. You never install a compiler or a library by hand. PlatformIO reads one file, `platformio.ini`, downloads exactly what that file asks for, builds the code and uploads it over USB. The `pio` commands in step 3 are PlatformIO.

Here is the default part of our `platformio.ini`, explained line by line:

```ini
[env:heltec_wifi_kit_32_V3_dht22]   ; a named "environment" = one way to build
platform  = espressif32             ; the chip family (ESP32)
board     = heltec_wifi_kit_32_V3   ; our exact board, so pins and memory are right
framework = arduino                 ; we write Arduino-style code (setup / loop)
monitor_speed = 115200              ; speed of the Serial messages to your laptop
lib_deps  =                         ; libraries PlatformIO downloads for us:
    adafruit/DHT sensor library     ;   reads the DHT22
    thingpulse/...SSD1306...        ;   draws on the OLED screen
```

**Three environments, one file**

| Environment | What it is for |
|---|---|
| `heltec_wifi_kit_32_V3_dht22` | ⭐ The default. Firmware for the board with the DHT22 |
| `heltec_wifi_kit_32_V3` | The same firmware for the BME280 sensor |
| `native` | Runs the unit tests **on your laptop**. No board needed |

> 💡 **Why `native` matters:** the decision logic (OK / WARNING / SENSOR ERROR) does not touch any hardware, so you can test it before you even own a board.

Full file: [firmware/platformio.ini](https://github.com/ronyronen/speckit-claude-presentation/blob/main/firmware/platformio.ini).

## 3️⃣ Test and build the firmware

```bash
cd firmware
pio test -e native        # decision logic, no board needed → 11 test cases: 11 succeeded
pio run                   # build the default DHT22 env, still no board needed
```

With a board connected (USB-C cable that carries data):

```bash
pio run -t upload                  # flash the DHT22 build (default)
pio device monitor -b 115200       # watch one Serial line per cycle
```

> 🔌 **Wiring:** DHT22 / AM2302 3-pin module (GND / VCC / DATA), DATA on `GPIO4`. The BME280 build is `pio run -e heltec_wifi_kit_32_V3`; note that the BME280 path is still pending physical re-verification.

The full hardware validation steps (triggering WARNING, unplugging the sensor, recovery) are in [quickstart.md](https://github.com/ronyronen/speckit-claude-presentation/blob/main/specs/001-heltec-monitor/quickstart.md).

<details>
<summary>🩺 Common problems</summary>

- **OLED stays blank:** `Vext` (GPIO36) was never pulled LOW before `display.init()`, or the code used the generic ESP32 pins (21/22) instead of `SDA=17, SCL=18, RST=21`.
- **Board not found / upload fails:** use a data-capable USB-C cable, and close any Serial monitor holding the port.
- **`pio test -e native` reports "symbol(s) not found":** `[env:native]` needs `test_build_src = yes`.
- **BME280 not detected:** try both `0x76` and `0x77`.

More in [docs/troubleshooting.md](https://github.com/ronyronen/speckit-claude-presentation/blob/main/docs/troubleshooting.md).

</details>

## 4️⃣ Replay the case study

Check out the tags one by one and read what changed. See [[Git Checkpoints]].

## 5️⃣ Run Spec Kit on your own idea

Install `uv`, then Spec Kit:

```bash
uv tool install specify-cli
specify init --here --integration claude     # inside your own project folder
```

Then, inside Claude Code, start with the house rules and your one-line idea:

```text
/speckit-constitution
/speckit-specify "<your idea>"
```

Continue with `/speckit-clarify`, `/speckit-plan`, `/speckit-tasks`, `/speckit-analyze` and `/speckit-implement`. Using Codex? Same steps with `$speckit-<command>`.

> 💡 **Tip:** commit at each stage, not just at the end, so you can `git checkout` any stage later.

<details>
<summary>🦸 Add Superpowers (optional)</summary>

Inside Claude Code:

```text
/plugin install superpowers@claude-plugins-official
```

Restart Claude Code so the plugin loads, then practise TDD with it: ask for a failing test first. See [[Superpowers]].

</details>

<details>
<summary>📚 Editor and agent guides in the repo</summary>

- [Setup reference](https://github.com/ronyronen/speckit-claude-presentation/blob/main/docs/setup.md)
- [VS Code](https://github.com/ronyronen/speckit-claude-presentation/blob/main/docs/vscode.md) · [JetBrains / CLion](https://github.com/ronyronen/speckit-claude-presentation/blob/main/docs/jetbrains.md)
- [Claude Code workflow](https://github.com/ronyronen/speckit-claude-presentation/blob/main/docs/claude-code.md) · [Codex workflow](https://github.com/ronyronen/speckit-claude-presentation/blob/main/docs/codex.md)

</details>

---

➡️ **Next:** [[FAQ and Resources]]
