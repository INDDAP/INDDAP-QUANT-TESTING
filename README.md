<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/iq_wordmark_dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/iq_wordmark_light.png">
    <img src="assets/iq_wordmark_dark.png" alt="Inddap Quant" width="460">
  </picture>
</p>

<h3 align="center">Inddap Quant — Android Testing Kit (<code>v3.1.0</code>)</h3>
<p align="center">
  Zero-server NSE F&amp;O research &amp; auto-monitor that runs right on your Android phone.<br>
  Built so you can practice safely in <strong>SIM mode</strong> first — no login, no broker link, no server, 100% free.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-v3.1.0-10B981?style=flat-square" alt="Version v3.1.0">
  <img src="https://img.shields.io/badge/Android-8.0%2B%20(%7E2.4%20MB)-059669?style=flat-square&logo=android&logoColor=white" alt="Android 8.0+">
  <img src="https://img.shields.io/badge/Default%20Mode-SIM%20Practice-22D3EE?style=flat-square" alt="SIM Practice Mode">
  <img src="https://img.shields.io/badge/Privacy-Zero%20Login%20%7C%20On--Device-334155?style=flat-square" alt="Zero Login On-Device">
</p>

> **New to GitHub? Ignore the code and folders below — just tap the two download links right here:**
>
> | File | Size | Direct Download |
> |---|---|---|
> | **Android App** (`InddapQuant.apk`) | `2.4 MB` | **[⬇️ Download InddapQuant.apk](https://github.com/INDDAP/INDDAP-QUANT-TESTING/releases/download/v3.1.0/InddapQuant.apk)** |
> | **Beginner Guide** (`InddapQuant_v3.1_Guide.pdf`) | `2.0 MB` · 8 pages | **[📘 Download Quick Start Guide (PDF)](https://github.com/INDDAP/INDDAP-QUANT-TESTING/releases/download/v3.1.0/InddapQuant_v3.1_Guide.pdf)** |
>
> *Coming from an Instagram story?* If tapping a link doesn't start downloading inside Instagram, tap the **three dots (`⋮`)** → **Open in Chrome / browser**, then tap the download link again.
>
> **Android 8.0+ · Free · Zero Login · Educational Research Only (Not SEBI Advice)**

---

## Why I'm Sharing This (And How You Can Help)

Instead of guessing which trading rules work from 5 lucky trades, real statistics take **50 to 300+ SIM trades** across calm, choppy, and trending markets.

Use the app in **SIM (practice) mode**, and once a week send me your **`Full ML Archive ZIP`** from **Settings → Research & ML Data Archive**. Even "boring" losing or skipped trades are gold — they help test which rules actually work and which ones to remove in `v3.2+`.

- **Zero personal data** (no name, email, phone, location, contacts, bank, PAN, demat ID, or passwords).
- **Nothing ever auto-uploads** — files stay privately on your phone until *you* tap Share.

---

## 2-Minute Setup (6 Quick Steps)

1. **Install `InddapQuant.apk` (`~2.4 MB`)**  
   Tap the downloaded file. Android will ask to **Allow install from this source** (Chrome, Files, WhatsApp) → allow → install.
2. **Accept the Notice (first launch only)**  
   Tap **I Understand & Continue**. No email, phone number, OTP, or sign-up screen ever appears.
3. **Allow Notifications**  
   Tap the **gear icon** (top right) → **OS Notifications** → turn ON so alerts reach you when a pinned trade hits a target, stop-loss, or turns `AT RISK`.
4. **Set Battery to Unrestricted**  
   In **Settings → Battery Optimization** → tap **Allow** so Android doesn't pause the 15-minute background price checks while your screen is locked during market hours.
5. **Enter Your Practice Numbers**  
   Fill in **Total Account Capital** (e.g., `₹80,000`), **Target Risk %** (default `1.75%`), and **Max Capital per Option Lot** (default `₹30,000`). This only powers safety warnings — no money is ever touched.
6. **Tap Save Preferences**  
   Pick **System**, **Dark**, or **Light** theme and stay on **Simple View** for your first week. The ML Data Archive is already turned on inside app-specific storage (no extra storage permission pop-up needed).

> **Honesty check on small capital:** Single-stock F&O options trade in fixed lot sizes, so 1 lot often costs `₹18,000–₹35,000`. On an `₹80,000` account, `1.75%` risk is `₹1,400` — so the app will rightly warn **`LOT_EXCEEDS_RISK_BUDGET`**. That is a safety feature, not a bug. Practice in **SIM**!

| Zero Login | Zero Broker Link | Zero Server | 100% Free |
|---|---|---|---|
| No accounts or sign-ups | Cannot place orders or touch your bank/demat | All math & data live on your phone | Public NSE, Yahoo & TradingView feeds |

---

## Your 30-Second Daily Routine

```text
1. Scan on Desk (30-50s)  →  2. Read & Pin as SIM (1 min)  →  3. Lock Phone (Auto-Monitor)  →  4. Weekly ZIP Share
```

- **09:15–09:30 IST:** Wild opening swings. The app flags **`OPENING WHIP`** instead of rushing you in.
- **09:30–15:45 IST:** Live market session. Real bid/ask quotes when NSE responds; lightweight 15-minute background checks.
- **After 15:45 & Weekends:** Planning mode using end-of-day closes. Background monitoring sleeps automatically at zero cost.

### The 4 Bottom Tabs

- **Desk** — Starting shortlist showing India VIX, market breadth (`50D` / `20E`), the green **SCAN F&O** button, direction pills (`Calls CE` / `Puts PE` / `CE + PE`), filter chips (`All`, `Prime A+`, `Grade A`, `CE`, `PE`), ranked cards, and **Export AI**.
- **Positions (`Watch` | `Drift` | `Journal`)** — `Watch` tracks live prices, entries, stops, and Net P&L; `Drift` compares today's thesis to when you pinned it; `Journal` keeps your closed trades and win/loss history.
- **Analytics (`Simple View` | `Pro Quant`)** — Start on **Simple View** for plain-English money at risk, daily time decay, Easy Lot Sizer, ML Memory, and upcoming events (14 days). Switch to **Pro Quant** anytime for Greeks, equity curve, drawdown, `X / 300` calibration readiness, F&O ban list, and `Run-to-Run Diff`.
- **Engine** — Pick direction (`CE` / `PE` / `BOTH`) and profile (`Balanced`, `Defensive`, `Momentum`). Watch the live progress bar in Simple mode, or open **Advanced / Pro Controls** to inspect the 5-stage funnel, rejection reasons, and scan history.

---

## How to Read a Trade Card & Price Tags

Every Desk card packs these checks into one glance:

- **Score (`0–100`) & 10-Dot Bar** — How many trend, volume, and price checks lined up. It is a filter, never a guarantee.
- **`CE` vs `PE` & Expiry** — `CE` (Call) gains if the stock goes **UP**. `PE` (Put) gains if the stock goes **DOWN**.
- **`STRICT PASS` vs `WATCH`** — `STRICT PASS` cleared every strict rule. `WATCH` missed 1–2 strict checks (study in SIM).
- **`TRIGGER` vs `GAP SKIP`** — If a stock jumps past **Gap Cap** (`CE`) or drops below **Gap Floor** (`PE`), it flips to **`GAP SKIP`** so you don't overpay chasing a late move.
- **Entry Zone, Opt `T1 / T2`, Stop Loss (`SL`)** — Sensible entry band, option targets (at `T1`, traders often cut risk and move SL to cost), and emergency exits.
- **Lot Cost, Delta & Spread %** — Full rupees for 1 lot; `Delta 0.41` means a `₹1` stock move ≈ `₹0.41` option move; tight spreads (`< 2%`) save hidden entry cost.
- **`Tax + Slip`** — Estimated round-trip NSE charges/STT plus spread slippage. Your real profit is what stays after this.
- **`LOT_EXCEEDS_RISK_BUDGET` & `Spread Alt`** — Warns if 1 lot's worst-case loss exceeds your `Capital × Risk %`, and suggests a lower-cost hedged spread pair when available.

### Always Check Where a Price Came From

| Tag | Meaning |
|---|---|
| **`LIVE ORDERBOOK`** | Real buyer/seller quote pulled live from NSE during market hours — most trustworthy. |
| **`BSM ESTIMATE`** | Black-Scholes-Merton math estimate (used in battery-safe background checks). Good for rough tracking, not exact fills. |
| **`EOD / BHAVCOPY`** | Official closing archive price used after `15:45 IST` and on weekends. Verify live at `09:30 IST`. |

---

## Research Workspace, `SIM` Tracking & Auto-Monitor

- **Inside any card:** `1D / 1H` chart (with EMA20, SMA50, Entry Zone, Target, SL & OI Wall toggles), 4 tabs (**Plan**, **Contract**, **Quant**, **Signals**), **`Spot × DTE`** P&L grid, **`?` Glossary** button, and **Share to AI Brief**.
- **`SIM` (Default) vs `REAL`:** Warning dialogs default to **Track as SIM**. Switch to `REAL` in **Edit Fill** only if you actually placed the trade in your broker app — `SIM` and `REAL` stay separated everywhere in Analytics and Journal.
- **Automatic Lifecycle (no manual `Re-Check` button):** `WATCHING → ENTERED → TP1 → Cost-Trail SL → TP2 / SL / Closed`. Pull down on **Watch** for an instant peek while open; when locked, lightweight 15-minute checks run automatically whenever `≥ 1` trade is active during `09:15–15:45 IST`. *(Opt-in **Fast 5m Background Pulse** sits under Settings → Advanced.)*
- **Drift Badges:** `THESIS INTACT` (still passing rescans) · `THESIS DEGRADED` (dropped/vetoed on rescan — review!) · `RUNNER EXTENDED` (moved well past entry in your favor) · `PORTFOLIO CAP` (setup ok, sector/portfolio limit paused new entries).
- **Archive & Close + `Undo`:** Tap the trash icon → **Archive & Close** to log into **Journal**. Changed your mind? Hit **Undo** on the snackbar to restore cleanly without polluting your ML archive.

---

## Plain-English Dictionary (11 Terms That Actually Matter)

| Term | Short Meaning |
|---|---|
| **Option (`CE` / `PE`)** | Contract tied to a stock. Buy `CE` (Call) expecting UP; buy `PE` (Put) expecting DOWN. |
| **Strike & Expiry** | Target price on the contract (e.g., `2340`) and its deadline (NSE monthly last Tuesday). |
| **Lot Size** | Fixed share bundle (e.g., `475`). Cost = `Option Price × Lot Size`. |
| **DTE (Days to Expiry)** | Days left before expiry. Under 7 trading days, decay speeds up and physical settlement risk rises. |
| **Theta (Time Decay)** | Daily rent paid to hold an option — value drips even if the stock stays flat. |
| **Delta** | Speed gauge (`0` to `1`, negative for `PE`). `0.45` means `₹1` stock move ≈ `₹0.45` option move. |
| **Spread** | Gap between highest buyer Bid and lowest seller Ask. Lower (`< 2%`) is better. |
| **OI Wall** | Price where big option sellers cluster — often slows or bounces price. |
| **IVP / VRP** | Whether options look expensive vs recent history (`IVP`) and vs real stock swings (`VRP`). |
| **Physical Settlement** | On Indian stock options, ITM contracts held into expiry week require huge margin for real shares. **Exit before expiry week.** |
| **Net vs Gross P&L** | Gross = `Exit − Entry`. **Net** subtracts estimated taxes, STT, brokerage & slippage — Watch/Drift always show Net first. |

---

## How to Share Your Weekly ML Archive ZIP

1. **Check Archive is ON:** `Settings` (gear icon) → **Research & ML Data Archive** → confirm **Record Everything for Future ML** is **ON** (default). Keep **Include All Scanned Candidates** ON so rejected stocks are logged too.
2. **Use `SIM` Normally:** Run scans and pin picks in **SIM** mode a few times a week.
3. **Send the Weekly ZIP:** Once a week (e.g., Friday evening), tap **Full ML Archive ZIP** in Settings (or **ZIP / Share** in Archive Viewer) and send it via WhatsApp, Drive, or Telegram.

| What IS inside the ZIP | What is NEVER collected |
|---|---|
| + Scan timestamps, VIX, breadth & regime tags | × Name, email, phone number, or location |
| + Candidate scores, veto reasons & trade cards | × Contacts, photos, SMS, or other phone files |
| + Spot & option price ticks during tracking | × Bank details, PAN, demat ID, or broker logins |
| + `SIM`/`REAL` flag, alerts, drift & closed outcomes | × Passwords, UPI PINs, or ad IDs |
| + CSV tables + optional monthly JSONL backup | × Never auto-uploads — only you press Share |

Storage lives inside `App Files/InddapQuant` (no broad storage permission needed). Retention options: **Forever**, **3M** (default), **6M**, or **12M**. Tap **Clear Archive** anytime to wipe clean.

---

## Five Golden Rules & Quick FAQ

1. **Always start in `SIM`.** Feel how time decay, spreads, and gaps move premiums before risking real money.
2. **Respect `GAP SKIP`.** Chasing past Gap Cap (`CE`) or Gap Floor (`PE`) turns good ideas into bad entries.
3. **Never risk money you can't lose completely.** Option buyers can lose **100%** of the premium paid.
4. **Heed `LOT_EXCEEDS_RISK_BUDGET`.** If 1 lot risks more than your limit, skip, study **Spread Alt**, or track in `SIM`.
5. **Never hold stock options into expiry week** (physical settlement margin cliff).

- **Does it drain my phone battery?** Hardly — sleeps completely with `0` active trades or after market hours; uses lightweight 15-minute checks with zero hidden browser when open trades exist.
- **Do I need to keep the app open?** No — pin a setup, enable **Battery Unrestricted**, and lock your phone.
- **Why do some days show `0` picks?** That's a feature, not a bug. Sitting out weak breadth or wide spreads saves money.
- **Why is `InddapQuant.apk` only `~2.4 MB`?** Built cleanly in native Android (Kotlin + Jetpack Compose) with R8 shrinking, zero ads, zero tracking SDKs, and zero bloat.

---

## Verification Checksums (`v3.1.0`)

- **`InddapQuant.apk`:** `2,499,203 bytes` · SHA-256: `45B24B975888523F595BD79159BCF900B1E403DBBC6630C0615A96707A2538AD`
- **Signing Cert SHA-256:** `b4af36630e64d90b98d2f955b11279d574dfc7fbd7ff7104fdb7c74d7ce3f232` (`CN=Inddap Quant, O=INDDAP, Mumbai, IN`)
- **`InddapQuant_v3.1_Guide.pdf`:** `2,055,021 bytes` · SHA-256: `B0FCD8D058B6A936EAC46ED24082FFDA84DA5A641A4D303B0248616E319CBCE8`

---

## Educational Notice • Not SEBI-Registered Investment Advice

Inddap Quant is strictly an educational and quantitative research tool built for personal learning, backtesting, and paper-trading analysis. Nothing inside this app or guide — including scores, `STRICT PASS` / `WATCH` badges, `TRIGGER` tags, targets, stop-losses, Black-Scholes-Merton Greeks, or AI Brief exports — constitutes investment advice, a buy/sell recommendation, or solicitation by a SEBI-registered advisor.

Public data sources (NSE, Yahoo Finance, TradingView India, Screener) may lag, contain errors, or go temporarily offline. Verify every live quote, lot size, expiry date, and upcoming corporate event directly inside your broker app before risking real money. Futures & Options trading involves substantial risk of capital loss. You are solely responsible for your decisions.
