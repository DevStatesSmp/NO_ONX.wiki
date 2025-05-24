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
    icon=['...\\NO_ONX\\noonx.ico'], # Change into your NO_ONX icon path
)
```

---

## 🧩 Plugin Development Guide

1. Go to the `plugin/` folder.
2. Create a new file, Ex: `my_plugin.py`.
3. Write the plugin function like this:

```python
def execute(args=None): # execute function is required
    print("Example command")
```

4. Run it via terminal:

```bash
nnx --plugin my_plugin.py
```
