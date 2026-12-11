# embedded-practice

給人看：Embedded Linux / C 練習用的 Dev Container 環境（macOS + OrbStack + VS Code）。

**一句話：練習的程式碼，加上一台用完可以丟、隨時重建的 Ubuntu 開發機。**

容器裡的 `~/git/embedded-practice`（`/home/vscode/git/embedded-practice`）就是 Mac 上的 `~/git/embedded-practice`（bind mount），兩邊路徑一樣、是同一份檔案。

## 每天怎麼進來

- 終端機：開 Ghostty → 打 `practice`（自動開 OrbStack、啟動容器、進 tmux，新 pane 都在容器裡）
- VS Code：Mac 上打 `pcode`（打開連著容器的 VS Code）；之後容器 pane 裡 `code 檔名` 會開在這個視窗
- 要跑 Mac 上的東西（`git push`、`brew`、`docker ps`）：tmux 裡 `Prefix M`（浮動視窗）或 `Prefix C`（新 window）
- 快捷鍵忘了：Mac 上 `glow ~/git/dotfiles/CHEATSHEET.md`（容器裡沒裝 glow，路徑一樣是 `~/git/dotfiles/CHEATSHEET.md`）

## 內容

- `.devcontainer/Dockerfile`：base 是 Ubuntu 24.04 + gcc / gdb / cmake，另外 apt 裝 vim、fzf、ripgrep、universal-ctags、cscope、tig。**容器要裝新工具改這裡**，再 `practice-rebuild`（走 Docker 快取；Mac 的工具改 dotfiles 的 `Brewfile`）
- `.devcontainer/devcontainer.json`：掛載（練習 repo 和 dotfiles 都在 `~/git/`、bash 歷史和 gh 登入的 volume、Claude Code 資料）、環境變數、gh feature、VS Code 擴充套件
- 個人設定來自 [dotfiles](https://github.com/gjchang-dev/dotfiles)，從 Mac 的 `~/git/dotfiles` 掛進容器的同一個路徑 `~/git/dotfiles`
- bash 歷史記錄存在 Docker named volume，Rebuild 不會不見

## 使用方式

1. 新 Mac 照 dotfiles README 的「換新 Mac 時」做（這個 repo 要 clone 到 `~/git/embedded-practice`，dotfiles 到 `~/git/dotfiles`，兩個路徑都寫死）
2. 建容器：`devcontainer up --workspace-folder ~/git/embedded-practice`，之後用 `practice` 進來
3. 作品放在 `projects/<名稱>/`，每個都是獨立的 git repo（這個 repo 不追蹤 `projects/`）