<p align="center"><img src="docs/images/rasbora-logo.svg" alt="Rasbora" width="240"></p>

# Rasbora

Rasbora is a Linux desktop built on Debian (`amd64` and `arm64`) for people at home on a Mac. Its desktop is written from scratch in C++ and Skia, from the Wayland compositor to the built-in apps.

Rasbora is an independently maintained fork of [Cutefish](https://github.com/cutefishos/cutefish). It keeps Cutefish's code, licenses and copyright notices, and follows its development; it is not affiliated with or endorsed by the Cutefish project.

## Highlights

- **Wayland compositor and shell** — `cutefish-compositor` handles window management, effects and animations, and draws the menu bar, Dock, launcher and lock screen directly. `cutefish-dm` manages login and starts the session.
- **Native C++ and Skia toolkit** — `cutefish-toolkit` is a lightweight native UI toolkit shared by the desktop and every built-in app: Files, Settings, Terminal, Text Editor, Preview, Video Player, Calendar, Calculator, Clock, Disk Utility and System Monitor.
- **Compositor-level agent control** — With [`cutefish-computer-use`](https://github.com/chengzhi23/cutefish-computer-use), MCP-compatible agents such as Claude Code and Codex can see the screen, click and type through the compositor itself. Rasbora asks permission first, keeps a Stop button in the menu bar while an agent is active, and pauses the moment you touch the pointer or keyboard.

## Getting Rasbora

- **Build from source**: Follow [docs/building.md](docs/building.md) to build and install the Rasbora desktop on an existing Linux distribution.

## Documentation

The documentation lives in [`docs/`](docs/README.md).

## Feedback & Contributing

- **Source code**: The Rasbora repositories are forks of the Cutefish ones under [github.com/chengzhi23](https://github.com/chengzhi23?tab=repositories); each keeps its Cutefish name.
- **Issues & feedback**: Open an issue in this repository for general questions, feedback or cross-component bugs, or in the specific component repository.
- **Translations**: See [docs/translating.md](docs/translating.md).

## License

This repository is licensed under the [BSD-3-Clause License](LICENSE), as Cutefish licensed it. Individual component repositories may use their own licenses; see each repository's `LICENSE` file for details.
