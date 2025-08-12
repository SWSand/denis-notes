# 📘 Linux 101 Study Notes

---

## 🧠 Mental Model of Commands

| Component  | Description                           | Example                    |
|------------|---------------------------------------|----------------------------|
| Command    | What to do                            | `ls`                       |
| Options    | How to do it                          | `-l`, `-r`                 |
| Arguments  | What to do it to                      | `myfile.txt`, `src/`      |
| Full combo | Command + Option + Argument           | `cp -r src/ dest/`         |

---

## 🔍 Discovering Commands & Getting Help

- `apropos "keyword"`: Search command list by keyword.
- `help`: General help on built-in commands.
- `man <command>`: Full manual for the command.
- `command --help`: Quick usage options.
- `info <command>`: Hyperlinked, in-depth help (Linux only).

---

## ⌨️ Useful Shortcuts

| Shortcut        | Description                     |
|-----------------|---------------------------------|
| `Ctrl+C`        | Cancel current task             |
| `Tab Tab`       | Autocomplete + show possibilities |
| `↑ / ↓` arrows  | Navigate command history        |
| `Ctrl+R`        | Reverse search through history  |

---

## 🧾 Command History

```bash
history            # View all commands
history | tail -5  # Last 5 commands
!!                 # Run last command
!ls                # Run last command starting with "ls"
!123               # Run command #123
```

---

## 🧭 How the Shell Executes Commands

- `$PATH`: List of directories searched for commands.
- `which <command>`: Show full path of the command.
- `./command`: Run program in current directory (bypasses PATH).
- If a command isn’t found: the shell searched all PATH directories and failed.

---

## 🔓 File Permissions

| Symbol | Meaning     |
|--------|-------------|
| `r`    | Read        |
| `w`    | Write       |
| `x`    | Execute     |

### User Categories:
- **Owner**, **Group**, **Others**

### Common Usage:
```bash
ls -la             # View file permissions
chmod +x script.sh # Make script executable
chmod 644 file.txt # Owner rw-, others r--
chmod 755 folder/  # Owner rwx, others r-x
```

---

## 🗃️ Linux File Types & Philosophy

> **“Everything is a file”**: regular files, directories, devices, processes, system info, etc.

### Examples:
```bash
cat /proc/cpuinfo     # CPU info (as file)
cat /sys/.../capacity # Battery info (if available)
ls /dev/              # Hardware devices as files
```

> **Why it's powerful**: Consistency, Composability, Discoverability, Scriptability.

---

## 📤 Standard Streams

| Stream | Description         | Example                      |
|--------|---------------------|------------------------------|
| stdin  | Standard Input      | `cat < file.txt`             |
| stdout | Standard Output     | `echo "hi" > file.txt`       |
| stderr | Error Output        | `cat fake 2> error.txt`      |

---

## 🔗 Piping and Text Processing

```bash
echo "a b c" | tr ' ' '\n'      # Split into lines
echo ... | sort | uniq | head  # Combine filters
ps aux | grep bash | wc -l     # Count bash processes
```

---

## 🧩 Unix Philosophy Principles

### 1. **Do One Thing and Do It Well**
- Tools: `ls`, `grep`, `wc`, `sort`, `uniq`, `head`, `tail`
- Example:
  ```bash
  cat file | tr ' ' '\n' | sort | uniq -c | sort -nr | head -10
  ```

### 2. **No News is Good News**
- Commands succeed silently
- Add `-v` (verbose) for confirmation

### 3. **Case Sensitivity Matters**
- `file.txt`, `File.txt`, and `FILE.txt` are different
- Commands & variables are case-sensitive
  ```bash
  echo $PATH    # works
  echo $path    # likely blank
  ```

### 4. **Permissions Control Everything**
- All files and directories have permission bits
- Incorrect permissions → command failure

---

## 📘 Interpreting `man` Pages

### Linux Convention:
```text
cp [OPTION]... SOURCE DEST
```

- `[OPTION]...`: Optional flags
- `SOURCE`, `DEST`: Required arguments
- `...`: Repeatable (e.g., multiple sources)

### macOS Convention:
```text
cp [-R [-H | -L | -P]] source_file target_file
```

- `[]`: Optional
- `|`: Choose one
- `...`: Repeat

---

## 🔧 Commands Cheat Sheet

| Command                    | Description                                 |
|----------------------------|---------------------------------------------|
| `stat file.txt`           | Show file metadata                          |
| `df -h /`                 | Disk space in human-readable format         |
| `find . -name "D*"`       | Find files starting with “D”                |
| `chmod +x script.sh`      | Add execute permission                      |
| `cp -r src/ dest/`        | Recursive copy of directories               |
| `ls -l myfile.txt`        | List file with details                      |
| `echo $PATH`              | Show PATH variable                          |