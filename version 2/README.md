# The Path to Moksha

*The Path to Moksha* is a spiritual 2D platform game built with Python and
Pygame. It supports keyboard, gamepad, and on-screen controls.

## Watch the trailer

- [Trailer on YouTube](https://youtu.be/LsAIyxlmB6s) (wide, 58 seconds)
- [Trailer as a YouTube Short](https://youtube.com/shorts/DD9ftNmjd1I) (tall, for phones)

## Play the game

### macOS

1. Download the zip for your Mac from the project's
   [Releases page](https://github.com/rahijaingithub/Path_To_Moksha/releases)
   and open it. **Apple menu → About This Mac** shows which one you need:
   * `PathToMoksha-mac.zip` for a Mac with an Apple chip (M1 or later), on
     macOS 11 or newer.
   * `PathToMoksha-mac-intel.zip` for a Mac with an Intel processor, on
     macOS 10.13 or newer.
2. Move `PathToMoksha.app` to `Applications` if desired.
3. Open the app. For an ad-hoc-signed or unnotarized local build, right-click
   the app in Finder, choose **Open**, then confirm **Open** on the first launch.

If macOS reports that the app is incompatible with your Mac, check that you
took the zip that matches its processor. Failing that, use the source launcher
below or create a native local build with `build_macos.sh`.

### Windows

Download `PathToMoksha.exe` from the Releases page and double-click it.

### Linux and Chromebook

A Chromebook needs its Linux development environment turned on first
(**Settings → About ChromeOS → Developers**). School-managed Chromebooks often
have this switched off.

1. Download the file for your processor from the Releases page:
   `PathToMoksha-linux-x86_64.tar.gz` for Intel or AMD,
   `PathToMoksha-linux-arm64.tar.gz` for ARM. Running `uname -m` in the Linux
   terminal prints `x86_64` or `aarch64` (ARM).
2. On a Chromebook, move the file into **Linux files**.
3. In the Linux terminal:

```bash
tar -xzf PathToMoksha-linux-*.tar.gz
./PathToMoksha
```

Profiles and high scores are stored in `~/.local/share/PathToMoksha`. The Linux
build needs glibc 2.35 or newer (Debian 12, Ubuntu 22.04 or later).

## Run from source

Python 3.11 or newer is recommended.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python src/main.py
```

On macOS, `play_macos.command` provides a convenient launcher. If necessary,
make it executable once with `chmod +x play_macos.command`.

## Build for macOS

Run the build on a Mac:

```bash
chmod +x build_macos.sh
./build_macos.sh
```

The build produces `dist/PathToMoksha.app` and
`dist/PathToMoksha-mac.zip`. See [the developer reference](docs/DEV_REFERENCE.md)
for architecture and code-signing options.

Player profiles and high scores on macOS are stored in
`~/Library/Application Support/PathToMoksha`.

More gameplay and installation information is available in
[the game guide](docs/README.md).
