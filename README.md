# 🤖 AI Crypto Trading Signal Agent

> Bot Telegram otomatis yang menganalisis pasar crypto menggunakan **Technical Analysis**, **News Sentiment**, dan **Fear & Greed Index** — kemudian mengirimkan signal trading beserta SL/TP langsung ke channel Telegram Anda.

![Python](https://img.shields.io/badge/Python-3.11+-blue?logo=python)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

---

## 📋 Daftar Isi

- [Fitur Utama](#-fitur-utama)
- [Arsitektur](#-arsitektur)
- [Cara Kerja Signal](#-cara-kerja-signal)
- [Persyaratan](#-persyaratan)
- [Instalasi](#-instalasi)
- [Konfigurasi API Keys](#-konfigurasi-api-keys)
- [Menjalankan Agent](#-menjalankan-agent)
- [Perintah Telegram](#-perintah-telegram-bot)
- [Contoh Output](#-contoh-output)
- [Deployment ke VPS](#-deployment-ke-vps)
- [Deployment dengan Docker](#-deployment-dengan-docker)
- [Konfigurasi Lanjutan](#-konfigurasi-lanjutan)
- [FAQ](#-faq)

---

## ✨ Fitur Utama

| Fitur | Deskripsi |
|-------|-----------|
| 📊 **Multi-Timeframe Analysis** | Konfirmasi signal dari 1H + 4H + 1D secara bersamaan |
| 🔍 **7-Layer TA System** | ADX, EMA, MACD, RSI, Bollinger Bands, OBV, Pivot Points |
| 🔥 **Divergence Detection** | RSI & MACD divergence — salah satu setup paling reliable |
| 🎯 **Auto SL/TP** | Stop Loss & Take Profit otomatis berbasis ATR + Support/Resistance |
| 📰 **News Sentiment** | Analisis sentimen berita dari Cointelegraph, Decrypt, Bitcoin Magazine |
| 😱 **Fear & Greed Index** | Filter market dari Alternative.me API (gratis) |
| 🔗 **BTC Correlation Filter** | Altcoin signal dikurangi bobotnya jika BTC sedang bearish |
| ⏳ **Signal Cooldown** | Anti-spam: signal yang sama tidak dikirim dalam 4 jam |
| 🤖 **AI Commentary** | Analisis teks menggunakan LLM via OpenRouter |
| 📋 **Review Trading Plan** | Kirim rencana trading Anda, bot review menggunakan data real-time |
| 📈 **Win Rate Tracker** | Otomatis catat & evaluasi akurasi setiap signal |
| 🐳 **Docker Ready** | Deploy mudah ke VPS dengan satu perintah |

---

## 🏗 Arsitektur

```
Data Sources
    ├── Binance REST API      (OHLCV — gratis, tanpa API key)
    ├── CoinGecko Demo API    (market metadata — 10k calls/bulan gratis)
    ├── RSS Feeds             (Cointelegraph, Decrypt, Bitcoin Magazine)
    ├── NewsData.io API       (200 credits/hari gratis)
    └── Alternative.me API   (Fear & Greed — 100% gratis)
         │
         ▼
    Technical Analysis (65%)
    ├── Layer 1: ADX Regime Filter (trend/ranging detection)
    ├── Layer 2: EMA 20/50/200 Multi-Timeframe (1D/4H/1H)
    ├── Layer 3: MACD + RSI Momentum (77% win rate combination)
    ├── Layer 4: Bollinger Bands + ATR (volatility & SL/TP)
    ├── Layer 5: Volume Confirmation (OBV + volume vs SMA)
    ├── Layer 6: Pivot Points S/R (support & resistance)
    └── Layer 7: RSI/MACD Divergence (+15% confidence bonus)
         │
    News Sentiment (25%)          Fear & Greed (10%)
    ├── VADER base scoring         └── Alternative.me score
    ├── Crypto keyword boost
    └── Time decay weighting
         │
         ▼
    Signal Aggregator
    ├── Weighted combine (65/25/10)
    ├── BTC correlation filter
    ├── Cooldown check (SQLite)
    └── Confidence threshold
         │
         ▼
    OpenRouter LLM (Claude/Llama)
    └── AI commentary generation
         │
         ▼
    Telegram Bot Output
    ├── Signal alerts (hourly)
    ├── Daily news digest (07:00 WIB)
    ├── Weekly performance report (Senin 08:00 WIB)
    └── Commands: /signal /news /review /winrate
```

---

## ⚙️ Cara Kerja Signal

Signal hanya dikirim jika **minimal 4 dari 5 layer utama** setuju:

```
✅ Layer 1 — ADX > 25 (market trending, bukan sideways)
✅ Layer 2 — EMA trend selaras di 1H, 4H, dan 1D
✅ Layer 3 — MACD crossover + RSI di zona yang tepat
✅ Layer 4 — Volume > 1.5x rata-rata (konfirmasi kuat)
✅ Layer 5 — Multi-timeframe alignment terkonfirmasi
🔥 Bonus   — Divergence terdeteksi (+15% confidence)
```

Sistem juga menerapkan filter tambahan:
- **ADX < 20** → Market ranging → PAKSA HOLD (tidak ada signal apapun)
- **BTC bearish + Altcoin BUY** → Confidence dikurangi 20%
- **Extreme Fear/Greed** → Threshold confidence dinaikkan 10%
- **Signal sama dalam 4 jam** → Di-skip (anti-spam)
- **Max 3 signal per pair per hari**

---

## 📦 Persyaratan

- Python **3.11** atau lebih baru
- Koneksi internet stabil
- Akun Telegram
- API Key dari beberapa layanan gratis (lihat bagian [Konfigurasi](#-konfigurasi-api-keys))

---

## 🚀 Instalasi

### 1. Clone Repository

```bash
git clone https://github.com/USERNAME/ai-crypto-signal-agent.git
cd ai-crypto-signal-agent
```

### 2. Buat Virtual Environment (Direkomendasikan)

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# Linux / macOS
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

> ⏱️ Proses install sekitar 2–5 menit tergantung koneksi internet.

### 4. Buat File `.env`

```bash
# Windows
copy .env.example .env

# Linux / macOS
cp .env.example .env
```

Kemudian edit file `.env` dan isi semua API key (lihat panduan di bawah).

---

## 🔑 Konfigurasi API Keys

Buka file `.env` dan isi satu per satu:

### 1. Telegram Bot Token

1. Buka Telegram → cari **@BotFather**
2. Ketik `/newbot`
3. Ikuti instruksi, masukkan nama dan username bot
4. Salin token yang diberikan

```env
TELEGRAM_BOT_TOKEN=1234567890:ABCdefGHIjklMNOpqrsTUVwxyz
```

### 2. Telegram Channel/Group ID

**Opsi A — Channel:**
1. Buat channel Telegram (atau gunakan yang sudah ada)
2. Tambahkan bot Anda sebagai **Admin** di channel tersebut
3. Kirim pesan apapun ke channel
4. Buka browser: `https://api.telegram.org/bot<TOKEN>/getUpdates`
5. Cari `"chat":{"id": -100xxxxxxxx}` — itu Channel ID Anda

**Opsi B — Group:**
1. Buat group baru, tambahkan bot sebagai admin
2. Gunakan cara yang sama seperti di atas

```env
TELEGRAM_CHANNEL_ID=-1001234567890
```

### 3. CoinGecko Demo API Key (Gratis)

1. Daftar di [coingecko.com](https://www.coingecko.com/en/api/pricing)
2. Pilih **Demo Plan** (gratis, 10.000 calls/bulan)
3. Salin API key dari dashboard

```env
COINGECKO_API_KEY=CG-xxxxxxxxxxxxxxxxxxxx
```

### 4. NewsData.io API Key (Gratis)

1. Daftar di [newsdata.io](https://newsdata.io/register)
2. Verifikasi email
3. Salin API key dari dashboard

```env
NEWSDATA_API_KEY=pub_xxxxxxxxxxxxxxxxxxxxxxxx
```

### 5. OpenRouter API Key

1. Daftar di [openrouter.ai](https://openrouter.ai)
2. Masuk ke **Keys** → **Create New Key**
3. Isi saldo minimal (mulai dari $5) — biaya penggunaan sangat rendah (~$1–5/bulan)

```env
OPENROUTER_API_KEY=sk-or-v1-xxxxxxxxxxxxxxxxxxxxxxxx
```

> 💡 **Tip:** OpenRouter mendukung model gratis seperti `meta-llama/llama-3.3-70b-instruct:free` sebagai fallback jika saldo habis. Bot tetap berjalan meski OpenRouter key tidak diisi — hanya AI commentary yang tidak aktif.

### 6. Binance API Key (Opsional)

Tidak diperlukan untuk fitur saat ini. Binance public endpoint sudah cukup untuk data OHLCV.

```env
# Kosongkan atau isi jika nanti ingin fitur order
BINANCE_API_KEY=optional
BINANCE_SECRET_KEY=optional
```

---

## ▶️ Menjalankan Agent

### Langkah 1 — Test Semua Komponen

```bash
python test_quick.py
```

Pastikan semua test hijau (✅) sebelum melanjutkan:

```
==================================================
AI Crypto Signal Agent — Quick Test
==================================================
✅ Config loaded — symbols: ['BTCUSDT', 'ETHUSDT', ...]
✅ Binance API OK — BTC last close: $67,420.00
✅ Fear & Greed API OK — Score: 62 (Greed) 😏
✅ TA Analyzer OK — BTC: HOLD | Regime: TRENDING_UP | Layers: 3/5
✅ News fetcher OK — 24 articles fetched
✅ TELEGRAM_BOT_TOKEN
✅ OPENROUTER_API_KEY
==================================================
Results: 6 passed, 0 failed
🚀 All tests passed! Run: python main.py
```

### Langkah 2 — Jalankan Agent

```bash
python main.py
```

Output yang normal:

```
2026-05-07 07:05:00 [INFO] main: AI Crypto Trading Signal Agent starting...
2026-05-07 07:05:00 [INFO] main: Symbols: ['BTCUSDT', 'ETHUSDT', 'BNBUSDT', 'SOLUSDT', 'ADAUSDT']
2026-05-07 07:05:01 [INFO] scheduler: Scheduler started with 5 jobs
2026-05-07 07:05:01 [INFO] main: Scheduler running. Press Ctrl+C to stop.
```

Tekan **Ctrl+C** untuk menghentikan agent.

---

## 💬 Perintah Telegram Bot

Setelah bot berjalan, Anda bisa berinteraksi via Telegram:

| Command | Fungsi |
|---------|--------|
| `/start` atau `/help` | Tampilkan daftar perintah |
| `/signal BTC` | Ambil signal BTC secara manual |
| `/signal ETH` | Ambil signal ETH secara manual |
| `/news` | Tampilkan 8 berita crypto terbaru |
| `/stats` | Lihat signal yang dikirim hari ini |
| `/winrate` | Lihat win rate historis |
| `/review [rencana]` | Review trading plan Anda |

**Contoh `/review`:**
```
/review Saya mau beli BTC di harga $65000 karena RSI oversold,
SL di $63000, TP di $70000. Market masih bullish jangka panjang.
```

---

## 📸 Contoh Output

### Signal Alert
```
🚨 SIGNAL ALERT — BTC/USDT
━━━━━━━━━━━━━━━━━━━━━
📊 Action     : 🟢 BUY
💪 Confidence : 78%  |  Regime: 📈 TRENDING UP
💰 Entry      : $67,420.00

🎯 Risk Management:
   Stop Loss     : $65,800  (-2.4%)
   Take Profit 1 : $69,500  (+3.1%)
   Take Profit 2 : $71,200  (+5.6%)
   Risk:Reward   : 1:2.0

📍 Support : $65,800  |  Resistance: $69,500

🔥 DIVERGENCE DETECTED — High probability setup

📈 Technical Analysis:
   ✅ EMA trend bullish (1D)
   ✅ MACD crossover bullish (4H + 1H)
   ✅ RSI 47 naik dari oversold zone
   ✅ Volume 1.8x average — konfirmasi kuat

📰 News Sentiment: 🟢 POSITIVE (+0.65)
   └ Bitcoin ETF inflow record $800M per day...

😱 Fear & Greed: 62/100 — Greed
   [██████░░░░]

💬 AI Analysis:
BTC menunjukkan confluence signal bullish yang kuat dengan
multi-timeframe alignment sempurna...

⚠️ Bukan financial advice. DYOR.
⏰ 14:05 WIB · 1H/4H/1D · #BTC
```

### Review Trading Plan
```
📋 REVIEW TRADING PLAN — BTC/USDT
━━━━━━━━━━━━━━━━━━━━━

🔍 Kondisi Market Saat Ini:
   Harga: $66,200 | ADX: 28 (Trending) | RSI: 42

✅ KEKUATAN:
   • Entry area tepat — RSI oversold
   • SL di bawah support $64,800
   • Risk:Reward = 1:2.5 — bagus

⚠️ RISIKO & SARAN:
   • Harga sudah naik ke $66,200 — entry mungkin terlewat
   • Tunggu konfirmasi volume sebelum entry

🎯 REKOMENDASI:
   Tunggu pullback ke $65,200–65,500 dengan RSI bounce di 1H

📊 Alignment dengan Signal Bot: 65%

⚠️ Bukan financial advice. DYOR.
```

---

## 🖥 Deployment ke VPS

### Rekomendasi VPS
- **Hetzner** (€4/bulan) — paling murah, data center EU
- **DigitalOcean** ($6/bulan) — mudah digunakan, ada tutorial lengkap
- **Vultr** ($6/bulan) — banyak lokasi data center

### Langkah Deployment (Ubuntu 22.04)

```bash
# 1. Update sistem
sudo apt update && sudo apt upgrade -y

# 2. Install Python 3.11
sudo apt install python3.11 python3.11-venv python3-pip git -y

# 3. Clone repo
git clone https://github.com/USERNAME/ai-crypto-signal-agent.git
cd ai-crypto-signal-agent

# 4. Setup virtual environment
python3.11 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# 5. Konfigurasi environment
cp .env.example .env
nano .env  # Isi semua API keys

# 6. Test
python test_quick.py

# 7. Buat systemd service agar berjalan otomatis
sudo nano /etc/systemd/system/crypto-agent.service
```

Isi file service:
```ini
[Unit]
Description=AI Crypto Trading Signal Agent
After=network.target

[Service]
Type=simple
User=YOUR_USERNAME
WorkingDirectory=/home/YOUR_USERNAME/ai-crypto-signal-agent
Environment=PATH=/home/YOUR_USERNAME/ai-crypto-signal-agent/venv/bin
ExecStart=/home/YOUR_USERNAME/ai-crypto-signal-agent/venv/bin/python main.py
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

```bash
# Aktifkan dan jalankan service
sudo systemctl daemon-reload
sudo systemctl enable crypto-agent
sudo systemctl start crypto-agent

# Cek status
sudo systemctl status crypto-agent

# Lihat log realtime
sudo journalctl -u crypto-agent -f
```

---

## 🐳 Deployment dengan Docker

```bash
# Build image
docker build -t crypto-agent .

# Jalankan container
docker run -d \
  --name crypto-agent \
  --restart unless-stopped \
  --env-file .env \
  -v $(pwd)/db:/app/db \
  -v $(pwd)/logs:/app/logs \
  crypto-agent

# Lihat log
docker logs -f crypto-agent

# Stop agent
docker stop crypto-agent
```

---

## ⚙️ Konfigurasi Lanjutan

Semua parameter dapat diubah di `config.yaml` **tanpa perlu edit kode**:

### Mengubah Pair yang Di-monitor

```yaml
trading:
  symbols: ["BTCUSDT", "ETHUSDT", "BNBUSDT", "SOLUSDT", "ADAUSDT"]
  # Tambahkan pair lain: "DOTUSDT", "AVAXUSDT", "LINKUSDT", dll
```

### Mengubah Bobot Signal

```yaml
weights:
  technical_analysis: 0.65  # TA (Technical Analysis)
  news_sentiment: 0.25       # Sentimen berita
  fear_greed: 0.10           # Fear & Greed Index
```

### Mengatur Sensitivitas Signal

```yaml
trading:
  signal_threshold: 0.65   # Turunkan (0.55) untuk lebih banyak signal
                             # Naikkan (0.75) untuk signal lebih selektif

telegram:
  min_confidence: 70        # Min confidence % yang dikirim ke Telegram

ta:
  min_layers_to_signal: 4   # Turunkan ke 3 untuk lebih sensitif
```

### Mengatur Cooldown & Limit

```yaml
signal:
  cooldown_hours: 4          # Waktu tunggu antar signal yang sama
  max_signals_per_day: 3     # Max signal per pair per hari
```

### Mengubah Model AI

```yaml
openrouter:
  primary_model: "anthropic/claude-sonnet-4-5"
  fallback_model: "meta-llama/llama-3.3-70b-instruct:free"
  # Model gratis lainnya: "google/gemma-3-27b-it:free"
```

---

## 📊 Cara Membaca Win Rate

Bot secara otomatis mencatat setiap signal dan mengecek hasilnya **4 jam setelah signal dikirim**:

- **WIN** = Harga bergerak ≥1% sesuai arah signal
- **LOSS** = Harga bergerak ≥1% berlawanan dengan signal
- **NEUTRAL** = Pergerakan < 1% (tidak dihitung)

Gunakan `/winrate` di Telegram untuk melihat statistik.

> 🎯 **Target realistis:** Win rate 55–65% dengan Risk:Reward minimal 1:2 sudah **profitable secara matematis** dalam jangka panjang.

---

## ❓ FAQ

**Q: Apakah bot ini bisa trading otomatis?**
A: Tidak. Bot ini hanya memberikan **sinyal informasi** — keputusan trading tetap di tangan Anda. Tidak ada koneksi ke exchange untuk eksekusi order.

**Q: Berapa biaya operasional per bulan?**
A: Estimasi biaya: VPS ~$6 + OpenRouter API ~$2–10 = **~$8–16/bulan total**. Semua data source (Binance, Fear & Greed, RSS) gratis.

**Q: Apakah bisa dipakai di Windows tanpa Docker?**
A: Bisa. Cukup jalankan `python main.py` di terminal Windows yang sudah terinstall Python 3.11.

**Q: Berapa banyak signal yang akan dikirim per hari?**
A: Dengan konfigurasi default (min 4/5 layer + cooldown 4 jam), diperkirakan **1–5 signal per hari** untuk semua pair. Kualitas > kuantitas.

**Q: Bagaimana cara menambah pair baru?**
A: Tambahkan simbol di `config.yaml` pada bagian `trading.symbols`. Pastikan pair tersebut tersedia di Binance (format: `SYMBOLUSDT`).

**Q: Signal tidak muncul sudah lama, kenapa?**
A: Kemungkinan market sedang ranging (ADX < 20). Ini adalah fitur, bukan bug — bot tidak akan mengirim signal saat market sideways untuk menghindari false signal.

**Q: Apakah data berita dalam Bahasa Indonesia?**
A: RSS feeds yang digunakan adalah sumber berita Inggris (Cointelegraph, Decrypt). AI commentary ditulis dalam Bahasa Indonesia.

---

## ⚠️ Disclaimer

> **PENTING:** Bot ini dibuat untuk tujuan edukasi dan informasi saja. Signal yang dihasilkan **bukan merupakan financial advice**. Selalu lakukan riset mandiri (DYOR) sebelum mengambil keputusan trading. Penulis tidak bertanggung jawab atas kerugian finansial apapun yang timbul dari penggunaan bot ini.

---

## 📄 Lisensi

Proyek ini dilisensikan di bawah [MIT License](LICENSE).

---

<p align="center">
  Dibuat dengan ❤️ menggunakan Python · pandas-ta · OpenRouter · Telegram Bot API
</p>
