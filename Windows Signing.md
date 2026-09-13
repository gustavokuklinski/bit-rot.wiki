# 🔑 Windows Signing and Certificates

Windows Defender often flags unsigned Python executables as "Trojan" or "Unknown Malware." To prevent this, Bit Rot binaries are digitally signed.

---

## 🛠️ Local Signing Requirements

To build and sign binaries locally on Windows, you must have the **Windows SDK** installed (specifically `signtool.exe`).

## ⚙️ How the Process Works

When you run `BITROT.bat build --windows` (which executes `./scripts/build.bat`), the engine performs these steps automatically:

1. **Certificate Generation**: It runs `python bitrot/tools/windows_certificate.py cert.pfx` to create a local self-signed certificate.
2. **Compilation**: Nuitka compiles the `.py` files into `.exe`.
3. **Binary Signing**: The engine locates `signtool.exe` (x64) and signs the binaries using the generated `.pfx` certificate and a secure password.

---

## 🔧 Manual Signing Command (Example)

```cmd
signtool sign /f cert.pfx /p "bitrot&Certificate@Windows912026" /tr http://timestamp.digicert.com /td sha256 /fd sha256 "build\bitrot.dist\bitrot.exe"
```

---

## ⚠️ Security Notes

- The example password above is a **local self-signed development certificate**, not a production secret.
- For public releases, signing keys and passwords are stored as **Repository Secrets** in GitHub Actions — see [[Cloud Builds]].
- Never commit a real `.pfx` file or its password to the repository.
