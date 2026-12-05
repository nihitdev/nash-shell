# Packaging Nash

Arch users can install the development build from the AUR. Debian and Ubuntu
users can build a local APT package from their Nash checkout.

## Debian and Ubuntu

Build on the distribution release where you plan to install the package.
For example, on Ubuntu 24.04, run these commands from the repository root.

```sh
sudo apt update
sudo apt install build-essential cmake dpkg-dev file libtomlplusplus-dev python3
cmake -S . -B build-deb -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr
cmake --build build-deb --parallel
ctest --test-dir build-deb --output-on-failure
cpack --config build-deb/CPackConfig.cmake -B build-deb/packages
sudo apt install ./build-deb/packages/nash_*.deb
```

The GitHub Actions build also uploads an Ubuntu 24.04 package artifact after an
APT installation and removal check. Use the exact package filename if the output
directory contains multiple versions. CPack uses `dpkg-shlibdeps` to generate
the shared-library dependencies for the build distribution. Remove the package with
`sudo apt remove nash`.

## Arch Linux

The [nash-shell-git AUR package](https://aur.archlinux.org/packages/nash-shell-git)
builds the current Nash development branch. Install it with an AUR helper.

```sh
yay -S nash-shell-git
```

With `paru`, use `paru -S nash-shell-git`. You can also build from the AUR
without a helper.

```sh
sudo pacman -S --needed base-devel git
git clone https://aur.archlinux.org/nash-shell-git.git
cd nash-shell-git
makepkg -si
```

Launch it with `nash` and remove it with `sudo pacman -R nash-shell-git`.
The upstream recipe lives in `packaging/arch/PKGBUILD`. Run
`makepkg --printsrcinfo > .SRCINFO` after updating the recipe for the AUR.

## Installed files

Both packages install the shell under `/usr/bin`, bundled themes and a sample
configuration under `/usr/share/nash`, and the handbook under
`/usr/share/doc/nash`. They include the MIT license and both copyright notices.
Starship is optional. Personal configuration stays in your home directory.
