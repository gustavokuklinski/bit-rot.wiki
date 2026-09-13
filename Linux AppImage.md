# 🐧 Generating a Linux AppImage

For a truly portable "single-file" experience on Linux, you can build an **AppImage**. This packages the standalone build into a read-only filesystem that runs on most distributions.

---

## 1. Install `appimagetool`

```bash
wget https://github.com/AppImage/AppImageKit/releases/download/continuous/appimagetool-x86_64.AppImage -O appimagetool
chmod +x appimagetool
sudo mv appimagetool /usr/local/bin/
```

## 2. Build the AppImage

```bash
./BITROT.sh build --appimage
```

*This will create a `.AppImage` file in the project root that can be shared and executed immediately.*

---

## 🩺 AppImage Troubleshooting

AppImage requires **fuse2** to run the final file.

```bash
sudo apt install libfuse2   # Ubuntu/Debian based
sudo pacman -S fuse2        # Arch based
```

**Still won't launch?** Make the file executable first:

```bash
chmod +x BitRot-*.AppImage
./BitRot-*.AppImage
```

More fixes in **[[Troubleshooting]]**.

---

## 🔗 See Also

- [[Building Executables]] — all build targets and manual Nuitka commands
- [[Cloud Builds]] — there's a dedicated AppImage workflow in CI