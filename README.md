<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/iq_wordmark_dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/iq_wordmark_light.png">
    <img src="assets/iq_wordmark_dark.png" alt="Inddap Quant" width="460">
  </picture>
</p>

<h3 align="center">Inddap Quant — Android Testing Kit (<code>v3.2.0</code>)</h3>
<p align="center">
  Zero-server NSE F&amp;O research &amp; auto-monitor that runs right on your Android phone.<br>
  Built so you can practice safely in <strong>SIM mode</strong> first — no login, no broker link, no server, 100% free.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-v3.2.0-10B981?style=flat-square" alt="Version v3.2.0">
  <img src="https://img.shields.io/badge/Android-8.0%2B%20(%7E2.5%20MB)-059669?style=flat-square&logo=android&logoColor=white" alt="Android 8.0+">
  <img src="https://img.shields.io/badge/Default%20Mode-SIM%20Practice-22D3EE?style=flat-square" alt="SIM Practice Mode">
  <img src="https://img.shields.io/badge/Privacy-Zero%20Login%20%7C%20On--Device-334155?style=flat-square" alt="Zero Login On-Device">
</p>

> **New to GitHub? Ignore the code and folders below — just tap the two download links right here:**
>
> | File | Size | Direct Download |
> |---|---|---|
> | **Android App** (`InddapQuant.apk`) | `2.5 MB` | **[⬇️ Download InddapQuant.apk](https://github.com/INDDAP/INDDAP-QUANT-TESTING/releases/download/v3.2.0/InddapQuant.apk)** |
> | **Beginner Guide** (`InddapQuant_v3.2_Guide.pdf`) | `1.9 MB` · 8 pages | **[📘 Download Quick Start Guide (PDF)](https://github.com/INDDAP/INDDAP-QUANT-TESTING/releases/download/v3.2.0/InddapQuant_v3.2_Guide.pdf)** |
>
> *Coming from an Instagram story?* If tapping a link doesn't start downloading inside Instagram, tap the **three dots (`⋮`)** → **Open in Chrome / browser**, then tap the download link again.
>
> **Android 8.0+ · Free · Zero Login · Educational Research Only (Not SEBI Advice)**

---

## Why I'm Sharing This (And How You Can Help)

Instead of guessing which trading rules work from 5 lucky trades, real statistics take **50 to 300+ SIM trades** across calm, choppy, and trending markets.

Use the app in **SIM (practice) mode**, and once a week tap **`Share ML ZIP`** right at the top of **Settings** or inside **Analytics → ML Memory**. It reuses a single rolling **`InddapQuant_Archive_latest.zip`** with zero duplicate files. Even "boring" losing or skipped trades are gold — they help test which rules actually work and which ones to remove next.

- **Zero personal data** (no name, email, phone, location, contacts, bank, PAN, demat ID, or passwords).
- **Nothing ever auto-uploads** — files stay privately on your phone until *you* tap Share.

---

## What's New in `v3.2.0`

- **4-Step Quick Setup Wizard** (`Notifications → Unrestricted Battery → /InddapQuant → Budget`) with `Skip for now`, `Don't ask again`, and a **tappable** Desk alert banner when screen-OFF alerts are blocked.
- **Visible Reinstall-Safe Archive (`/storage/emulated/0/InddapQuant`)** with automatic `filesDir` fallback (eliminating Android/data reinstall `EACCES`), honest root health badge, **1-tap `Share ML ZIP`** in 3 spots, and a **single rolling `InddapQuant_Archive_latest.zip`** (zero duplicate ZIP bloat).
- **Exact P&L & Risk Parity Everywhere:** 4 separated rows (`Open SIM M2M (Net)`, `Open REAL M2M (Net)`, `Watching Est. M2M`, `Closed Net P&L`) across `Desk`, `Watch`, `Drift`, `Journal`, and `Analytics` (`Simple` + `Pro`), fixed Net % math (`-₹1,100 • Net -3.7%` instead of mixing gross %), `SIM Active Risk` visible in `Pro Quant`, and Net-of-charges saved on close (legacy rows labeled `(Gross)`).
- **Small-Capital Safety (`₹15,000`):** Auto-clamps `Max Lot Cap` to `Total Capital` on save, keeps up to `₹30,000` visible as **`SIM Only`** (with a **`Show REAL Cap Only`** toggle), and syncs `Analytics` Easy Sizer straight to Settings.
- **Plain-English `Simple View` + Usability Fixes:** `Promoter Pledge: UNAVAILABLE` now renders amber **`UNCHECKED`** (never green `OK`), `Drift` `DAY 0` never clips, Desk separates **Next Scan Direction** from **Filter Current Results**, chart vertical scrolling no longer scrubs crosshair, and snackbars stay clear of Detail action buttons.

---

## 2-Minute Setup

1. **Install `InddapQuant.apk` (`~2.5 MB`)**  
   Tap the downloaded file. Android will ask to **Allow install from this source** (Chrome, Files, WhatsApp) → allow → install.
2. **Accept the Notice (first launch only)**  
   Tap **I Understand & Continue**. No email, phone number, OTP, or sign-up screen ever appears.
3. **Follow the 4-Step Quick Setup Wizard**  
   One calm card per step (every step has **Skip for now** & **Don't ask again**):
   - **Step 1 — Trade Alerts (`Notifications`):** Alerts when a pinned trade hits a target, stop-loss, or turns `AT RISK`.
   - **Step 2 — Reliable Checks (`Unrestricted Battery`):** Keeps 15-minute screen-OFF market-hours checks running cleanly.
   - **Step 3 — Visible Archive Folder (`/InddapQuant`):** All Files Access saves CSVs & ZIPs in `/storage/emulated/0/InddapQuant` (visible in Files & survives uninstall). *Note: this is why `InddapQuant.apk` is sideloaded rather than on Google Play; skipping falls back safely to private app storage with working **Share ML ZIP**.*
   - **Step 4 — Account Budget (Optional):** Set **Total Account Capital** (e.g., `₹80,000` or `₹15,000`), **Max Risk %** (`1.75%`), and **Max Lot Cap** (`₹30,000`). Lowering Total Capital below Max Lot Cap auto-syncs Max Lot Cap down on save — and lots up to `₹30,000` remain visible as **`SIM Only`** unless you enable **Show REAL Cap Only** in Settings.
4. **Pick Your Theme & Stay in `Simple View`**  
   Switch **System**, **Dark**, or **Light** theme anytime in Settings. `Simple View` keeps **Desk**, **Trade Detail**, and **Analytics** in plain English!

> **Honesty check on small capital:** Single-stock F&O options trade in fixed lot sizes, so 1 lot often costs `₹18,000–₹35,000`. On an `₹80,000` account, `1.75%` risk is `₹1,400` — on `₹15,000`, it's `₹263` — so the app rightly warns **`LOT_EXCEEDS_RISK_BUDGET`** and **`Exceeds Capital — SIM Only`**. That is a safety feature, not a bug. Practice in **SIM**!

| Zero Login | Zero Broker Link | Zero Server | 100% Free |
|---|---|---|---|
| No accounts or sign-ups | Cannot place orders or touch your bank/demat | All math & data live on your phone | Public NSE, Yahoo & TradingView feeds |

---

## Your 30-Second Daily Routine

```text
1. Scan on Desk (20-50s)  →  2. Read & Pin as SIM (1 min)  →  3. Lock Phone (Auto-Monitor)  →  4. Weekly ZIP Share
```

- **09:15–09:30 IST:** Wild opening swings. The app flags **`OPENING WHIP`** instead of rushing you in.
- **09:30–15:45 IST:** Live market session. Real bid/ask quotes when NSE responds; lightweight 15-minute background checks.
- **After 15:45 & Weekends:** Planning mode using end-of-day closes. Background monitoring sleeps automatically at zero cost.

### The 4 Bottom Tabs

- **Desk** — Starting shortlist showing India VIX, market breadth (`50D` / `20E`), **SCAN F&O**, **Next Scan Direction**, **Filter Current Results**, ranked cards, and **Export AI**.
- **Positions (`Watch` | `Drift` | `Journal`)** — `Watch` tracks live prices, entries, stops, and Net P&L; `Drift` compares today's thesis to when you pinned it; `Journal` keeps your closed trades (`ALL | SIM | REAL`).
- **Analytics (`Simple View` | `Pro Quant`)** — Start on **Simple View** for plain-English money at risk, **Open & Closed P&L (After Charges)**, daily time decay, synced Easy Lot Sizer, ML Memory, and upcoming events. Switch to **Pro Quant** anytime for Greeks, equity curve, drawdown, `SIM Active Risk`, `X / 300` calibration readiness, and F&O ban list.
- **Engine** — Pick direction (`CE` / `PE` / `BOTH`) and profile (`Balanced`, `Defensive`, `Momentum`). Watch the live progress bar or open **Advanced / Pro Controls** to inspect the funnel, rejection reasons, and scan history.

---

## How to Share Your Weekly ML Archive ZIP

1. **Check `/InddapQuant` (Step 3 or Settings):** Recording defaults to **ON**, and **Include All Scanned Candidates** logs rejected stocks too so ML stats stay unbiased.
2. **Use `SIM` Normally:** Run scans and pin picks in **SIM** mode a few times a week.
3. **1-Tap Share:** Tap **`Share ML ZIP`** right at the top of **Settings** (or **Analytics → ML Memory** / **Archive Viewer**). It reuses a single rolling **`InddapQuant_Archive_latest.zip`** — send it via WhatsApp, Drive, or Telegram.

| What IS inside the ZIP | What is NEVER collected |
|---|---|
| + Scan timestamps, VIX, breadth & regime tags | × Name, email, phone number, or location |
| + Candidate scores, veto reasons & trade cards | × Contacts, photos, SMS, or other phone files |
| + Spot & option price ticks during tracking | × Bank details, PAN, demat ID, or broker logins |
| + `SIM`/`REAL` flag, alerts, drift & closed outcomes | × Passwords, UPI PINs, or ad IDs |
| + CSV tables + optional monthly JSONL backup | × Never auto-uploads — only you press Share |

Storage lives inside `/storage/emulated/0/InddapQuant` when All Files Access is granted (survives uninstall & visible in Files), or app-private fallback if skipped. Retention options: **Forever**, **3M** (default), **6M**, or **12M**. Tap **Clear Archive** anytime to wipe clean (including cached ZIPs).

---

## Verification Checksums (`v3.2.0`)

- **`InddapQuant.apk`:** `2,515,639 bytes` · SHA-256: `86C91A6275C7CA912A87B2A13C2666BCA9F5F7588DA151D97FCF852ECB2D1DB2`
- **Signing Cert SHA-256:** `b4af36630e64d90b98d2f955b11279d574dfc7fbd7ff7104fdb7c74d7ce3f232` (`CN=Inddap Quant, O=INDDAP, Mumbai, IN`)
- **`InddapQuant_v3.2_Guide.pdf`:** `1,992,090 bytes` · SHA-256: `D5F8D3837842304D881BF24B7ADEF6A75935EBE8934B679DA6BBE4748351EBD7`

---

## Educational Notice • Not SEBI-Registered Investment Advice

Inddap Quant is strictly an educational and quantitative research tool built for personal learning, backtesting, and paper-trading analysis. Nothing inside this app or guide — including scores, `STRICT PASS` / `WATCH` badges, `TRIGGER` tags, targets, stop-losses, Black-Scholes-Merton Greeks, or AI Brief exports — constitutes investment advice, a buy/sell recommendation, or solicitation by a SEBI-registered advisor.

Public data sources (NSE, Yahoo Finance, TradingView India, Screener) may lag, contain errors, or go temporarily offline. Verify every live quote, lot size, expiry date, and upcoming corporate event directly inside your broker app before risking real money. Futures & Options trading involves substantial risk of capital loss. You are solely responsible for your decisions.
