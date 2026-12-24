[🇧🇷 Português](README.md) · 🇺🇸 English

# Brisa Cobrinha (Snake)

<p align="center"><img src="docs/tela.png" width="80%" alt="Screenshot on the tablet"></p>

**The snake game, made for fingers.** Eat, grow and don't bite yourself: speed goes up with length and your best
score is kept.

Written in C with cairo and Xlib for the **[Brisa OS](https://github.com/Brisa-OS/brisa-os)** tablet (one core at
1 GHz, 512 MB of RAM, 800×480 screen). It replaced nSnake in a terminal, which was unplayable on the tablet: here
each step only redraws the cells that change (head, neck, tail, food). It is in the Brisa store, under **Games**.

## How to play

- **Big direction pad** next to the field (≥ 76 px, with a touch area larger than the drawing): the snake turns
  **on touch**, without waiting for release, and queues up to 2 turns for quick curves.
- **Swiping** on the field also turns the snake.
- Nothing covers the game: the controls live in the window itself.
- **⚙ Settings:** pad side (right or left), button size and spacing.
- Keyboard (optional): arrows, `P`/space pause, `Enter` restart, `Esc` quit.
- Best score is saved in `~/.estacao/cobrinha.recorde`.

## Contents

- `src/cobrinha.c`: the whole game (one file);
- `idiomas/en.txt`: English translation catalog;
- `Config.in` and `cobrinha.mk`: Buildroot package (BR2_EXTERNAL of `brisa-os`).

## Build

Inside `brisa-os`, through `scripts/03-build-linux.sh`. Outside it, on Linux with X11 and cairo, with the headers
from [brisa-base](https://github.com/Brisa-OS/brisa-base) (`estacao.h`, `idioma.h`):

```bash
gcc -std=gnu99 -O2 -I<path to brisa-base> src/cobrinha.c $(pkg-config --cflags --libs cairo cairo-xlib x11) -lm -o cobrinha
```

## Hardware

Brisa OS was built and tested on **one specific device**. Other hardware needs adapting (the DTS, U-Boot, drivers
and touch calibration are this tablet's), but the interface, the store and the apps do not depend on it: see
[which tablets are most likely to work](https://github.com/Brisa-OS/brisa-os/blob/main/docs/en/compatibility.md) and
[how to port it](https://github.com/Brisa-OS/brisa-os/blob/main/docs/en/porting.md).

| Item | Part |
|---|---|
| Tablet | **Ainol Novo 7 Rainbow** (7"), generic **SC3076N_V02** mainboard (revision V02, 2012; used by several brands) |
| SoC | **Allwinner A13** (sun5i): single **ARM Cortex-A8** core at 1 GHz, **Mali-400 MP1** GPU (Mesa/lima) |
| PMIC | X-Powers **AXP209** |
| RAM | **512 MB** DDR3 (2× SK Hynix H5TQ2G83EFR, 16-bit bus) |
| Storage | 4 GB **Hynix H27UBG8T2BTR** NAND (MLC, used in SLC mode = ~2 GB) + microSD |
| Display | 7" RGB LCD, **800×480**, LED backlight |
| Touch | capacitive, LT70020A1 sensor with a **Silead GSL1680** controller (I2C) |
| Wi-Fi | **Realtek RTL8188EUS** (USB, 802.11n; swapped in by the author, `rtl8xxxu` driver). Original: MediaTek MT7601U |
| Battery | 3.7 V, 2300 mAh |
| Buttons | Power, Volume −/+, Home (LRADC) |
| Ports | micro-USB OTG (also used in FEL mode for flashing), microSD, DC charger, headphones |

Details, board photos and the reverse-engineering diary (in Portuguese): [`docs/01-hardware.md`](https://github.com/Brisa-OS/brisa-os/blob/main/docs/01-hardware.md).

## Authors

Created together by **Alan Grossi** and **Claude** (Anthropic) in 2026: Alan defines the product, builds and tests
the hardware and approves every release; Claude, through Claude Code, writes the code, the build scripts and the
documentation. Commits carry both names.

## License

GPL-3.0 or later.
