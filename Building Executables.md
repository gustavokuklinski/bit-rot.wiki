# 📦 Building Executables

We use [Nuitka](https://nuitka.net/) to compile Python code into machine-code executables for maximum performance.

---

## ⚡ Automatic Build (Recommended)

The easiest way to build is using the Rot Engine wrappers. These scripts handle dependencies, icons, and signing automatically.

- **Windows**: `BITROT.bat build --windows` (triggers `./scripts/build.bat`)
- **macOS**: `./BITROT.sh build --macos` (triggers `./scripts/build.sh`)
- **Linux (Standalone)**: `./BITROT.sh build --linux` (triggers `./scripts/build.sh`)

> Need a portable Linux binary? See **[[Linux AppImage]]**.
> Building on Windows? Read **[[Windows Signing]]** first — unsigned binaries get flagged by Defender.

---

## 🛠️ Manual Build (Raw Commands)

If you prefer to run the compilation manually or customize the build flags, use the following commands. Ensure you have `nuitka` installed via pip.

### 🐧 Linux

```bash
# Build the game as a standalone directory
nuitka --standalone --include-data-dir=./bitrot/data.rot=data.rot --output-dir=./build ./bitrot/bitrot.py

# Build the editor as a standalone directory
nuitka --standalone --include-data-dir=./bitrot/data.rot=data.rot --output-dir=./build ./bitrot/editor.py
```

### 🪟 Windows

```bash
# Build the game with a custom icon and no console window
nuitka --standalone --windows-console-mode=disable --windows-icon-from-ico=./bitrot/data.rot/icons/favicon.ico --output-dir=./build ./bitrot/bitrot.py

# Build the editor with a custom icon and no console window
nuitka --standalone --windows-console-mode=disable --windows-icon-from-ico=./bitrot/data.rot/icons/favicon.ico --output-dir=./build ./bitrot/editor.py
```

### 🍎 macOS

```bash
# Build the game as an application bundle
nuitka --standalone --macos-create-app-bundle --macos-app-icon=./bitrot/data.rot/icons/favicon.icns --output-dir=./build ./bitrot/bitrot.py

# Build the editor as an application bundle
nuitka --standalone --macos-create-app-bundle --macos-app-icon=./bitrot/data.rot/icons/favicon.icns --output-dir=./build ./bitrot/editor.py
```

---

*This process will create a `build/` directory containing the standalone executable and all required dependencies.*

---

## ☁️ No Local Toolchain?

You don't need Nuitka or the Windows SDK installed locally. See **[[Cloud Builds]]** to compile on GitHub Actions instead.