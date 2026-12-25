<div align="center">

<img src="docs/logo.svg" width="96" height="96" alt="file-watcher Logo" />

# file-watcher

<p align="center">
  <img src="docs/cover.png" alt="file-watcher cover" width="800" />
</p>

**ファイルの変更を監視し、書き込み完了を確認してからカスタムコマンドを自動実行する軽量 Go ファイルウォッチャー。**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/file-watcher?color=007aff&label=Release)](https://github.com/wangchaozhi/file-watcher/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/file-watcher?style=flat&color=f59e0b)](https://github.com/wangchaozhi/file-watcher/stargazers)

[简体中文](README.md) | [English](README.en.md) | **日本語**

[最新版をダウンロード](https://github.com/wangchaozhi/file-watcher/releases/latest)

</div>

---

`file-watcher` は Go と [fsnotify](https://github.com/fsnotify/fsnotify) で作られた軽量ファイル監視ツールです。`fileWatcher.json` に定義された対象ファイルの変更を検知し、ファイルの書き込みが安定したことを確認してから指定コマンドを自動実行します。

## 主な機能

- **JSON ベースの監視設定**：`fileWatcher.json` で複数の監視対象ファイルと実行コマンドを定義可能。
- **設定のホットリロード**：`fileWatcher.json` 自体の変更も監視し、設定の安定を確認した上でプロセスを止めずにウォッチャーを自動再起動。
- **ファイル安定性チェック**：ファイルサイズと更新日時が一定時間変化しないことを確認してから実行（遅延リトライ付き）するため、大容量ファイルの転送途中での誤発火を防止。
- **デバウンスと重複実行防止**：3 秒以内の連続した `Write` / `Create` / `Rename` イベントを間引き、同一ファイルに対するコマンドの同時実行を防止。

## 設定方法

実行ディレクトリに `fileWatcher.json` を配置します：

```json
[
    {
        "file": "test/kzwl-winxin-1.0-RELEASE.jar",
        "command": "ls"
    }
]
```

> **補足**：コマンドは `sh -c <command>` で実行されます（Linux / macOS 向け）。Windows で利用する場合は `main.go` 内の `runCommand` を `cmd /C` に変更してください。

## 使い方

Go で直接実行する場合：

```bash
go run main.go
```

または [Releases](https://github.com/wangchaozhi/file-watcher/releases) からビルド済みバイナリをダウンロードし、`fileWatcher.json` と同じディレクトリで実行してください。

## クロスコンパイル

PowerShell 環境での各プラットフォーム向けビルド例：

### Windows 64-bit (`amd64`)

```powershell
$env:GOOS = "windows"
$env:GOARCH = "amd64"
go build -o fiberweb-windows-amd64.exe
```

出力：`fiberweb-windows-amd64.exe`（64 ビット Windows 向け）

### Linux 64-bit (`amd64`)

```powershell
$env:GOOS = "linux"
$env:GOARCH = "amd64"
go build -o fiberweb-linux-amd64
```

出力：`fiberweb-linux-amd64`（64 ビット Linux 向け）

### macOS 64-bit (`amd64`)

```powershell
$env:GOOS = "darwin"
$env:GOARCH = "amd64"
go build -o fiberweb-darwin-amd64
```

出力：`fiberweb-darwin-amd64`（Intel macOS 向け）

### Linux ARM64 (`arm64`)

```powershell
$env:GOOS = "linux"
$env:GOARCH = "arm64"
go build -o fiberweb-linux-arm64
```

出力：`fiberweb-linux-arm64`（Raspberry Pi などの ARM64 Linux 向け）
