# ☁️ Cloud Builds

If you don't have the Windows SDK or Nuitka installed locally, you can use our **GitHub Actions Pipeline** to build the project in the cloud.

---

## 🚀 How to Trigger a Build

1. Go to the **Actions** tab in this GitHub repository.
2. Select the **"Build Project"** workflow from the left sidebar.
3. Click the **"Run workflow"** dropdown.
4. Select your target platform (Windows, Linux, or macOS).
5. Click **Run workflow**.

---

## 📊 Build Status

| Linux | AppImage | MacOS | Windows |
| :--- | :--- | :--- | :--- |
| <a href="https://github.com/gustavokuklinski/bit-rot/actions/workflows/bitrot-linux.yml"><img src="https://img.shields.io/github/actions/workflow/status/gustavokuklinski/bit-rot/bitrot-linux.yml?branch=main&style=flat-square&label=Linux" alt="GH Action" /></a> | <a href="https://github.com/gustavokuklinski/bit-rot/actions/workflows/bitrot-linux-appimage.yml"><img src="https://img.shields.io/github/actions/workflow/status/gustavokuklinski/bit-rot/bitrot-linux-appimage.yml?branch=main&style=flat-square&label=Linux" alt="GH Action" /></a> | <a href="https://github.com/gustavokuklinski/bit-rot/actions/workflows/bitrot-macos.yml"><img src="https://img.shields.io/github/actions/workflow/status/gustavokuklinski/bit-rot/bitrot-macos.yml?branch=main&style=flat-square&label=MacOS" alt="GH Action" /></a> | <a href="https://github.com/gustavokuklinski/bit-rot/actions/workflows/bitrot-windows.yml"><img src="https://img.shields.io/github/actions/workflow/status/gustavokuklinski/bit-rot/bitrot-windows.yml?branch=main&style=flat-square&label=Windows" alt="GH Action" /></a> |

---

## 📦 Downloading the Build

Once the process is complete, GitHub will upload the compiled binaries as **Artifacts**. You can find them at the bottom of the specific Action run summary.

> **Note for Maintainers:** The GitHub Action uses **Repository Secrets** to store the certificate password and signing keys, ensuring that the public releases are signed without exposing sensitive passwords in the code. See [[Windows Signing]] for local signing details.
