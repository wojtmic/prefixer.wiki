# Quickstart Guide
Ready to level up your prefixes?
## Installation
### Arch 
install `prefixer` with your favorite AUR helper, for example:
```bash
yay -S prefixer
```
**Arch is the primarily targeted distribution!**

### NixOS 
add an input (pinned to the most recent release for stability):
```nix
inputs.prefixer.url = "github:wojtmic/prefixer/1.3.6";
```

Then add the package:
```nix
home.packages = [
  inputs.prefixer.packages.${pkgs.system}.default
];
```

### Any other distro
Use `pipx` (or `uv`) to get it from PyPI:
```bash
pipx install prefixer
```
or
```bash
uv tool install prefixer
```

## Usage
With Prefixer installed, you can get started right away. Below are some example usages. Please note that game names don't have to be exact!
### Installing BepInEx 5
```bash
prefixer <game name> tweak loaders.bepinex
```

### Preparing Fallout 4
```bash
prefixer 'Fallout 4' tweak loaders.bepinex
```

### Opening the prefix folder
```bash
prefixer <game name> openpfx
```