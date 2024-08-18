A new release was made and you wanna upgrade to the version? Then save your config by moving it out of the PhantomSDR-Plus directory and delete the folder, after deleting the folder run setup commands again (as you mostly need to recompile and replace the frontend):

```
git clone --recursive https://github.com/Steven9101/PhantomSDR-Plus.git
cd PhantomSDR-Plus
chmod +x install.sh
sudo ./install.sh

```

Or manually

```
git clone --recursive https://github.com/Steven9101/PhantomSDR-Plus.git
cd PhantomSDR-Plus
meson build --optimization 3
meson compile -C build

```