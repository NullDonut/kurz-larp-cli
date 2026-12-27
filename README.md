# Kurz Larp CLI
A hackatime TUI made in [kurz](https://github.com/kurz-lang).At its current status one can search via their hackatime username (EXACT).

## Preview
- [Preview vid](preview.mp4)
- Images
<img src="one.png" alt="Image not loaded" width="450">
<img src="two.png" alt="Image not loaded" width="450">

## Features
- Made in kurz btw
- The planet speed depend upon the comparetive coding you have done in that language. i.e. if you code in python more the planet speed will be high.
- Please give me feedback (i am still a beginner and learning)
- Adapts to the terminal theme you have set.

## Installation

### Option 1: Install script (Linux)

The scripts download the release binary and install it to `~/.local/bin/kurztime`.

**x86_64:**
```bash
curl -fsSL https://raw.githubusercontent.com/Nulldonut/kurz-larp-cli/main/install/linux-x86_64.sh | sh
```

**ARM64 (aarch64):**
```bash
curl -fsSL https://raw.githubusercontent.com/Nulldonut/kurz-larp-cli/main/install/linux-aarch64.sh | sh
```

Not sure which one you need? Run `uname -m`. `x86_64` means the first script, `aarch64` or `arm64` means the second.

If you'd rather read the script before running it:
```bash
git clone https://github.com/Nulldonut/kurz-larp-cli.git
cd kurz-larp-cli
less install/linux-x86_64.sh
sh install/linux-x86_64.sh
```

If the script prints a warning that `~/.local/bin` is not in your `PATH`, add this line to your `~/.bashrc` or `~/.zshrc` and restart your shell:
```bash
export PATH="$HOME/.local/bin:$PATH"
```

Check that it works:
```bash
kurztime
```

### Option 2:Manual Release
-  Using releases (in releases there are raw binaries that can be installed and used)
```bash
chmod +x kurztime-linux-x64
mv kurztime-linux-x64 ~/.local/bin/kurztime
```

### Usage
- '/' for searching.
- Usage:
```bash
kurztime
```


## TBD (Future)
- Add a proper API and @me handling (api dialog is there but glitchy)
- Improve the UI ig.
