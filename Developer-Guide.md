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

> Make sure you had installed `PyInstaller` before and `noonx_shell.spec`, `nnx_cli.spec` is not deleted
1.
```bashrc
pyinstaller --onefile --icon=...\NO_ONX\noonx.ico --add-data "src\config\SETTING.json;src\config" --add-data "src\config\FEATURE.json;src\config" --add-data "src\plugins;src\plugins"  src\noonx_shell.py
```
2.
```bashrc
pyinstaller --onefile --icon=D:\noonx\noonx.ico --add-data "src\config\SETTING.json;src\config" --add-data "src\config\FEATURE.json;src\config" --add-data "src\plugins;src\plugins" src\nnx_cli.py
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


### ✳️ Plugin Structure
All plugins must follow this folder structure:<br>
`your_plugin_folder/`<br>
`├── your_plugin.py`<br>
`└── plugin.json  ← REQUIRED`<br>

plugin.json example:
```json
{
    "id": "compare_mod", // Your plugin ID
    "name": "Compare Mod", // Your plugin name
    "version": "1.1", // Your plugin version
    "description": "A modded version of Compare command", // Your plugin description
    "author": "DevStatesSmp", // Your name
    "url": "https://github.com/DevStatesSmp/NNX-Plugin-Store/raw/main/plugins/compare_mod.rar" // Not necessary
}
```
### Making new commands
1. Go to the `plugin/` folder.
2. Create a new file, Ex: `template.py`.
3. Write the plugin function like this:

```python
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
╭─[NNX :: NO_ONX v0.3.2 Beta]──[Github ver.]
╰─[DevStatesSmp@DEVSTATESSMP]⟶ $ nnx --plugin template

[CORE] Loaded: init (Required)
[CORE] Loaded: plugins_manager (Required)

[PLUGIN] Loaded: template

[PLUGINS] Available Plugins:
- Template (v1.0)

Do you want to use 'template'? (y/N):
[!] [Error when running comand: Template: True, File not found.
╭─[NNX :: NO_ONX v0.3.2 Beta]──[Github ver.]
╰─[DevStatesSmp@DEVSTATESSMP]⟶ $ |
```


Or run it via terminal:

```bash
python noonx.py --plugin template # Faster way
```
