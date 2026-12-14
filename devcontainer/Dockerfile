# 給人看：embedded-practice 容器的 image
# apt 套件裝在這裡，會變成 image 的一層：Docker 會快取，Rebuild 時只要這個檔沒改就不用重新下載
# 要加工具：改下面的 apt-get install 清單，再 practice-rebuild（只有這一層會重建）
FROM mcr.microsoft.com/devcontainers/cpp:ubuntu-24.04

# 1. fzf 的按鍵綁定檔裝在 /usr/share/doc，Ubuntu 的精簡 image 預設不裝 doc，先放行這個路徑
# 2. 裝工具（tig：終端機裡看 git 歷史）
# 3. 刪掉 apt 的套件索引，image 小一點（索引下次 apt-get update 會重抓）
RUN echo 'path-include=/usr/share/doc/fzf/*' > /etc/dpkg/dpkg.cfg.d/zz-fzf-docs \
 && apt-get update \
 && apt-get install -y --no-install-recommends vim fzf ripgrep universal-ctags cscope tig \
 && rm -rf /var/lib/apt/lists/*