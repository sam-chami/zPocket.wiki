## How to compile GNOME Shell Mobile
[GNOME shell mobile](https://gitlab.gnome.org/verdre/gnome-shell-mobile) is a set of patches on top of GNOME that improve user experience on mobile devices.

To build it you need to:

### Install dependencies

### Clone the Repositories

```bash
git clone https://gitlab.gnome.org/verdre/gnome-shell-mobile.git
git clone https://gitlab.gnome.org/verdre/mutter-mobile.git
git clone https://gitlab.gnome.org/verdre/gnome-settings-daemon-mobile.git
```
These three repositories are necessary to build GNOME shell mobile

### Switch to your desired branch. 
I recommend to switch to gnome-46-mobile, which is the last supported stable release.

```bash
cd gnome-shell-mobile
git checkout gnome-46-mobile

cd ../mutter-mobile
git checkout gnome-46-mobile

cd ../gnome-settings-daemon-mobile
git checkout gnome-46-mobile
```

### Build each repo

#### Build `mutter-mobile`:
```bash
cd ../mutter-mobile
meson setup build --prefix=/usr
ninja -C build
sudo ninja -C build install
```

#### Build `gnome-settings-daemon-mobile`:
```bash
cd ../gnome-settings-daemon-mobile
meson setup build --prefix=/usr
ninja -C build
sudo ninja -C build install
```

#### Build `gnome-shell-mobile`:
```bash
cd ../gnome-shell-mobile
meson setup build --prefix=/usr
ninja -C build
sudo ninja -C build install
```

***You're done!***