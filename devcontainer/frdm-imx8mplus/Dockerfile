# 給人看：FRDM-IMX8MPLUS（i.MX 8M Plus FRDM 板）Yocto 建置環境的 image
# 對齊 NXP BSP LF6.18.37_2.1.0（Yocto 6.0 Wrynose）；NXP 要求 host 至少 Ubuntu 22.04，這裡用 24.04
# 架構（arm64 / amd64）不在這裡決定，由 devcontainer.json 的 --platform 決定，同一份 Dockerfile 兩種都能建
# base 跟 embedded-practice 同一家（devcontainers），內建非 root 的 vscode user + sudo；bitbake 不准用 root 跑
FROM mcr.microsoft.com/devcontainers/base:ubuntu-24.04

# 1. Yocto 要求的 host 套件（第一、二行）＋ NXP 指南額外列的（第三行）
#    liblz4-tool 在 24.04 已改名 lz4；gcc-multilib 不裝（arm64 沒有這個套件，Yocto 也用不到）
# 2. 跟 embedded-practice 同一套日常工具（vim、fzf、ripgrep、universal-ctags、cscope、tig），再加 tmux：
#    長時間 bitbake 放在 tmux 裡跑，VS Code 關掉或斷線也不會中斷，之後 tmux attach 接回去
# 3. 刪掉 apt 的套件索引，image 小一點
RUN echo 'path-include=/usr/share/doc/fzf/*' > /etc/dpkg/dpkg.cfg.d/zz-fzf-docs \
 && apt-get update \
 && apt-get install -y --no-install-recommends \
      build-essential chrpath cpio debianutils diffstat file gawk gcc git iputils-ping libacl1 lz4 locales \
      python3 python3-git python3-jinja2 python3-pexpect python3-pip python3-subunit socat texinfo unzip wget xz-utils zstd \
      efitools curl rsync bc git-lfs libssl-dev \
      vim fzf ripgrep universal-ctags cscope tig tmux \
 && rm -rf /var/lib/apt/lists/*

# bitbake 的檢查要求 UTF-8 語系；產生 en_US.UTF-8（跟 NXP imx-docker 一樣）
RUN locale-gen en_US.UTF-8

# repo：NXP 用它一次抓下所有 Yocto layer（imx-manifest）；Ubuntu apt 的版本太舊，照 NXP 的做法直接抓 Google 的
RUN curl -fsSL https://storage.googleapis.com/git-repo-downloads/repo -o /usr/local/bin/repo \
 && chmod a+rx /usr/local/bin/repo
