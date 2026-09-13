# 🚀 Using the Rot Engine

The **Rot Engine** scripts (`BITROT.sh` and `BITROT.bat`) are the primary control centers for the project. They act as wrappers for the specialized scripts located in the `./scripts/` directory.

---

## 🏁 Getting Started

**Linux / macOS:**
```bash
chmod +x BITROT.sh scripts/*.sh
./BITROT.sh
```

**Windows:**
Simply double-click `BITROT.bat` or run it via CMD:
```cmd
BITROT.bat
```

---

## 🧭 Two Ways to Use It

Running the scripts with no arguments drops you into the interactive menu — the friendliest way to play, edit, clean, and build.

Passing a command instead runs a single action non-interactively — ideal for scripting and CI.

- **[[Interactive Mode]]** — the ASCII menu (play, editor, clean, build)
- **[[Command Line Mode]]** — `shell`, `clean`, and `build` commands with per-platform flags
