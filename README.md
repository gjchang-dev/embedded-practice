# embedded-practice

給人看：Embedded Linux / C 練習用的 Dev Container 環境（macOS + OrbStack + VS Code）。

## 內容

- `.devcontainer/devcontainer.json`：Ubuntu 24.04 + gcc / gdb / cmake，另外裝 vim、fzf、ripgrep、universal-ctags、cscope
- 個人設定來自 [dotfiles](https://github.com/gjchang-dev/dotfiles)，從 Mac 的 `~/git/dotfiles` 掛進容器的 `/home/vscode/dotfiles`
- bash 歷史記錄存在 Docker named volume，Rebuild 不會不見

## 使用方式

1. clone 這個 repo，另外把 dotfiles clone 到 `~/git/dotfiles`（devcontainer.json 寫死從這個路徑掛載）
2. VS Code 打開這個資料夾 → `Dev Containers: Reopen in Container`
3. 作品放在 `projects/<名稱>/`，每個都是獨立的 git repo（這個 repo 不追蹤 `projects/`）