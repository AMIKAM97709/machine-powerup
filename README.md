#!/bin/bash
set -e

echo "🚀 Starting bootstrap for WSL2 smart dev machine..."

# Update and install packages
sudo apt update && sudo apt upgrade -y
sudo apt install -y build-essential git curl unzip pkg-config \
  cmake ninja-build clang llvm zstd make net-tools htop tmux \
  docker.io docker-compose-plugin python3-pip bat fzf zoxide ripgrep fd-find

# Docker BuildKit config
sudo mkdir -p /etc/docker
echo '{ "features": { "buildkit": true }, "data-root": "/var/lib/docker" }' | sudo tee /etc/docker/daemon.json
sudo service docker restart
sudo usermod -aG docker $USER

# Node.js, pnpm, turbo
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
sudo npm i -g pnpm@latest turbo

# Python tooling
pip install --upgrade pip pipx
pipx ensurepath
pipx install uv onnxruntime openvino-dev

# Rust tooling
curl https://sh.rustup.rs -sSf | sh -s -- -y
source $HOME/.cargo/env
cargo install sccache || true
echo 'export RUSTC_WRAPPER=$(which sccache)' >> ~/.bashrc

# Dev UX
echo 'eval "$(zoxide init bash)"' >> ~/.bashrc
echo 'alias ll="ls -la"' >> ~/.bashrc

# ZRAM and swap tuning
echo zram | sudo tee /etc/modules-load.d/zram.conf
echo 'options zram num_devices=1' | sudo tee /etc/modprobe.d/zram.conf
echo 'KERNEL=="zram0", ATTR{disksize}="4096M", RUN="/sbin/mkswap /dev/zram0", RUN+="/sbin/swapon -p 100 /dev/zram0"' | \
  sudo tee /etc/udev/rules.d/99-zram.rules
echo 'vm.swappiness=60' | sudo tee /etc/sysctl.d/99-swappiness.conf
sudo sysctl --system

# Netdata monitor
bash <(curl -Ss https://my-netdata.io/kickstart.sh) --dont-wait

echo "✅ Bootstrap complete — reboot WSL and get ready to build like never before!"
# machine-powerup
# 💻 machine-powerup

מנוע שדרוג וירטואלי ללפטופ רגיל — הפיכתו לתחנת כוח חכמה ויעילה למפתחים.  
המטרה: למקסם את המחשב הקיים (WSL2) באמצעות תצורה מתקדמת, קאשינג, והרצות מבוזרות.

---

## ⚙️ מה כולל התהליך?

- ✅ התקנת כלים לפיתוח מהיר: Docker, Rust, pnpm, TurboRepo, Python Pipx
- 🧠 תצורת WSL2 מתקדמת: הקצאת זיכרון, Swap, systemd ו־ZRAM
- 🛠️ שיפור ביצועים: קאש לכל שפה, BuildKit, sccache, Devcontainers
- 🔬 הרצות AI על CPU: OPENVINO, ONNX Runtime, llama.cpp
- 📊 ניטור בזמן אמת: Netdata, htop, tmux
- 🧰 סביבת פיתוח זריזה: CLI מותאם אישית, Prewarm יומי, סביבות מבודדות

---

## 🚀 הוראות התקנה

```bash
curl -sSL https://raw.githubusercontent.com/AMIKAM97709/machine-powerup/main/bootstrap.sh -o bootstrap.sh
chmod +x bootstrap.sh
./bootstrap.sh

bootstrap.sh
