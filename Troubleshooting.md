```

---

## 14. `Troubleshooting`

```markdown
# ❓ Troubleshooting

Common issues and how to fix them.

---

## 🐧 AppImage won't run

AppImage requires **fuse2** on the host system.

```bash
sudo apt install libfuse2   # Ubuntu/Debian based
sudo pacman -S fuse2        # Arch based
```

Also confirm the file is executable:

```bash
chmod +x BitRot-*.AppImage
```

See [[Linux AppImage]] for the full build and run guide.

---

## 🪟 Windows Defender flags the game as a virus

Windows Defender often flags unsigned Python executables as "Trojan" or "Unknown Malware." This is a **false positive** caused by the PyInstaller/Nuitka packaging pattern, not actual malware.

**Fixes:**
- Download official signed binaries from [Releases](https://github.com/gustavokuklinski/bit-rot/releases) instead of building your own.
- If you built it yourself, sign it — see [[Windows Signing]].

---

## 🎮 My controller isn't working

1. Make sure the controller is connected **before** launching the game.
2. Check whether your action is marked ✅ in the Joystick Compatible column of [[Controls and Keybinds]] — some actions are keyboard-only.
3. Rebind manually by editing `data.rot/save/config/keybinds.xml`.

---

## 💾 My save / keybinds disappeared

Running `clean --full` (or the **Clean Project** option in [[Interactive Mode]]) can reset the `data.rot` directory, which holds your saves and `keybinds.xml`.

**Prevention:** back up `data.rot/save/` before cleaning. See [[Command Line Mode]] for the exact commands.

---

## 🐍 `python3.11` not found

Bit Rot targets Python 3.11 specifically. Check what you have installed:

```bash
python3 --version
```

If it's older or newer, install 3.11 and recreate your virtual environment per [[Manual Installation]].

---

## 🔨 Build fails with "nuitka: command not found"

Nuitka must be installed **inside the active virtual environment**:

```bash
source .venv/bin/activate
pip install nuitka
```

Or skip the local toolchain entirely and use [[Cloud Builds]].

---

## 📬 Still stuck?

Open an issue or ask in Discord — see [[Contact]].