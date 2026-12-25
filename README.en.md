<div align="center">

<img src="docs/logo.svg" width="96" height="96" alt="file-watcher Logo" />

# file-watcher

<p align="center">
  <img src="docs/cover.png" alt="file-watcher cover" width="800" />
</p>

**A lightweight Go file watchdog that monitors target files for changes and runs custom shell commands automatically.**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/file-watcher?color=007aff&label=Release)](https://github.com/wangchaozhi/file-watcher/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/file-watcher?style=flat&color=f59e0b)](https://github.com/wangchaozhi/file-watcher/stargazers)

[简体中文](README.md) | **English** | [日本語](README.ja.md)

[Download Latest](https://github.com/wangchaozhi/file-watcher/releases/latest)

</div>

---

`file-watcher` is a lightweight Go file monitoring utility built on [fsnotify](https://github.com/fsnotify/fsnotify). It watches files configured in `fileWatcher.json`, waits until file writes settle, and automatically executes the associated shell command.

## Features

- **JSON-Based Watch Rules**: Configure multiple target files and their trigger commands in `fileWatcher.json`.
- **Hot-Reloading Configuration**: Automatically detects updates to `fileWatcher.json`, validates the file, and restarts the watcher without stopping the process.
- **File Stability Detection**: Verifies that file size and modification time remain unchanged before triggering commands (with automatic retries), preventing premature execution during large uploads or builds.
- **Event Debouncing & Concurrency Control**: Deduplicates rapid `Write` / `Create` / `Rename` events within a 3-second window and avoids overlapping runs for the same file.

## Configuration

Create or edit `fileWatcher.json` in the working directory:

```json
[
    {
        "file": "test/kzwl-winxin-1.0-RELEASE.jar",
        "command": "ls"
    }
]
```

> **Note**: Commands are executed via `sh -c <command>` (Linux / macOS). On Windows, adjust `runCommand` in `main.go` to use `cmd /C` if needed.

## Usage

Run directly with Go:

```bash
go run main.go
```

Or download a prebuilt binary from [Releases](https://github.com/wangchaozhi/file-watcher/releases) and run it in the directory containing `fileWatcher.json`.

## Cross-Compilation

PowerShell examples for building binaries for different platforms:

### Windows 64-bit (`amd64`)

```powershell
$env:GOOS = "windows"
$env:GOARCH = "amd64"
go build -o fiberweb-windows-amd64.exe
```

Output: `fiberweb-windows-amd64.exe` (64-bit Windows).

### Linux 64-bit (`amd64`)

```powershell
$env:GOOS = "linux"
$env:GOARCH = "amd64"
go build -o fiberweb-linux-amd64
```

Output: `fiberweb-linux-amd64` (64-bit Linux).

### macOS 64-bit (`amd64`)

```powershell
$env:GOOS = "darwin"
$env:GOARCH = "amd64"
go build -o fiberweb-darwin-amd64
```

Output: `fiberweb-darwin-amd64` (Intel macOS).

### Linux ARM64 (`arm64`)

```powershell
$env:GOOS = "linux"
$env:GOARCH = "arm64"
go build -o fiberweb-linux-arm64
```

Output: `fiberweb-linux-arm64` (ARM64 Linux such as Raspberry Pi).
