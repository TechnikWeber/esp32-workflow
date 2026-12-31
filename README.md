# ESP32 workflow: ESP-IDF, CMake and VS Code

<p>
  <img alt="Platforms" src="https://img.shields.io/badge/platforms-Linux%20%7C%20Windows-blue">
  <img alt="Framework" src="https://img.shields.io/badge/framework-ESP--IDF-informational">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-green"></a>
  <a href="https://discord.gg/M7bQbTjmQw"><img alt="Join TechnikWeber on Discord" src="https://img.shields.io/badge/Discord-TechnikWeber-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

How to set up, build, flash, debug and version an ESP32 project from scratch — in a
style aimed at reproducible firmware that is fit for production. Written so you can
work through it without prior knowledge, and covering all common chip families
(ESP32, ESP32-S2/S3, ESP32-C3/C6).

The principle in one sentence: **ESP-IDF is framework AND build system; `idf.py` is
the one tool for building, flashing, configuring and monitoring; VS Code is the
workbench; Git/GitHub are the memory.**

Where the steps differ, this guide shows **Linux** (Fedora and Debian/Ubuntu) and
**Windows** side by side. All `idf.py`, `git` and `gh` commands are typed the same way in a Linux terminal
and in PowerShell. Serial ports are written as `<PORT>`: on Linux e.g. `/dev/ttyACM0`
or `/dev/ttyUSB0`, on Windows e.g. `COM5` (section 1.3).

---

## Contents

- [Glossary: our tools and why](#glossary-our-tools-and-why)
- [VS Code in brief: layout and shortcuts](#vs-code-in-brief-layout-and-shortcuts)
  - [Output, Debug Console, Terminal — who shows what?](#output-debug-console-terminal--who-shows-what)
- [Part 1: Set up the computer (once per machine)](#part-1-set-up-the-computer-once-per-machine)
  - [1.1 Install ESP-IDF](#11-install-esp-idf)
  - [1.2 Activate the environment — the biggest difference from other toolchains](#12-activate-the-environment--the-biggest-difference-from-other-toolchains)
  - [1.3 Access to the serial port](#13-access-to-the-serial-port)
  - [1.4 VS Code and extensions](#14-vs-code-and-extensions)
  - [1.5 Connect Git and GitHub once](#15-connect-git-and-github-once)
- [Part 2: Create a new project (per project)](#part-2-create-a-new-project-per-project)
  - [2.1 Create the project and set the target chip](#21-create-the-project-and-set-the-target-chip)
  - [2.2 First build, flash and monitor](#22-first-build-flash-and-monitor)
  - [2.3 Configure: menuconfig and sdkconfig.defaults](#23-configure-menuconfig-and-sdkconfigdefaults)
  - [2.4 Set up Debug and Release profiles](#24-set-up-debug-and-release-profiles)
  - [2.5 Output files: .bin, merged image and .dfu](#25-output-files-bin-merged-image-and-dfu)
  - [2.6 Project hygiene (our standard)](#26-project-hygiene-our-standard)
  - [2.7 Git and GitHub — what we do and why](#27-git-and-github--what-we-do-and-why)
- [Part 3: The daily work cycle](#part-3-the-daily-work-cycle)
- [Side note: the chip families compared](#side-note-the-chip-families-compared)
- [Side note: debugging — monitor, crash analysis, JTAG](#side-note-debugging--monitor-crash-analysis-jtag)
- [Side note: adding components and libraries](#side-note-adding-components-and-libraries)
- [Side note: project structure — components instead of everything in main.c](#side-note-project-structure--components-instead-of-everything-in-mainc)
- [Side note: OTA — firmware updates in the field over Wi-Fi](#side-note-ota--firmware-updates-in-the-field-over-wi-fi)
- [Part 4: Checklist for every new project](#part-4-checklist-for-every-new-project)
- [Part 5: Troubleshooting — typical errors and how to fix them](#part-5-troubleshooting--typical-errors-and-how-to-fix-them)

---

## Glossary: our tools and why

| Tool | What it is | Why we use it |
|---|---|---|
| **ESP-IDF** | Espressif's official development framework: drivers, network stack, FreeRTOS, build system and configuration in one | Official and free; released in versions that can be pinned → reproducible builds. Terminal-first, fits CMake, Git and VS Code. |
| **idf.py** | ESP-IDF's command-line tool | One tool for everything: configure, build, flash, monitor, debug — with identical commands on every operating system. |
| **CMake + Ninja** | The build system under the hood (ships with ESP-IDF) | The build lives in versioned text files instead of IDE settings → the same result on every machine. |
| **xtensa-esp-elf-gcc / riscv32-esp-elf-gcc** | The compilers for Xtensa and RISC-V ESP32s | GCC, free; the installation automatically fetches exactly the version that belongs to the chosen ESP-IDF version. |
| **menuconfig / sdkconfig** | Configuration UI and the configuration file it produces | Software configuration (logging, Wi-Fi, partitions, optimisation) — reproducible via the versioned `sdkconfig.defaults`. |
| **FreeRTOS** | Built firmly into ESP-IDF and always running | No extra step and no decision: `app_main()` already is a task. |
| **esptool / esp-idf-monitor** | Flash tool and serial monitor | Flash over USB without extra hardware; the monitor automatically turns crash backtraces into file names and line numbers. |
| **OpenOCD + GDB** | JTAG debugging (breakpoints, single-stepping) | On ESP32-S3/C3/C6 without extra hardware, over the same USB cable. |
| **VS Code + ESP-IDF extension** | Editor and user interface | Free, cross-platform, the same environment for everyone in the team. |
| **Git** | Version control: records every change locally | Every state can be restored, every change can be traced. |
| **GitHub** | Online home for Git projects | Backup, team exchange, the central "truth" — what is not on GitHub does not officially exist. |

Two things ESP-IDF does differently from classic microcontroller environments, worth
knowing early:

1. **There is no graphical pin planner.** Signals are assigned to pins in code (the
   ESP32 has a flexible GPIO matrix; almost any function can go to almost any pin).
   `menuconfig` configures software settings, not pins.
2. **The environment is activated per terminal**, it is not permanently on the system
   PATH (see section 1.2). This is by far the most common stumbling block for
   beginners.

---

## VS Code in brief: layout and shortcuts

For anyone new to VS Code, four areas are enough to find your way: the **side bar** on
the left (icons for files, search, Git, debug, extensions), the **editor** in the
middle, the **panel** at the bottom (terminal, output, problems) and the **status bar**
at the very bottom (the ESP-IDF extension shows target chip, port and its buttons
there). The single most important tool is the **Command Palette**: Ctrl+Shift+P opens a
search field from which EVERY command can be reached — whenever this guide says
"ESP-IDF: ..." or "Developer: Reload Window", that is what is meant: open the palette,
type the command, press Enter.

| Shortcut | Effect |
|---|---|
| **Ctrl+Shift+P** | Command Palette — the master key to everything |
| Ctrl+P | Quickly open a file in the project (type its name) |
| Ctrl+S | Save (before every build! unsaved = old state) |
| Ctrl+Shift+E | Side bar: file explorer |
| Ctrl+Shift+F | Side bar: search the whole project |
| Ctrl+Shift+G | Side bar: source control (Git changes) |
| Ctrl+Shift+X | Side bar: extensions |
| **Ctrl+Shift+D** | Side bar: Run & Debug (dropdown + F5) |
| Ctrl+\` (Ctrl+Ö on a German keyboard) | Panel: integrated terminal on/off |
| Ctrl+Shift+U | Panel: Output (messages of the extensions) |
| Ctrl+, | Settings |
| **F5** | Debug: starts the configuration selected in the dropdown |
| F10 / F11 | In the debugger: step over / step into |
| Shift+F5 | End the debug session |

Unlike some other toolchains, our ESP-IDF workflow has **no dedicated build key**: you
build with `idf.py build` in the terminal or with the ESP-IDF extension's buttons in the
status bar (or the tasks from section 2.6, Ctrl+Shift+B). F5 is only for JTAG debugging.

### Output, Debug Console, Terminal — who shows what?

The panel at the bottom has three tabs that beginners constantly confuse, because all
three "show text". The distinction is easy once you ask: WHO is talking here?

- **Output (Ctrl+Shift+U)** — the **extensions** talk here. Read only, nothing to type;
  the dropdown at the top right selects the channel. *Example:* the ESP-IDF extension
  reports there which port and which target it uses.
- **Debug Console** — the **debugger** talks here during an F5 session, and you can talk
  back to it. *Example:* at a breakpoint, type a variable's name and press Enter — the
  console shows its current value.
- **Terminal (Ctrl+\`)** — a **real shell** in the project folder. Here you type commands
  yourself: `idf.py build`, `git status`. Important: the ESP-IDF environment must be
  activated in this terminal (section 1.2). The serial monitor (`idf.py monitor`) runs
  here too — in everyday ESP32 work it is the most used diagnostic tool of all.

Memory aid: **Output = log of the tools, Debug Console = dialogue with the debugger,
Terminal = dialogue with the system (and with the board).**

---

## Part 1: Set up the computer (once per machine)

### 1.1 Install ESP-IDF

**Linux** — two official ways; they differ in how visible the version
management is.

*Way 1: ESP-IDF Installation Manager (EIM) — the convenient way.* Espressif provides
its own package repositories.

Fedora (and other RPM distributions):

```bash
sudo rpm --import https://dl.espressif.com/dl/eim/eim.asc
sudo curl -fsSL https://dl.espressif.com/dl/eim/rpm/eim.repo -o /etc/yum.repos.d/espressif-eim.repo
sudo dnf install eim          # graphical (also contains the command line)
```

Debian, Ubuntu, Linux Mint:

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://dl.espressif.com/dl/eim/eim.gpg -o /etc/apt/keyrings/eim.gpg
sudo chmod 0644 /etc/apt/keyrings/eim.gpg
sudo curl -fsSL https://dl.espressif.com/dl/eim/eim.sources -o /etc/apt/sources.list.d/espressif.sources
sudo apt update
sudo apt install eim          # graphical; eim-cli = command line only
```

Then start `eim` and run the installation (Easy Installation = current stable version,
Custom Installation = choose version and path yourself). The manager checks the
prerequisites, downloads ESP-IDF and all compilers, and can later manage several
versions side by side.

*Way 2: clone by hand — the transparent way.* You see exactly which version is where;
this matches the principle of a "fixed, versioned installation":

```bash
# Fedora:
sudo dnf install git wget flex bison gperf python3 python3-pip \
     python3-virtualenv cmake ninja-build ccache dfu-util libusb1
# Debian/Ubuntu:
sudo apt install git wget flex bison gperf python3 python3-pip python3-venv \
     cmake ninja-build ccache libffi-dev libssl-dev dfu-util libusb-1.0-0

mkdir -p ~/esp && cd ~/esp
git clone -b v6.0.2 --recursive https://github.com/espressif/esp-idf.git esp-idf-v6.0.2
cd esp-idf-v6.0.2
./install.sh esp32,esp32s3,esp32c3,esp32c6      # only the targets you need
```

`install.sh` downloads the matching compilers to `~/.espressif` — exactly the versions
that belong to this ESP-IDF version. Pinning the ESP-IDF version therefore pins the
complete toolchain automatically.

**Windows** — Espressif provides an installer that brings everything needed: ESP-IDF
itself, the compilers for all chip families, Python, Git and the USB drivers. The
Espressif download page has two variants:

- **Offline installer (recommended):** contains everything, needs no network during
  installation — and so reproducibly delivers exactly the versions in the package.
- **Online installer:** small, downloads everything, lets you choose any ESP-IDF version.

While clicking through:

- **ESP-IDF version:** the current stable one.
- **Target directory:** keep the default `C:\Espressif`. Important: **the path must not
  contain spaces or umlauts** — on Windows this is the most common cause of mysterious
  build errors. So do NOT install under "Documents" or similar.
- **Drivers:** install the offered USB drivers (Silicon Labs CP210x, FTDI, WCH CH340).
- **VS Code integration:** you may take it, but we set VS Code up ourselves in step 1.4.

The **ESP-IDF Installation Manager (EIM)** also exists for Windows as a graphical tool
that manages several versions side by side — functionally equivalent, a matter of taste.

**On both systems:** the version number in the examples (v6.0.2) is the state of this
guide — which version is currently stable and how long it is supported is on the ESP-IDF
releases page. What matters is: **one deliberately chosen version, written in the README
of every project.** Several versions may be installed side by side (on Windows under
`C:\Espressif\frameworks\`).

### 1.2 Activate the environment — the biggest difference from other toolchains

ESP-IDF is **not permanently on the PATH**. Every terminal in which `idf.py` is to be
used has to activate the environment first.

**Linux:**

```bash
. ~/esp/esp-idf-v6.0.2/export.sh
```

The leading dot is intentional (the script must run IN the current shell, not in a
sub-shell). Since that gets tedious quickly, set up a shortcut:

```bash
echo "alias get_idf='. ~/esp/esp-idf-v6.0.2/export.sh'" >> ~/.bashrc
source ~/.bashrc
```

From now on `get_idf` is enough in every new terminal. Espressif explicitly advises
against putting `export.sh` permanently into the shell profile: the environment is
deliberately a kind of virtual environment and would otherwise affect every shell — and
switching between several ESP-IDF versions would break.

**Windows:** the installer creates shortcuts in the Start menu:

- **ESP-IDF PowerShell** (recommended)
- ESP-IDF Command Prompt (cmd.exe)

This shortcut opens a terminal in which the environment is already active — only there
does `idf.py` work. In a normal PowerShell window, activate it by hand:

```powershell
C:\Espressif\frameworks\esp-idf-v6.0.2\export.ps1
```

Check (after activating):

```bash
idf.py --version
```

Remember for later: **almost every "idf.py not found / not recognized" means the
environment is not active in this window** — the terminal inside VS Code included.

### 1.3 Access to the serial port

**Linux:** serial devices belong to the group `dialout`. Without membership, every flash
attempt fails with "Permission denied":

```bash
sudo usermod -aG dialout $USER
```

Then **log out and back in**. Plug in the board and check which device name appears:

```bash
ls /dev/ttyACM* /dev/ttyUSB*
```

Rule of thumb: `/dev/ttyACM0` is the built-in USB-Serial-JTAG of ESP32-S3/C3/C6,
`/dev/ttyUSB0` a separate USB-UART converter (CP2102, CH340, FTDI) — typical for the
classic ESP32.

For JTAG debugging, OpenOCD additionally needs access rules. The matching rules file
comes with the OpenOCD installation and is copied once:

```bash
sudo cp ~/.espressif/tools/openocd-esp32/*/openocd-esp32/share/openocd/contrib/60-openocd.rules \
        /etc/udev/rules.d/
sudo udevadm control --reload-rules && sudo udevadm trigger
```

(The path differs slightly depending on the OpenOCD version —
`find ~/.espressif -name "60-openocd.rules"` finds it.)

**Windows:** the board appears as a COM port. Plug it in, then look in the **Device
Manager** under *Ports (COM & LPT)* for the number it got (e.g. COM5) — you need it for
flashing.

- If a **"USB Serial Device"** appears, it is the built-in USB-Serial-JTAG of
  ESP32-S3/C3/C6 — Windows 10/11 brings the driver.
- If a device with a question mark appears, the driver of the USB-UART converter is
  missing (CP210x, CH340, FTDI) — run the installer again or install the driver from the
  chip vendor.

For JTAG debugging, the JTAG part of the device must be assigned the WinUSB driver. The
installer usually does that; if OpenOCD later stops with "LIBUSB_ERROR_NOT_FOUND", the
tool **Zadig** helps: *Options → List All Devices*, select "USB JTAG/serial debug unit
(Interface 2)" and assign **WinUSB**. Important: only change interface 2 — the serial
part (interface 0) must stay the COM port.

### 1.4 VS Code and extensions

**Linux:**

```bash
sudo dnf install git gh       # Fedora
sudo apt install git gh       # Debian/Ubuntu
```

Install VS Code from **Microsoft's own package** — **NOT as a Flatpak**: the Flatpak
sandbox reaches neither the toolchain under `~/.espressif` nor the serial devices.

Fedora (RPM from the Microsoft repository):

```bash
sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc
sudo tee /etc/yum.repos.d/vscode.repo << 'EOF'
[code]
name=Visual Studio Code
baseurl=https://packages.microsoft.com/yumrepos/vscode
enabled=1
gpgcheck=1
gpgkey=https://packages.microsoft.com/keys/microsoft.asc
EOF
sudo dnf install code
```

Debian/Ubuntu: download the `.deb` from
[code.visualstudio.com](https://code.visualstudio.com/download) and install it; it adds
the Microsoft repository, so `apt upgrade` keeps VS Code current:

```bash
sudo apt install ./code_*.deb
```

**Windows:**

```powershell
winget install Git.Git
winget install GitHub.cli
winget install Microsoft.VisualStudioCode
```

(If the ESP-IDF installer already brought Git, winget says so and skips it.) Then, in a
NEW PowerShell window, set the line-ending strategy so that Windows and Linux machines
share the same repos without CRLF/LF noise:

```powershell
git config --global core.autocrlf input
```

**Extensions** (in VS Code: Ctrl+Shift+X, search, *Install*):

- **ESP-IDF** (publisher: Espressif Systems) — user interface for building, flashing,
  monitoring, menuconfig and JTAG debugging
- **C/C++** (Microsoft) — language support
- **CMake** (twxs) — syntax colours for CMake files

Projects that bring a `.vscode/extensions.json` (see section 2.6) suggest these
extensions automatically when opened. If no prompt appears: open the Extensions view and
type `@recommended` into the search field — the section "Workspace Recommendations" shows
them, the cloud icon installs all missing ones at once.

On first start, the ESP-IDF extension asks for the installation path (Command Palette →
**"ESP-IDF: Configure ESP-IDF Extension"**). Choose "Use existing setup" and point it to
the existing installation — do not let it download again, or there will be two ESP-IDF
copies on the machine and nobody knows which one is building.

### 1.5 Connect Git and GitHub once

```bash
git config --global user.name  "First Last"
git config --global user.email "address-of-your@github.account"
gh auth login        # GitHub.com -> HTTPS -> "Login with a web browser"
```

The e-mail should be the one of your GitHub account so commits are linked to it.
`gh auth login` signs you in once via the browser — after that `git push` works
permanently without a password prompt. (Your normal GitHub password never works for
pushing — GitHub requires tokens, and `gh` manages them for you.)

---

## Part 2: Create a new project (per project)

### 2.1 Create the project and set the target chip

Open a terminal, **activate the environment** (section 1.2), then:

```bash
cd ~/projects                       # Windows: cd C:\projects  (path without spaces/umlauts!)
idf.py create-project Project123
cd Project123
idf.py set-target esp32s3           # esp32 | esp32s2 | esp32s3 | esp32c3 | esp32c6
```

`create-project` creates a minimal, working project; `set-target` sets the chip and with
it the toolchain used (Xtensa or RISC-V). Which name belongs to which chip is in the side
note "The chip families compared".

**Important:** `set-target` regenerates the configuration and discards an existing
`sdkconfig` (the old one is kept as `sdkconfig.old`). So ALWAYS set the target first and
change settings afterwards — and write permanent settings into `sdkconfig.defaults`
anyway (section 2.3).

Alternatively, copy an official example as a starting point instead of an empty project —
often the faster way:

```bash
idf.py create-project-from-example "espressif/led_strip:led_strip_rmt_ws2812"
```

Naming rules as everywhere: short, without spaces or umlauts — in the path too.

### 2.2 First build, flash and monitor

```bash
idf.py build
idf.py -p <PORT> flash
idf.py -p <PORT> monitor
```

Or all in one go — the command you type most often in everyday work:

```bash
idf.py -p <PORT> flash monitor
```

Success criteria: the build ends with a size overview and a hint how to flash; after
`flash`, `monitor` runs and shows the chip's boot. **Quit the monitor with Ctrl+], not
with Ctrl+C** (Ctrl+C aborts in the middle of the output and leaves the port busy). More
useful key sequences in the monitor: Ctrl+T followed by Ctrl+R restarts the chip, Ctrl+T
followed by Ctrl+H shows the help.

Show memory usage — the numbers belong in the README:

```bash
idf.py size                 # overall overview
idf.py size-components      # broken down by component
```

In VS Code the same works through the ESP-IDF extension's buttons in the status bar
(target chip, port, build, flash, monitor) or through the Command Palette with "ESP-IDF:
Build your project" etc. Both call the same tools — the command line remains the
reference.

### 2.3 Configure: menuconfig and sdkconfig.defaults

```bash
idf.py menuconfig
```

opens the configuration UI (arrow keys navigate, space toggles, `/` searches, `S` saves,
`Q` quits). Here you set logging, Wi-Fi, partition table, optimisation level, stack sizes
and hundreds of other software options.

The result ends up in the file **`sdkconfig`** — and now comes the most important point
of this section:

> **`sdkconfig` does NOT belong in the repository, `sdkconfig.defaults` does.**

Reason: `sdkconfig` is a generated file containing the complete state of all options
(thousands of lines); it changes completely when the chip changes and gets new entries
with every ESP-IDF update. In the repository it produces endless conflicts.
`sdkconfig.defaults`, on the other hand, holds only the options the project
**deliberately** sets differently from the default — short, readable, immediately
understandable in `git diff`:

```
# sdkconfig.defaults - deliberately chosen project settings
CONFIG_ESPTOOLPY_FLASHSIZE_4MB=y
CONFIG_PARTITION_TABLE_CUSTOM=y
CONFIG_PARTITION_TABLE_CUSTOM_FILENAME="partitions.csv"
CONFIG_FREERTOS_HZ=1000
CONFIG_ESP_MAIN_TASK_STACK_SIZE=4096
```

So whoever wants a setting permanently adds it to `sdkconfig.defaults` after trying it in
`menuconfig`. If someone deletes their local `sdkconfig`, the next build automatically
creates the same configuration again.

### 2.4 Set up Debug and Release profiles

ESP-IDF has no ready-made "presets" like some other CMake environments, but it offers
everything needed to build two clean profiles. The difference lies in the optimisation
level and the amount of logging — and it is real: a Release build is a **different
machine program** from the Debug build.

Create two additional files:

`sdkconfig.defaults.debug`:

```
CONFIG_COMPILER_OPTIMIZATION_DEBUG=y
CONFIG_LOG_DEFAULT_LEVEL_DEBUG=y
CONFIG_COMPILER_OPTIMIZATION_ASSERTIONS_ENABLE=y
```

`sdkconfig.defaults.release`:

```
CONFIG_COMPILER_OPTIMIZATION_SIZE=y
CONFIG_LOG_DEFAULT_LEVEL_WARN=y
CONFIG_COMPILER_OPTIMIZATION_ASSERTIONS_SILENT=y
```

Then build into separate folders so the profiles never mix:

```bash
# Debug
idf.py -B build-debug   -D SDKCONFIG=sdkconfig.debug \
       -D SDKCONFIG_DEFAULTS="sdkconfig.defaults;sdkconfig.defaults.debug" build

# Release
idf.py -B build-release -D SDKCONFIG=sdkconfig.release \
       -D SDKCONFIG_DEFAULTS="sdkconfig.defaults;sdkconfig.defaults.release" build
```

(`-B` selects the build folder, `-D` sets CMake variables. In PowerShell, write each
command on one line or continue lines with a backtick `` ` `` instead of `\`. The commands
are long — that is why they belong in a small script or in `.vscode/tasks.json`, see
section 2.6.)

From this follows the rule for every shipped device: **develop and hunt bugs in Debug —
validate and ship ALWAYS the Release.** Whatever was only tested in Debug is untested.

The ESP-IDF counterpart to conditional debug output is the built-in logging — it knows
levels and filters automatically in Release:

```c
#include "esp_log.h"

static const char *TAG = "detector";

ESP_LOGE(TAG, "Error: sensor does not answer");    // Error   - also in Release
ESP_LOGW(TAG, "Reading borderline: %d", value);    // Warning - also in Release
ESP_LOGI(TAG, "Alarm triggered");                  // Info    - only in the Debug profile
ESP_LOGD(TAG, "Edges in window: %u", edges);       // Debug   - only in the Debug profile
```

Levels below the configured limit are **removed completely** by the compiler — no flash
usage, no run time, no accidental chatter on the production device. That is exactly why
no home-made `#ifdef` constructions are needed.

### 2.5 Output files: .bin, merged image and .dfu

After building, the build folder contains among others:

```
build-debug/Project123.elf                     # with debug symbols (for GDB and the monitor)
build-debug/Project123.bin                     # the application
build-debug/bootloader/bootloader.bin          # bootloader
build-debug/partition_table/partition-table.bin
build-debug/flash_args                         # which file belongs at which address
```

Unlike many microcontrollers, there is **not one single flash file** but several
sections. For development that does not matter (`idf.py flash` knows all of it), for
production it does: there you want **one** image written from address 0. Create it like
this:

```bash
cd build-release
esptool.py --chip esp32s3 merge_bin -o Project123-v1.0-merged.bin @flash_args
```

(Newer ESP-IDF versions also offer `idf.py merge-bin` for this.) This one `-merged.bin`
is the file that goes to a contract manufacturer or is loaded into a production tool.

**DFU (firmware update over USB without extra hardware)** is supported by ESP-IDF for
**ESP32-S2 and ESP32-S3** — these chips have a USB OTG unit. The ESP32 (classic), C3 and
C6 have no DFU; there the way is the serial port or OTA:

```bash
idf.py dfu              # creates the DFU image
idf.py dfu-flash        # flashes it (put the board into download mode first)
```

For updates of devices already shipped, however, **OTA over Wi-Fi** is the real way on the
ESP32 — see the OTA side note.

### 2.6 Project hygiene (our standard)

Four or five more files belong in every project. `Project123` is the example name
throughout.

#### `.gitignore`

Tells Git what NOT to version: everything generated and all machine-specific files.

```gitignore
# ==== Build output ====
build/
build-debug/
build-release/

# ==== Generated configuration (templates are in sdkconfig.defaults*) ====
sdkconfig
sdkconfig.debug
sdkconfig.release
sdkconfig.old

# ==== Third-party components downloaded by the Component Manager ====
managed_components/

# ==== Editor and tool caches ====
.cache/
.vscode/ipch

# ==== OS artefacts ====
.DS_Store
Thumbs.db
desktop.ini
```

**Explicitly do NOT ignore** (these belong in the repository): `sdkconfig.defaults*`,
`partitions.csv`, `dependencies.lock` (the Component Manager's lock file — it pins the
exact versions of third-party components, see the components side note) and of course
`CMakeLists.txt`, `main/` and `components/`.

#### `.vscode/extensions.json`

VS Code reads its configuration files as "JSON with comments" — `//` comments are allowed
here.

```jsonc
{
    "recommendations": [
        "espressif.esp-idf-extension",   // build, flash, monitor, JTAG debugging
        "ms-vscode.cpptools",            // C/C++ language support
        "twxs.cmake"                     // syntax colours for CMake files

        // Optional, proven - to enable, uncomment
        // (and add a comma to the previous line!):
        // ,"eamodio.gitlens"            // Git history in the editor: who/when/why per line
        // ,"ms-vscode.hexeditor"        // view .bin files as a hex dump
    ]
}
```

#### `.vscode/settings.json`

Project settings — port and OpenOCD configuration live here so everyone in the team has
the same defaults.

```jsonc
{
    // Serial port of the board - adjust per workstation if needed
    // (Linux e.g. "/dev/ttyACM0", Windows e.g. "COM5")
    "idf.port": "/dev/ttyACM0",

    // OpenOCD configuration matching the chip (see the chip side note):
    //   ESP32-S3 : board/esp32s3-builtin.cfg
    //   ESP32-C3 : board/esp32c3-builtin.cfg
    //   ESP32-C6 : board/esp32c6-builtin.cfg
    //   ESP32    : interface/ftdi/esp32_devkitj_v1.cfg + target/esp32.cfg (needs an ESP-Prog)
    "idf.openOcdConfigs": ["board/esp32s3-builtin.cfg"],

    // Couple the editor display to the real build:
    "C_Cpp.default.compileCommands": "${workspaceFolder}/build-debug/compile_commands.json"
}
```

The build creates the file `compile_commands.json` automatically. It holds the exact
compiler calls for every source file — so the error display in the editor matches what
the compiler actually sees.

#### `.vscode/launch.json`

For JTAG debugging. The ESP-IDF extension brings its own debug adapter
(`"type": "espidf"`), which starts OpenOCD and GDB itself:

```jsonc
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "ESP-IDF Debug (JTAG)",
            "type": "espidf",              // debug adapter of the ESP-IDF extension
            "request": "launch"
            // ,"initialBreakpoint": "app_main"   // stop right at program start
        }
    ]
}
```

It requires a chip with built-in JTAG (S3, C3, C6) or an external probe for the classic
ESP32 — details in the debugging side note. Important: you debug the state that is RUNNING
on the board; the ELF on disk must match it. So flash first, then debug.

#### `.vscode/tasks.json` (recommended)

Because the profile commands from section 2.4 are long, store them once as tasks and run
them afterwards via Ctrl+Shift+P → "Tasks: Run Task":

```jsonc
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Build Debug",
            "type": "shell",
            "command": "idf.py -B build-debug -D SDKCONFIG=sdkconfig.debug -D SDKCONFIG_DEFAULTS=\"sdkconfig.defaults;sdkconfig.defaults.debug\" build",
            "group": { "kind": "build", "isDefault": true }
        },
        {
            "label": "Build Release",
            "type": "shell",
            "command": "idf.py -B build-release -D SDKCONFIG=sdkconfig.release -D SDKCONFIG_DEFAULTS=\"sdkconfig.defaults;sdkconfig.defaults.release\" build",
            "group": "build"
        }
    ]
}
```

The default build then also starts with **Ctrl+Shift+B**. Important: the terminal in which
the task runs needs the activated ESP-IDF environment.

#### `README.md`

The project's business card — GitHub shows it as the start page. Rule: a new colleague
must be able to build, flash and place the state with the README alone.

````markdown
# Project123 — <one line: what is the device/firmware?>

- Chip: <e.g. ESP32-S3-WROOM-1-N8R2, 8 MB flash, 2 MB PSRAM>
- ESP-IDF: <ENTER VERSION, e.g. v6.0.2 — mandatory!>
- Special features: <Wi-Fi provisioning, OTA, partition layout, ...>

## Requirements

ESP-IDF <version>, VS Code with the extensions from .vscode/extensions.json.

## Build

```bash
idf.py -B build-debug -D SDKCONFIG=sdkconfig.debug \
       -D SDKCONFIG_DEFAULTS="sdkconfig.defaults;sdkconfig.defaults.debug" build
```

Reference values (with the ESP-IDF version above):
- Debug:   app <...> bytes
- Release: app <...> bytes

## Flash and monitor

```bash
idf.py -p <PORT> flash monitor      # quit the monitor: Ctrl+]
```

## Versions

- v1.0 (<date>): <what is in it> — built with ESP-IDF <version>

## Open points

- <known construction sites, planned validations>
````

Why the ESP-IDF version is mandatory: it determines compilers, libraries and default
settings and so makes every build reproducible years later. Why reference sizes: if a
build on another machine gives the same numbers, that is the quickest proof that the
environment is set up correctly.

### 2.7 Git and GitHub — what we do and why

First the terms, then the commands:

**Git** keeps a record of every committed state of the project in the hidden subfolder
`.git`. A committed state is called a **commit** — like a labelled photo of the entire
project folder at one point in time. **GitHub** is the server these commits are uploaded
to (**push**). `main` is the name of the main line (**branch**). A **tag** is a label on a
specific commit ("this is v1.0").

First create an EMPTY repository on github.com — without ticking "Add README", otherwise
it collides with the local state. Then, in the project folder:

```bash
git init                       # turns the folder into a Git project
git add .                      # put all files into the "basket"
                               #   (everything .gitignore does not exclude)
git commit -m "Project skeleton: idf.py create-project, target esp32s3, ESP-IDF v6.0.2"
git branch -M main             # name the main line "main" (GitHub standard)
git remote add origin https://github.com/<user>/<repo>.git
git push -u origin main        # upload; -u remembers the link
```

Record the **freshly created state as the first commit**, before own code is added — then
the history separates cleanly, forever, between "the tool created this" and "we changed
this".

The three everyday check commands (they cost nothing and change nothing):

```bash
git status          # Which files are changed/new? Where am I?
git diff            # What EXACTLY changed (line by line)? Quit: q
git log --oneline   # The history: one commit per line
```

Make it a habit: **`git status` and `git diff` before every commit** — commit what you have
seen and understood, not blindly. In VS Code the same works through Source Control
(Ctrl+Shift+G) with a side-by-side comparison.

#### Publishing production states: GitHub releases

Binary files do not belong in the repository — `build*/` is in .gitignore. Still, a
shipped state should stay at hand permanently. That is what **releases** are for: they
attach files to a tag, i.e. to exactly the source state they were built from.

```bash
git tag -a v1.0 -m "v1.0 - built with ESP-IDF v6.0.2"
git push origin v1.0
gh release create v1.0 build-release/Project123-v1.0-merged.bin \
   --title "v1.0" --notes "First production version. Built with ESP-IDF v6.0.2."
```

Alternatively in the browser: repo page → **Releases** → *Draft a new release* → choose
the tag → description → attach the file by drag and drop → *Publish release*.

#### Working together: how a colleague joins

1. **Grant access:** github.com → *Settings → Collaborators → Add people* (for private
   repos; public ones anyone can read).
2. **Set up the machine** following Part 1 — with **the same ESP-IDF version that is in
   the README**.
3. **Get the project and test the environment:**

```bash
git clone https://github.com/<user>/<repo>.git
cd <repo>
idf.py -B build-debug -D SDKCONFIG=sdkconfig.debug \
       -D SDKCONFIG_DEFAULTS="sdkconfig.defaults;sdkconfig.defaults.debug" build
```

   If the project uses Git submodules, add `--recurse-submodules` to the `clone`. The
   first build is also the environment test: the sizes must match the reference values in
   the README.

**The daily rhythm for two — three rules:** `git pull` before starting work; commit and
push small and often; only push states that build (`main` must be buildable for everyone
at any time).

**When the push is rejected** (`rejected — fetch first`): not an error, the colleague was
just faster. `git pull` fetches and merges. If both touched the same lines, a **merge
conflict** occurs: Git marks the spot with `<<<<<<<`, `=======`, `>>>>>>>`; VS Code offers
a merge editor with buttons. Procedure: decide the conflict on content, remove the markers
completely, **build**, `git add`, `git commit`, `git push`.

**Keeping conflicts small — two project-specific agreements:**

- Split the code into components (see the structure side note) — whoever works on
  different components does not collide in the first place.
- **Only one person changes `sdkconfig.defaults` and `partitions.csv` at a time**, and
  announces it: these files affect the whole project.

**Branches and pull requests** are the next step once the team grows or a risky change is
coming: `git switch -c feature/ota`, work, `git push -u origin feature/ota`, "Compare &
pull request" on GitHub — the colleague sees the complete diff, comments on the lines, and
only after approval is it merged into `main`. One rule always applies: **never
`git push --force` on `main`**.

---

## Part 3: The daily work cycle

```
change code -> save -> build -> flash + monitor -> git status/diff -> commit -> push
```

- Build and flash: `idf.py -B build-debug ... build` or
  `idf.py -p <PORT> -B build-debug flash monitor` (or the tasks from `tasks.json`,
  Ctrl+Shift+B).
- The **monitor is the main diagnostic tool**: `ESP_LOGI` output, and after a crash it
  automatically translates the backtrace into file names and line numbers. JTAG debugging
  only comes in when logging is no longer enough.
- Commit: `git add -u` (changed, already versioned files), `git add <new file>`,
  `git commit -m "..."`, `git push`.

#### Example: a complete run from Debug to delivery

The most important insight first: **switching from Debug to Release changes NO source
file.** That is exactly what the two profiles are for — the same code, two translations.

**Step 1 — develop, all in Debug:**

```bash
idf.py -B build-debug -D SDKCONFIG=sdkconfig.debug \
       -D SDKCONFIG_DEFAULTS="sdkconfig.defaults;sdkconfig.defaults.debug" build
idf.py -p <PORT> -B build-debug flash monitor
```

**Step 2 — build the Release (identical source state):**

```bash
idf.py -B build-release -D SDKCONFIG=sdkconfig.release \
       -D SDKCONFIG_DEFAULTS="sdkconfig.defaults;sdkconfig.defaults.release" build
```

Result: a smaller image, `ESP_LOGI`/`ESP_LOGD` are gone — without touching any file.

**Step 3 — flash THIS build and validate it on the hardware:**

```bash
idf.py -p <PORT> -B build-release flash monitor
```

**Step 4 — create the merged image, commit, publish:**

```bash
cd build-release && esptool.py --chip esp32s3 merge_bin -o Project123-v1.0-merged.bin @flash_args && cd ..
git tag -a v1.0 -m "v1.0 - built with ESP-IDF v6.0.2"
git push origin v1.0
gh release create v1.0 build-release/Project123-v1.0-merged.bin --title "v1.0" --notes "First production version."
```

#### Changing the configuration (menuconfig, partitions, components)

The ESP32 counterpart to a "hardware change": everything that affects the whole project is
committed deliberately and separately.

**Step 0 — clean starting point:** `git status` must be empty, otherwise commit first. Only
then does the diff show exclusively the new change.

**Step 1 — change:** `idf.py menuconfig`, change the option, save.

**Step 2 — make it permanent:** also add the changed option to `sdkconfig.defaults`
(otherwise it is gone in the next fresh clone). You find the right name in `menuconfig`
with `?` on the selected option, or by comparing:

```bash
git diff sdkconfig.defaults
```

**Step 3 — build and test:**

```bash
idf.py -B build-debug ... build      # must succeed
idf.py -p <PORT> -B build-debug flash monitor
```

Never commit an unbuilt state — otherwise a broken intermediate state sits in the history.

**Step 4 — commit:**

```bash
git add -u
git commit -m "Configuration: FreeRTOS tick to 1000 Hz"
git push
```

#### And if something went wrong? Undo in three levels

*Level 1 — NOT committed yet:*

```bash
git restore main/main.c    # reset one file to the last commit
git restore .              # discard ALL open changes (final!)
```

Click path: Source Control → arrow icon ("Discard Changes").

*Level 2 — already committed:* do not delete, reverse. `git revert` creates a new commit
that exactly undoes the old one; the history stays complete and honest:

```bash
git log --oneline          # history; the short hash first (e.g. a1b2c3d)
git revert a1b2c3d         # reverse this commit
git push
```

*Level 3 — just look, or bring back one file:*

```bash
git checkout a1b2c3d                        # look at the old state ("detached HEAD",
                                            #   a read-only trip - do not commit here)
git checkout main                           # back to the present
git restore --source a1b2c3d main/main.c    # bring just ONE file from an old commit
```

Click path for a file's history: select the file in the Explorer → expand the **Timeline**
at the bottom.

What we deliberately do NOT need: `git reset --hard` throws committed history away
irretrievably — `revert` and `restore` cover everything and stay traceable.

---

## Side note: the chip families compared

All chips named here are developed with the same ESP-IDF and the same commands — the
difference is in the CPU core, the toolchain and above all whether they have **JTAG and USB
on board**.

| Chip | Core(s) | Toolchain | `set-target` | Built-in USB-JTAG | DFU |
|---|---|---|---|---|---|
| **ESP32** (classic) | 2× Xtensa LX6 | xtensa-esp-elf-gcc | `esp32` | no — external probe needed | no |
| **ESP32-S2** | 1× Xtensa LX7 | xtensa-esp-elf-gcc | `esp32s2` | yes | **yes** |
| **ESP32-S3** | 2× Xtensa LX7 | xtensa-esp-elf-gcc | `esp32s3` | yes | **yes** |
| **ESP32-C3** | 1× RISC-V | riscv32-esp-elf-gcc | `esp32c3` | yes | no |
| **ESP32-C6** | 1× RISC-V | riscv32-esp-elf-gcc | `esp32c6` | yes | no |

What that means in practice:

- **ESP32 (classic):** the biggest choice of modules and boards, very proven, Wi-Fi 4 +
  Bluetooth Classic/BLE. For flashing, the boards carry a USB-UART converter (appears as
  `/dev/ttyUSB0` or e.g. `COM3`). Real JTAG debugging needs an external probe (e.g.
  ESP-Prog, ~€30) — in practice most people work with the serial monitor only.
- **ESP32-S3:** two cores, lots of RAM, PSRAM support, BLE, and — decisive for development
  — **USB-Serial-JTAG on board**: flash, monitor and debug over a single USB cable
  (`/dev/ttyACM0` or e.g. `COM5`), without extra hardware. DFU-capable as well. If you have
  the choice and value convenient debugging and USB updates, this is the one.
- **ESP32-C3:** cheap, frugal, one RISC-V core, BLE, USB-JTAG on board. Ideal for simple,
  low-power devices.
- **ESP32-C6:** like the C3, but with **Wi-Fi 6 plus Thread and Zigbee** — the chip for
  modern building and sensor networks (Matter).

Changing the chip in a project is a single command (`idf.py set-target esp32c6`) — but it
regenerates the configuration. That is exactly why all deliberate settings belong in
`sdkconfig.defaults` and not only in the generated `sdkconfig`.

---

## Side note: debugging — monitor, crash analysis, JTAG

On the ESP32 there are three levels of debugging. Most problems are solved by level 1 — so
go in this order.

**Level 1: serial monitor and logging.** `idf.py monitor` shows the `ESP_LOG...` output. On
the ESP32 this is not a stopgap but the usual approach: the system keeps running with
FreeRTOS, Wi-Fi stacks and interrupts while you watch — a breakpoint would prevent exactly
that (and with Wi-Fi active even cause connection drops).

**Level 2: crash analysis.** When the firmware crashes, the chip prints a message like
`Guru Meditation Error: Core 0 panic'ed (LoadProhibited)` with a backtrace. **As long as you
use `idf.py monitor`**, it translates the addresses automatically into function names,
files and line numbers — in any other terminal program you only see numbers. That is the
most important reason to use the bundled monitor. For crashes in the field you can also
enable the **core dump** (`menuconfig` → Core dump → Flash), which can be read out on the
next boot.

**Level 3: JTAG debugging** (breakpoints, single-stepping, variables). On S3/C3/C6 without
extra hardware:

```bash
idf.py -B build-debug openocd          # keep running in one terminal
idf.py -B build-debug gdb              # in a second terminal
```

More conveniently in VS Code: F5 with the configuration from section 2.6. The classic ESP32
needs an external probe (ESP-Prog) for this, connected to the board with four lines (TMS,
TCK, TDI, TDO) plus GND; the matching OpenOCD configuration then goes into
`idf.openOcdConfigs`.

Two things to know about JTAG debugging on the ESP32: first, the flashed state must match
the ELF on disk — so flash first, then debug. Second, long breakpoints do not get along well
with active radio connections and watchdogs; for time-critical sequences, logging is often
more telling than a breakpoint.

---

## Side note: adding components and libraries

Third-party code gets into an ESP-IDF project in three ways. The first is the normal case.

**Way 1: Component Manager (recommended).** ESP-IDF has an official component registry;
dependencies are declared and downloaded automatically:

```bash
idf.py add-dependency "espressif/led_strip^2.5.0"
```

This adds the dependency to `main/idf_component.yml`, downloads the component into
`managed_components/` on the next build, and writes the exact versions used into
**`dependencies.lock`**. Important for reproducibility: **`dependencies.lock` belongs in the
repository**, `managed_components/` does not (it is downloaded again at any time). That way
every colleague is guaranteed to build with the same third-party components.

**Way 2: Git submodules.** Useful for your own code shared across projects, or for
libraries not in the registry:

```bash
git submodule add https://github.com/<...>/<lib>.git components/<lib>
cd components/<lib> && git checkout v2.3.0 && cd ../..
git add . && git commit -m "Add component <lib> v2.3.0"
```

A submodule does not store the foreign files in your repo, only a **pointer** to an exact
commit/tag — the version is technically guaranteed, not merely noted. Updates are a mini
commit ("v2.3.0 → v2.4.0") instead of a giant diff from delete-folder-and-copy-again, in
which local patches would be silently overwritten. Colleagues clone such projects with
`git clone --recurse-submodules`.

**Way 3: just copy it in ("vendoring").** Put a folder under `components/`, done. Honestly
the way that causes trouble most often: the version is invisible, updates are risky. It is
right when the code is small, gets adapted anyway and permanently belongs to the project.

Rule of thumb: **from the registry → Component Manager. Own or external Git code →
submodule with a version tag. Only what really becomes project property → copy.**

*Update procedure compared:* with the Component Manager, `idf.py update-dependencies` (or an
adjusted version in `idf_component.yml`) changes `dependencies.lock` — the `git diff` is
short and shows exactly the version jumps. With a submodule you switch the tag in the
subfolder; the diff in the main project is **one** line (`-Subproject commit …` /
`+Subproject commit …`). What changed in content you read in the third-party project's
changelog in both cases. Then: build, test against the hardware, commit as a separate commit.

---

## Side note: project structure — components instead of everything in main.c

A freshly created project only has `main/main.c`. For anything beyond a test program it pays
to cut the code into **components** — the ESP-IDF counterpart to modules:

```
Project123/
├── CMakeLists.txt              # project root
├── sdkconfig.defaults          # deliberate settings (versioned)
├── sdkconfig.defaults.debug
├── sdkconfig.defaults.release
├── partitions.csv              # own partition table (optional)
├── dependencies.lock           # exact versions of third-party components
├── main/
│   ├── CMakeLists.txt
│   ├── idf_component.yml       # dependencies (Component Manager)
│   └── main.c                  # only the flow logic
└── components/
    ├── sensor/
    │   ├── CMakeLists.txt
    │   ├── sensor.c
    │   └── include/sensor.h
    └── display/
        ├── CMakeLists.txt
        ├── display.c
        └── include/display.h
```

A component registers itself in its own `CMakeLists.txt`:

```cmake
idf_component_register(SRCS "sensor.c"
                       INCLUDE_DIRS "include"
                       REQUIRES driver esp_timer)
```

`SRCS` are the source files, `INCLUDE_DIRS` the folders with the public headers (this path
becomes visible to everyone using the component), `REQUIRES` names the other components
needed. Nothing more is needed — ESP-IDF finds everything under `components/`
automatically, **nothing** has to be added to the root CMakeLists.

Pros: findability ("where is the sensor?" → `components/sensor`), small and precise
`git diff`s, fewer conflicts in team work, clear interfaces through the headers — and single
components can later be taken into other projects as submodules. Con: a few more files,
which bothers nobody in practice.

Recommendation: cut every new project like this from the start. For existing projects the
conversion usually only pays off when `main.c` becomes confusing — then component by
component, each as its own commit.

---

## Side note: OTA — firmware updates in the field over Wi-Fi

On the ESP32, the usual way to update shipped devices is not USB but **OTA**
(over-the-air): the device downloads a new image itself and boots it. Three building blocks
belong to it:

**1. Partition layout.** Two app partitions are needed so that the new image can be written
while the old one is still running. Create your own `partitions.csv` for that (versioned!):

```
# Name,   Type, SubType, Offset,  Size
nvs,      data, nvs,     ,        0x6000
otadata,  data, ota,     ,        0x2000
phy_init, data, phy,     ,        0x1000
ota_0,    app,  ota_0,   ,        1500K
ota_1,    app,  ota_1,   ,        1500K
```

and enable it in `sdkconfig.defaults`:

```
CONFIG_PARTITION_TABLE_CUSTOM=y
CONFIG_PARTITION_TABLE_CUSTOM_FILENAME="partitions.csv"
```

Important: the app must fit into **one** of these partitions — choose the sizes generously,
but matching the flash chip of the module.

**2. The sequence in the device.** ESP-IDF brings the library `esp_https_ota`: the device
checks (e.g. via HTTPS and a version comparison) whether a new image is available, downloads
it into the free partition, marks it as the boot partition and restarts. If the boot fails,
or the new firmware does not report itself as "good", the bootloader falls back to the old
partition (rollback) — exactly that makes OTA fit for the field.

**3. Distribution.** The application's `.bin` (not the merged image!) is put on a server.
Conveniently, that is exactly the file that is also attached to the GitHub release — so
version and image stay linked.

Security notes that belong to production readiness: use HTTPS with a verified certificate,
build a **version check** into the firmware (no downgrade), and for products with higher
protection needs enable **Secure Boot** and **flash encryption** — both only after reading
the Espressif documentation thoroughly, since these options are partly burned into the chip
irreversibly.

If you prefer USB updates: on ESP32-S2/S3 the DFU way is possible too (section 2.5), on all
chips flashing over the serial port.

---

## Part 4: Checklist for every new project

- [ ] ESP-IDF environment activated in the terminal (`get_idf` / ESP-IDF PowerShell)
- [ ] Project created with `idf.py create-project`, name and path without spaces/umlauts
- [ ] `idf.py set-target <chip>` run FIRST
- [ ] First build runs, flashing and monitor tested
- [ ] Deliberate settings in `sdkconfig.defaults` (not only in `sdkconfig`)
- [ ] Debug and Release profiles created (`sdkconfig.defaults.debug/.release`)
- [ ] `.gitignore`, `.vscode/`, `README.md` added — including the **ESP-IDF version** and
      reference build sizes
- [ ] On Windows: `git config --global core.autocrlf input` set (once per machine)
- [ ] Created state = first commit, repo on GitHub, push successful
- [ ] Code cut into components instead of everything in `main.c`
- [ ] `dependencies.lock` versioned (if third-party components are used)
- [ ] For OTA products: own `partitions.csv` versioned, rollback tested
- [ ] Release build made, validated on hardware, tagged and published as a GitHub release

---

## Part 5: Troubleshooting — typical errors and how to fix them

**"idf.py: command not found" / "is not recognized"**
The ESP-IDF environment is not active in this terminal — by far the most common error. See
section 1.2 (on Windows: open the terminal via the Start menu shortcut **ESP-IDF
PowerShell**, or run `export.ps1`). This also applies to the terminal in VS Code and to
tasks from `tasks.json`.

**Linux: "Permission denied: '/dev/ttyACM0'"**
The user is not in the group `dialout` (step 1.3) — or was not yet when logging in.
`sudo usermod -aG dialout $USER`, then log out and back in (`groups` shows the active
groups).

**Linux: the port disappears or is busy (ModemManager, brltty)**
ModemManager (installed by default on Fedora and Ubuntu) sometimes probes serial devices
and grabs the port shortly after plugging in — flashing then fails sporadically. Test:
`sudo systemctl stop ModemManager`, then flash again. Permanent fix: disable ModemManager
(`sudo systemctl disable --now ModemManager`) if no cellular modem is used.

On Ubuntu, `/dev/ttyUSB0` of a CH340 converter can vanish right after plugging in:
`sudo dmesg | tail` then shows "interface 0 claimed by ch341 while 'brltty' sets config".
brltty is the driver for braille displays; without one it can go:
`sudo apt remove brltty`.

**Linux: OpenOCD "LIBUSB_ERROR_ACCESS" / does not find the debug port**
The udev rules are missing (step 1.3). Copy the rules file, reload the rules, unplug and
replug the board.

**Windows: the build stops with mysterious path errors**
Almost always spaces, umlauts or a path that is too long. ESP-IDF and projects belong in
`C:\Espressif` and `C:\projects` — not under "Documents"/OneDrive. Also allow long paths in
Windows (group policy or registry `LongPathsEnabled`).

**Windows: no COM port in the Device Manager / device with a question mark**
The driver of the USB-UART converter is missing (CP210x, CH340, FTDI) — run the ESP-IDF
installer again with the driver option. For S3/C3/C6 with built-in USB: try another cable
(many USB-C cables are charge-only without data lines).

**Windows: OpenOCD "LIBUSB_ERROR_NOT_FOUND"**
The JTAG interface lacks the WinUSB driver. With **Zadig**, assign WinUSB to "USB
JTAG/serial debug unit (Interface 2)" — interface 0 (the COM port) stays untouched.

**Windows: antivirus/SmartScreen slows down or blocks**
Espressif installers are signed ("More info → Run anyway"). With company virus scanners,
have `C:\Espressif` and the project folder added as exceptions — otherwise every build
becomes painfully slow.

**Flashing fails: "Failed to connect to ESP32: Timed out waiting for packet header"**
The chip is not in download mode. Remedies in this order: hold the BOOT button, briefly
press RESET/EN, release BOOT, then flash again. Other candidates: a charge-only cable
without data lines, too high a baud rate (`idf.py -b 115200 flash`), a busy port (is a
monitor still running?), too weak a power supply.

**The monitor shows only garbage**
Wrong baud rate — the default is 115200 (`CONFIG_ESP_CONSOLE_UART_BAUDRATE`). Garbage ONLY
in the first lines, on the other hand, is normal: that is the output of the ROM bootloader
at a different baud rate.

**"Guru Meditation Error" / the device keeps restarting**
A crash. Always use `idf.py monitor` — it translates the backtrace into file names and line
numbers. Common causes: access through a null pointer, a task's stack overflowing (increase
the stack size in `menuconfig`), or too weak a power supply if the restart happens exactly
when the radio switches on ("Brownout detector was triggered" — another cable, another USB
port or an external power supply).

**`set-target` deleted my configuration**
That is intended: the configuration is chip-specific and gets regenerated (the old one is
kept as `sdkconfig.old`). That is exactly why deliberate settings belong in
`sdkconfig.defaults` — from there they are taken over again automatically.

**After an ESP-IDF update the project no longer builds**
First clean up thoroughly: `idf.py fullclean`, then rebuild. Then check whether the new
ESP-IDF version requires changes (Espressif publishes a migration guide with every major
release). In general: ESP-IDF updates are a commit of their own and are tested against the
hardware — not done on the side.

**`idf.py build` reports missing components or headers**
Often the entry in `REQUIRES` of your own component is missing (see the structure side note)
or a dependency in `idf_component.yml`. After changes to components, `idf.py fullclean`
helps too.

**VS Code: warning about two IntelliSense engines**
If you installed a clangd-based engine in addition to the C/C++ extension, you get duplicate
error displays. Disable one of them — set `C_Cpp: Intelli Sense Engine` to `disabled` in the
settings (tab "Workspace") if clangd should win. It has no effect on building and flashing.

**The editor underlines correct code / does not know ESP-IDF functions**
The link to the build database is missing: point `C_Cpp.default.compileCommands` in
`.vscode/settings.json` to the `compile_commands.json` of the build folder (section 2.6) and
build once so the file exists.

**The ESP-IDF extension does not find the installation**
Command Palette → "ESP-IDF: Configure ESP-IDF Extension" → "Use existing setup" and point it
to the installation path. Never let it download a second copy in parallel.

**`git status`: "nothing to commit" — although something was changed**
Almost always: the wrong folder, or the change never arrived (e.g. a file unpacked somewhere
else). Check the current path, then `git diff` — if it is empty, nothing was actually
changed.

**`git push` → authentication error**
GitHub does not accept account passwords. Run `gh auth login` (section 1.5); after that
pushing works permanently.

**The build is suddenly very slow**
Often the virus scanner (add the build folder and the toolchain as exceptions), or a project
on a network drive or in a cloud sync folder — projects belong on the local disk.

---

## History

Until October 2026 this guide existed as two German repositories, `esp32-workflow-linux`
and `esp32-workflow-windows`. They were merged into this one and translated to English.

## License

[MIT](LICENSE).
