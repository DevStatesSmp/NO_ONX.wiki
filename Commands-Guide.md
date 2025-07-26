# NO\_ONX Command Usage Guide

> **Usage:** `nnx <argument> <...>`
> *(You can also use `python noonx.py <argument> <...>`, but this is not recommended due to complexity)*

---

## 🗂️ 1. File Info Commands

* `--file_info <path>`

  * Display detailed file information.
  * Example: `nnx --file_info /path/to/file`

* `--file_hash <path> [algo]`

  * Compute file hash (`md5`, `sha1`, `sha256`). Default: `sha256`.
  * Example: `nnx --file_hash /path/to/file sha256`

* `--dir_info <path>`

  * Show directory content details.
  * Example: `nnx --dir_info /path/to/directory`

* `--symlink_info <path>`

  * Show symbolic link information.
  * Example: `nnx --symlink_info /path/to/symlink`

* `--extended_info <path>`

  * Extended file or directory info.
  * Example: `nnx --extended_info /path/to/item`

---

## 🔐 2. File Permission & Visibility

* `--check_permission <path>`

  * Analyze file/directory permissions.

* `--hidden_file_info <path>`

  * Scan and list hidden files.

* `--file_list <path>`

  * List files and directories in a path.

---

## 🛠️ 3. File Modification

* `--modify_file_permission <path> <permission>`

  * Change file permission (e.g., `755`).

* `--modify_file_content <path> <operation> <text> [<target_text>]`

  * `append`, `replace`, or `delete` content.

* `--modify_file_name <old_name> <new_name>`

  * Rename a file.

* `--modify_file_metadata <path> <metadata_type> <value>`

  * Change metadata (e.g., last modified timestamp).

* `--modify_file_line <path> <line> <operation> [new_line]`

  * Replace, delete, or insert a line.

* `--modify_file_symlink <target> <symlink> <operation>`

  * Create/delete symbolic link.

* `--modify_directory <path> <operation> <new_path>`

  * Rename or move directory.

* `--modify_directory_permissions <path> <permission>`

  * Change directory permission.

* `--modify_file_owner <path> <owner>` *(Linux only)*

  * Change file owner.

---

## 🔍 4. File Scanning

* `--scan_dir <path> [algo]`

  * Scan directory and hash files.

---

## 📖 5. File Reading

* `--readfile <type> <file>`

  * Read file as `text` or `binary`.

---

## 🆚 6. Compare

* `--compare --mode <type> <path1> <path2>`

  * Compare directories or files.

---

## 💾 7. Backup

* `--backup <option> <path(s)>`

  * Examples:

    * `--backup -backup_file`
    * `--backup -backup_restore_file`
    * `--backup -backup_dir`
    * `--backup -backup_restore_dir`
    * `--backup -backup_file_timestamp`
    * `--backup -backup_multiple_files <path1> <path2>`
    * `--backup -clean_old_backups`

---

## 🕵️ 8. Monitoring & Security

* `--detective --type <option> [path]`

  * Types:

    * `watcher`: File change monitor
    * `process_watcher`: Process monitor
    * `process`: Show active processes *(Admin recommended)*
    * `system_health`: System metrics
    * `activity`: User activity *(PowerShell, Admin)*
    * `security`: Security status *(PowerShell, Admin)*
    * `network`: Network status *(PowerShell, Admin)*

---

## 📦 9. Sandbox

* `--sandbox --profile <profile_name> --file [target_file]`

## ⚠️ Notes

* All commands are **case-insensitive**.
* Use `Tab` for path auto-completion.
* Be cautious with **modification/deletion** commands.
* Ensure paths and syntax are **valid**.

---

## 💡 Examples

```bash
nnx --modify_file_permission /file.txt 755
nnx --modify_file_name old.txt new.txt
nnx --readfile binary /image.png
```
