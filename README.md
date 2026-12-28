<div align="center">

# BharatOS

**An operating system built from scratch, with its own desktop, apps and networking.**

[![CI](https://github.com/Siddhesh-source/BharatOS/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Siddhesh-source/BharatOS/actions/workflows/ci.yml)
![Platform: x86-64](https://img.shields.io/badge/platform-x86--64-26324A)
![Boot: BIOS and UEFI](https://img.shields.io/badge/boot-BIOS%20%2B%20UEFI-26324A)
![Languages: C, Assembly, Rust](https://img.shields.io/badge/C%20%C2%B7%20Assembly%20%C2%B7%20Rust-B35F1A)

[**Download**](https://github.com/Siddhesh-source/BharatOS/releases/latest) ·
[**Watch the demo**](docs/demo/bharatos-demo.mp4) ·
[Run it](#run-it) ·
[How it works](#how-it-works) ·
[Documentation](#documentation)

<br>

<a href="docs/demo/bharatos-demo.mp4"><img src="docs/demo/bharatos-demo.webp" width="880" alt="BharatOS boots, logs in, runs a script, opens the first website, contains a crash, plays a video and logs out"></a>

</div>

## What it is

BharatOS is a complete operating system for 64-bit PCs. It boots, asks for your
name and opens a desktop where you can write code, browse the web and watch a video.

There is no Linux underneath and no C library. The kernel, the drivers, the
network stack, the window system and every app were written for this project.

## What you can do in it

| App | What it does |
|---|---|
| **Code** | Edit files with syntax colouring and run shell scripts |
| **Browser** | Open web pages over BharatOS's own networking |
| **Terminal** | A shell with 36 commands for files, threads, CPUs and the network |
| **Files** | Create, open, rename, copy and delete |
| **Player** | Watch video in a window or full screen |
| **Monitor** | See live load on every CPU |
| **Health** | Run the system's self-checks and see a crash being contained |

You can log in using English, Hindi or Marathi.

<table>
<tr>
<td width="50%"><img src="docs/screenshots/first-website.png" alt="The BharatOS browser showing the World Wide Web project page"><br><sub>The browser, showing the world's first website</sub></td>
<td width="50%"><img src="docs/screenshots/code.png" alt="The BharatOS code editor"><br><sub>The code editor</sub></td>
</tr>
<tr>
<td><img src="docs/screenshots/login-hindi.png" alt="The login screen in Hindi"><br><sub>Login in Hindi</sub></td>
<td><img src="docs/screenshots/term.png" alt="The BharatOS terminal"><br><sub>The terminal</sub></td>
</tr>
</table>

## How it works

```mermaid
flowchart TB
    A["<b>Apps</b><br/>Code, Browser, Terminal, Files, Player, Monitor, Health"]
    B["<b>Services</b><br/>window manager, TCP/IP, files, a Rust service"]
    C["<b>Kernel</b><br/>scheduler, memory, multi-core, crash handling"]
    D["<b>Hardware</b><br/>CPU, timers, network card, keyboard, mouse, screen"]
    A --> B --> C --> D
```

| Part | How it is built |
|---|---|
| **Scheduler** | Each CPU has its own queue, and an idle CPU takes work from a busy one. Supports up to 16 CPUs. |
| **Memory** | A buddy allocator and slab caches, with demand paging and copy-on-write |
| **Networking** | An Intel e1000 driver, then ARP, IP, DHCP, DNS, TCP and HTTP |
| **Desktop** | Redraws only what changed, with smooth text and shadows drawn in integer maths |
| **Safety** | A crash in a contained thread ends that thread, prints a readable report and leaves the rest running |

Today the apps run as kernel threads behind small, fixed interfaces. That lets them
move to user mode without a rewrite, which is the [next big step](WAY_AHEAD.md).

## How it is tested

- **On every boot,** 707 checks run inside the real kernel, and the desktop shows the result.
- **On every pull request,** CI boots the system, logs in, types commands, fetches a page
  over its own TCP and drives the desktop.
- **On the host,** about 4 million randomised cases test the memory and scheduler code.
- **On purpose,** 13 kernels are built to crash, and each crash report is checked.

## Run it

**The quick way, with nothing to build:**

1. Install [QEMU](https://www.qemu.org/download/), the free program that runs BharatOS in a window.
   On Windows: `winget install SoftwareFreedomConservancy.QEMU`
2. [Download the latest release](https://github.com/Siddhesh-source/BharatOS/releases/latest) and unzip it.
3. On Windows, double-click `start-windows.bat`. On Linux or macOS, run `sh start.sh`.

Type any name to log in. Press F12 for a guided tour.

### Build it yourself

You need Python 3.9+, Clang and LLD, NASM and QEMU. Rust is optional.

```bash
git clone https://github.com/Siddhesh-source/BharatOS.git
cd BharatOS
python scripts/fetch_limine.py     # once, to get the bootloader
python build.py demo               # opens the desktop in a QEMU window
```

<details>
<summary><b>Installing the tools</b></summary>

**Linux or WSL**

```bash
sudo apt install python3 clang lld llvm nasm qemu-system-x86 ovmf
```

**Windows:** install the same tools. If they are not on your `PATH`, copy
`.env.example` to `.env` and set where each one is.

**Rust service (optional)**

```bash
rustup target add x86_64-unknown-none
```

</details>

<details>
<summary><b>All build commands</b></summary>

| Command | What it does |
|---|---|
| `python build.py demo` | Opens the desktop. Add `--auto` for a hands-free tour. |
| `python build.py run` | Boots with a text console. Use `run-uefi` for UEFI. |
| `python build.py test` | Builds, boots and checks everything. Add `--smp N` to choose the CPU count. |
| `python build.py unit` | Runs the host tests |
| `python build.py test-faults` | Builds and checks the 13 crashing kernels |
| `python build.py bench` | Measures speed and updates the [benchmarks](docs/benchmarks.md) |
| `python build.py debug` | Starts QEMU paused, ready for GDB or LLDB |

</details>

## Documentation

| Document | What it covers |
|---|---|
| [Project overview](docs/PROJECT_OVERVIEW.md) | The whole system on one page |
| [Concepts](CONCEPTS.md) | The main ideas in plain words |
| [High-level](docs/design/HLD.md) and [low-level](docs/design/LLD.md) design | How the parts fit, and their exact structures |
| [Bug journal](docs/BUG_JOURNAL.md) | 23 hard bugs, each with its cause, fix and test |
| [Decision log](docs/UPDATES.md) | Why it is built this way, and what was rejected |

## Credits

BharatOS starts with the [Limine](https://github.com/limine-bootloader/limine) bootloader.
Text is set in IBM Plex and Noto, both under the SIL Open Font License. The sample video is from
Big Buck Bunny, © Blender Foundation, CC BY 3.0.
