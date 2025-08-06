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
