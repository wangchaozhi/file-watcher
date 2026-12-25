<div align="center">

<img src="docs/logo.svg" width="96" height="96" alt="file-watcher Logo" />

# file-watcher

<p align="center">
  <img src="docs/cover.png" alt="file-watcher cover" width="800" />
</p>

**轻量级 Go 文件看门狗 — 监听目标文件变化，等待写入稳定后自动执行自定义命令。**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/file-watcher?color=007aff&label=Release)](https://github.com/wangchaozhi/file-watcher/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/file-watcher?style=flat&color=f59e0b)](https://github.com/wangchaozhi/file-watcher/stargazers)

**简体中文** | [English](README.en.md) | [日本語](README.ja.md)

[下载最新版](https://github.com/wangchaozhi/file-watcher/releases/latest)

</div>

---

`file-watcher` 是一个基于 Go 和 [fsnotify](https://github.com/fsnotify/fsnotify) 的轻量级文件监听工具。通过 `fileWatcher.json` 配置需要监听的文件与命令，在检测到文件变更并确认写入稳定后自动执行对应操作。

## 功能特性

- **JSON 规则配置**：在 `fileWatcher.json` 中声明多个待监听文件及触发命令。
- **配置热重载**：自动监听 `fileWatcher.json` 自身变化，校验配置稳定后自动重启文件监听器，无需手动重启进程。
- **文件稳定性检测**：通过持续检查文件大小与修改时间确认写入完成（支持延迟与多次重试），避免大文件上传或构建未完成时误触发。
- **事件防抖与并发控制**：对 3 秒内的重复 `Write` / `Create` / `Rename` 事件进行防抖过滤，并防止同一文件并发重复执行命令。

## 配置方式

在程序运行目录下编辑 `fileWatcher.json`：

```json
[
    {
        "file": "test/kzwl-winxin-1.0-RELEASE.jar",
        "command": "ls"
    }
]
```

> **说明**：命令默认通过 `sh -c <command>` 执行（适用于 Linux / macOS）。如需在 Windows 下使用，可将 `main.go` 中 `runCommand` 改为 `cmd /C`。

## 运行方式

直接通过 Go 运行：

```bash
go run main.go
```

或从 [Releases](https://github.com/wangchaozhi/file-watcher/releases) 下载编译好的二进制文件，在包含 `fileWatcher.json` 的目录中运行。

## 交叉编译

以下为 PowerShell 环境下的各平台编译命令：

### 编译到 Windows 64 位 (`amd64`)

```powershell
$env:GOOS = "windows"
$env:GOARCH = "amd64"
go build -o fiberweb-windows-amd64.exe
```

输出文件：`fiberweb-windows-amd64.exe`，可以在 64 位 Windows 系统上运行。

### 编译到 Linux 64 位 (`amd64`)

```powershell
$env:GOOS = "linux"
$env:GOARCH = "amd64"
go build -o fiberweb-linux-amd64
```

输出文件：`fiberweb-linux-amd64`，适用于 64 位 Linux 系统。

### 编译到 macOS 64 位 (`amd64`)

```powershell
$env:GOOS = "darwin"
$env:GOARCH = "amd64"
go build -o fiberweb-darwin-amd64
```

输出文件：`fiberweb-darwin-amd64`，适用于 Intel 架构的 macOS。

### 编译到 Linux ARM64 (`arm64`)

```powershell
$env:GOOS = "linux"
$env:GOARCH = "arm64"
go build -o fiberweb-linux-arm64
```

输出文件：`fiberweb-linux-arm64`，适用于 ARM64 架构的 Linux（如 Raspberry Pi）。
