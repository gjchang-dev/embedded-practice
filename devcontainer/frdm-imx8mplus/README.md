<!-- 給人看 -->
# frdm-imx8mplus：FRDM-IMX8MPLUS 的 Yocto 建置容器

> 一開始誤以為板子是 8MPLUSLPD4-PEVK（EVK），舊名叫 imx8mp-evk；2026-12-13 全部刪掉，改名 frdm-imx8mplus 重新來過。實際板子是 **FRDM-IMX8MPLUS**，MACHINE 是 `imx8mp-lpddr4-frdm`。

## 狀態

- **用途**：build NXP FRDM-IMX8MPLUS 的 Yocto image（MACHINE `imx8mp-lpddr4-frdm`，定義在 `sources/meta-imx/meta-imx-bsp/conf/machine/`）
- **BSP**：LF6.18.37_2.1.0（Yocto 6.0 Wrynose），manifest `imx-6.18.37-2.1.0.xml`
- **環境**：Ubuntu 24.04、arm64 原生（可切 amd64）、OrbStack 10 核 / 24 GiB
- **已完成**：容器設定檔（frdm-imx8mplus）
- **下一步**：建容器 → 抓 BSP → `build-frdm-arm64` → bitbake

## 檔案

| 檔案 | 給誰看 | 內容 |
|---|---|---|
| `Dockerfile` | Docker | image 裡裝什麼：Yocto host 套件、repo、locale、日常工具 |
| `devcontainer.json` | VS Code | 怎麼啟動：volume、掛載、環境變數（`MACHINE`、`DISTRO`）、擴充套件 |
| `local.conf.append` | bitbake | 接到 `conf/local.conf` 最後的資源與快取設定 |

> repo 根目錄的 `.devcontainer` 是指向 `devcontainer/` 的捷徑（symlink）。VS Code 只認 `.devcontainer`，不要刪。

```mermaid
flowchart LR
  A[Reopen in Container<br/>選 frdm-imx8mplus] --> B[repo init / sync]
  B --> C[imx-setup-release.sh<br/>-b build-arm64]
  C --> D[接 local.conf.append]
  D --> E[tmux 裡跑 bitbake]
```

## 步驟

1. VS Code 開 `embedded-practice` → **Dev Containers: Reopen in Container** → 選 **frdm-imx8mplus**
2. 確認環境：`repo version`（看第二行 launcher）、`locale | head -1` 是 `en_US.UTF-8`、`echo $MACHINE $DISTRO`
3. 確認 git 身分：`git config user.name; git config user.email`（**不要加 `--global`**）
4. 抓 BSP（Mac 先開 `caffeinate -i`）：
   ```bash
   mkdir -p ~/yocto/imx-6.18.37 && cd ~/yocto/imx-6.18.37
   repo init -u https://github.com/nxp-imx/imx-manifest -b imx-linux-wrynose -m imx-6.18.37-2.1.0.xml
   repo sync
   ```
5. 建 build 目錄（EULA 自己讀完再決定）：`source imx-setup-release.sh -b build-frdm-arm64`
   開始前先確認 `echo $MACHINE` 是 `imx8mp-lpddr4-frdm`
6. 接設定並確認：
   ```bash
   cat /home/vscode/git/embedded-practice/devcontainer/frdm-imx8mplus/local.conf.append >> conf/local.conf
   bitbake-getvar --value MACHINE     # imx8mp-lpddr4-frdm
   bitbake-getvar --value DL_DIR      # /home/vscode/yocto/downloads
   ```
7. 在 tmux 裡 build，計時並存 log：
   ```bash
   tmux new -s build
   mkdir -p ~/yocto/logs
   { time bitbake imx-image-core ; } 2>&1 | tee ~/yocto/logs/imx-image-core-$(date +%Y%m%d-%H%M).log
   ```
   離開 tmux 但不中斷：`Ctrl+b` 再按 `d`；接回去：`tmux attach -t build`

<details>
<summary>每個設定為什麼這樣選</summary>

- **Yocto 放 Docker volume（`~/yocto`）**：Mac 檔案系統不分大小寫，Yocto 直接 build 在 bind mount 上會出錯，也很慢
- **arm64 / amd64 切換**：改 `devcontainer.json` 的 `--platform` 一行再 Rebuild；兩種架構的 build 目錄要分開（`build-arm64` / `build-amd64`），downloads 和 sstate 可以共用
- **`BB_NUMBER_THREADS` × `PARALLEL_MAKE` 是相乘的**：預設都等於 CPU 數，最壞會同時跑 N×N 個 gcc，記憶體會爆
- **用 `BB_LOADFACTOR_MAX` 不用 `BB_PRESSURE_MAX_*`**：容器沒有 `/proc/pressure`
- **gh 登入**：跟原本的 embedded-practice 容器共用 `embedded-practice-gh` volume
</details>

## 踩過的坑

| 症狀 | 原因 | 怎麼做 |
|---|---|---|
| `git config --global user.name` 是空的 | 名字和信箱在 dotfiles 的 `gitconfig`，靠 include 引進；指定 `--global` 不會跟著 include 讀 | 用 `git config user.name` |
| `repo version` 顯示 `<repo not installed>` | 還沒 `repo init` 時本來就這樣，launcher 版本在第二行 | 不要接 `head -1` |
| `Reconnecting to bitbake server...` | Ctrl+C 後舊的 bitbake server 還在收尾 | 等它接上；卡很久用 `bitbake -m`，不要 `kill -9` |
| 沒有 `/proc/pressure/memory` | 容器裡沒有 PSI | 煞車改用 `BB_LOADFACTOR_MAX` |
| `sudo dmesg` 被拒絕 | 容器沒有讀 kernel log 的權限，sudo 也沒用 | 在 Mac 跑：`docker run --rm --privileged alpine dmesg \| grep -i -E "oom\|killed process"` |
| Mac 睡著 build 停住 | OrbStack `power.pause_in_sleep: true` | build 時在 Mac 跑 `caffeinate -i` |
| 用 `\| tee` 後沒有進度條 | 輸出不是直接接終端機，bitbake 改成一行一個 task | 正常 |
| build 中在別的 window 又跑 `imx-setup-release.sh -b` | ① 卡在 `Reconnecting to bitbake server`（server 一次只服務一個 client）② `conf/local.conf` 被重新產生，後面接的設定全部消失 | 已存在的 build 目錄只用 `source setup-environment build-frdm-arm64`；被蓋掉就重接 `local.conf.append` |
| 用 `imx8mp-lpddr4-evk` build FRDM 板 | 同一顆 SoC 但不同板子，DRAM / device tree / U-Boot 都不同 | 先用實際板子型號對照 MACHINE：`find sources -path "*conf/machine/*frdm*"` |
| 從 Mac `docker exec` 進來是 root、在 `/` | docker exec 用 image 預設值 | `docker exec -it -u vscode frdm-imx8mplus bash` |

## 自測

1. 為什麼 Dockerfile 和 devcontainer.json 要分兩個檔？
2. Yocto 為什麼不能直接 build 在 Mac 的資料夾上？
3. `BB_NUMBER_THREADS = 10`、`PARALLEL_MAKE = -j 10`，最壞同時幾個 gcc？
4. 為什麼 `local.conf` 後面加的 `DL_DIR` 會蓋掉 NXP 前面寫的？

<details>
<summary>答案</summary>

1. Dockerfile 決定 image 裡裝什麼（Docker 讀）；devcontainer.json 決定怎麼啟動、掛什麼、VS Code 怎麼接（VS Code 讀）
2. Mac 檔案系統預設不分大小寫，Yocto 需要區分大小寫；bind mount 也很慢
3. 10 × 10 = 100 個
4. bitbake 由上往下讀，後面的 `=` 蓋掉前面的；NXP 寫的是 `?=`（沒人設才用的預設值）
</details>
