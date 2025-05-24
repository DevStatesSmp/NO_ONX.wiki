✅ **Developer Guide**  
This guide is for **developers** who want to contribute to or modify NO_ONX. Pull requests and bug reports are welcome via our [Telegram group](https://t.me/+-hUpHRhvj9wyYmE1).

## 📦 Install NO_ONX

> Make sure that you have installed Python and Git

Use git clone:

```bash
git clone https://github.com/DevStatesSmp/NO_ONX
```

Go to folder containing NO_ONX file and use this command:

```bash
pip install -r requirements.txt
```

---

## 🛠️ HOW TO BUILD

> Make sure you had installed `PyInstaller` before and `noonx_shell.spec` is not deleted

```bashrc
pyinstaller --onefile --hidden-import=encodings --icon=...\NO_ONX\noonx.ico src\noonx_shell.py
```

If `noonx_shell.spec` not exists or got deleted then make another one with this code: (named it noonx_shell.spec)
```bashrc
# -*- mode: python ; coding: utf-8 -*-


a = Analysis(
    ['src\\noonx_shell.py'],
    pathex=[],
    binaries=[],
    datas=[],
    hiddenimports=['encodings'],
    hookspath=[],
    hooksconfig={},
    runtime_hooks=[],
    excludes=[],
    noarchive=False,
    optimize=0,
)
pyz = PYZ(a.pure)

exe = EXE(
    pyz,
    a.scripts,
    a.binaries,
    a.datas,
    [],
    name='noonx_shell',
    debug=False,
    bootloader_ignore_signals=False,
    strip=False,
    upx=True,
    upx_exclude=[],
    runtime_tmpdir=None,
    console=True,
    disable_windowed_traceback=False,
    argv_emulation=False,
    target_arch=None,
    codesign_identity=None,
    entitlements_file=None,
    icon=['path\\to\\noonx.ico'], # Change this into to your icon path
)
```

---

## 🧩 Plugin Development Guide
### handle_error() Function
Usage: `handle_error(content_type, value, reason, to_stderr=True, exit_code=1)`

<!--StartFragment--><html><head></head><body>
Parameter | Type | Description
-- | -- | --
content_type | ErrorContent | Type of error (e.g. `READFILE_ERROR`, `WHEN_RUNNING_ERROR`)
value | str / Any | Value or context related to the error (e.g. a file path, command string)
reason | ErrorReason | Specific reason (e.g. `FILE_NOT_FOUND`, `PERMISSION_DENIED`)
to_stderr | bool (optional) | If True, prints error to stderr; otherwise to stdout (Default: `True`)
exit_code | int / None | Program exit code. `1` for error exit, `None` to continue execution

### Making new commands
1. Go to the `plugin/` folder.
2. Create a new file, Ex: `template.py`.
3. Write the plugin function like this:

```python
import os
import sys
sys.path.append(os.path.join(os.path.dirname(__file__), "..", "..", "utils"))
from src.utils.getError import handle_error, ErrorContent, ErrorReason

def execute(args=None): # execute function is required
    template = True
    if template:
        handle_error(ErrorContent.WHEN_RUNNING_ERROR, f"Template: {template}", ErrorReason.FILE_NOT_FOUND, to_stderr=True, exit_code=1)
        # Result: [!] Error when running comand: Template: True, File not found.
    else:
        print("Template command executed.")
```

Result:
```bashrc
┌──(username㉿HOSTNAME)-(NO_ONX v0.3.1 Beta)
└─$ nnx --plugin template
[PLUGIN] Loaded: init (Required)
[PLUGIN] Loaded: template
Do you want to use 'template'? (y/N): y
[!] Error when running comand: Template: True, File not found.

┌──(username㉿HOSTNAME)-(NO_ONX v0.3.1 Beta)
└─$ |
```


Or run it via terminal:

```bash
python noonx.py --plugin template.py # Faster way
```
