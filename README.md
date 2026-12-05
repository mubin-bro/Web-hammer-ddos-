# 🔨 WEB HAMMER v8.0
**DEV BY MUBIN BRO**

---

## 📌 What is this?
Multi-mode HTTP/TCP stress testing tool.
6 attack modes running simultaneously — infinite loop, no time limit.

---

## ⚡ Features

| Mode | Description |
|---|---|
| TCP RAW | 65KB chunk burst — raw socket flood |
| HTTP FLOOD | GET+POST keep-alive pump, 11 spoofed IP headers |
| HTTPS FLOOD | TLS handshake CPU burn — GET/POST/PUT/PATCH |
| SLOWLORIS | 1000 socket drain per thread — starves server slots |
| RUDY | 999MB POST drip — 1 byte/20s — holds POST handlers |
| ASYNC | 5000 asyncio coroutines — no GIL limit |

---

## 📱 Termux Setup (Android)

### Step 1 — Update Termux
```bash
pkg update && pkg upgrade -y

pkg install python -y
pkg install git -y
git clone https://github.com/YOURUSERNAME/web-hammer.git
cd web-hammer
python web_hammer.py <host> <port> <threads>
python web_hammer.py 192.168.1.1 80 100


📋 Commands Summary
# Termux install
pkg update && pkg upgrade -y
pkg install python git -y
git clone https://github.com/YOURUSERNAME/web-hammer.git
cd web-hammer

# Run
python web_hammer.py <host> <port> <threads>

# Example
python web_hammer.py 192.168.1.1 80 100

# Linux — high power
ulimit -n 65535
python web_hammer.py 192.168.1.1 80 500




pkg install gh -y
gh auth login

gh repo create web-hammer --public
cd web-hammer
git init
git add .
git commit -m "WEB HAMMER v8.0 - DEV BY MUBIN BRO"
git push origin main

