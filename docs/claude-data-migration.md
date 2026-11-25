# 把 Claude Code 資料搬到 Mac 上

> 目的：Rebuild Dev Container 時，Claude Code 的對話紀錄、記憶、設定不會消失。
> 預覽方式：開這個檔案按 `Cmd+Shift+V`（需要 `bierner.markdown-mermaid`，devcontainer.json 已設定自動安裝）。

## 圖一：資料放在哪裡（設定前後對照）

```mermaid
flowchart LR
    subgraph BEFORE["設定前：資料在容器裡"]
        C1["容器<br/>~/.claude<br/>~/.claude.json"]
        X["Rebuild"]
        C1 -->|會被刪掉| X
    end

    subgraph AFTER["設定後：資料在 Mac 上"]
        M["Mac<br/>~/.claude-devcontainer/<br/>embedded-practice"]
        C2["容器<br/>~/.claude"]
        M <-->|掛進去，同一份檔案| C2
        TM["Time Machine 備份"]
        M --> TM
    end
```

devcontainer.json 裡負責這件事的兩項設定：

- `mounts`：把 Mac 的 `~/.claude-devcontainer/embedded-practice` 掛到容器的 `/home/vscode/.claude`
- `containerEnv.CLAUDE_CONFIG_DIR`：讓 `.claude.json` 也放進 `~/.claude`，整包都在 Mac 上

## 圖二：第一次搬家的步驟

```mermaid
flowchart TD
    S1["1. 關掉 Claude Code 面板<br/>（避免紀錄還在寫入）"]
    S2["2. 在【Mac】終端機<br/>docker cp 把容器裡的資料<br/>直接複製到 Mac"]
    S3["3. VS Code 按 Rebuild"]
    S4{"4. 打開 Claude Code<br/>看得到舊對話？"}
    OK["完成 🎉<br/>再跑一次 gh auth login"]
    FIX["資料還在 Mac 資料夾裡<br/>叫 Claude 幫忙查"]

    S1 --> S2 --> S3 --> S4
    S4 -->|是| OK
    S4 -->|否| FIX
```

## 圖三：為什麼要在 Mac 這邊執行

```mermaid
flowchart LR
    C["容器<br/>~/.claude"]
    M["Mac<br/>~/.claude-devcontainer/<br/>embedded-practice"]

    M -->|"docker cp：Mac 伸手進容器拿"| C
    C -.->|"✗ 容器看不到這個 Mac 路徑"| M
```

容器只看得到掛進來的 Mac 資料夾，碰不到 `~/.claude-devcontainer`。反過來，Mac 可以用 `docker cp` 直接從容器（名字就叫 `embedded-practice`）拿檔案。

## 指令

**第 2 步（Mac 終端機；tmux 裡按 `Ctrl+a` 再按 `Shift+M` 開 Mac 的 shell）**

Mac 上還沒有這個資料夾時：

```bash
mkdir -p ~/.claude-devcontainer
docker cp embedded-practice:/home/vscode/.claude ~/.claude-devcontainer/embedded-practice
docker cp embedded-practice:/home/vscode/.claude.json ~/.claude-devcontainer/embedded-practice/.claude.json
ls -A ~/.claude-devcontainer/embedded-practice
```

資料夾已經存在、要補複製時，來源結尾要加 `/.`，否則會在裡面多一層 `.claude`：

```bash
docker cp embedded-practice:/home/vscode/.claude/. ~/.claude-devcontainer/embedded-practice/
```

**第 4 步確認**

- Claude Code 面板看得到舊對話
- `mount | grep .claude` 看得到 `mac on /home/vscode/.claude`
- 家目錄沒有 `~/.claude.json` 是正常的，它在 `~/.claude/.claude.json`
- 跑一次 `gh auth login`（gh 的登入沒有一起搬）

## 注意

- Mac 上的 `~/.claude-devcontainer/embedded-practice` 一定要存在，否則容器起不來。
- 裡面有 `.credentials.json`（Claude Code 的登入憑證），不要放進任何 git repo。
- Mac 的 zsh 預設不把 `#` 當註解，指令後面別接 `# 說明`。
