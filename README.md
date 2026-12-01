<div align="center">

# Tickwright

**Build trading strategies, backtest them, and paper trade them on live prices.**
Indian markets (NSE, via your Kotak Neo account) and crypto perpetuals (Binance, Hyperliquid, Lighter).
It runs on your own computer, and **no real orders are ever placed**.

[![Latest version](https://img.shields.io/github/v/release/notyouroniichan/tickwright-releases?label=latest&color=1f6feb)](https://github.com/notyouroniichan/tickwright-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/notyouroniichan/tickwright-releases/total?color=2ea043)](https://github.com/notyouroniichan/tickwright-releases/releases)
![Windows | macOS | Linux](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-555)

### [⬇ Download Tickwright](https://notyouroniichan.github.io/tickwright-releases/)

The download page picks the right file for your computer.
You can also go straight to the [latest release](https://github.com/notyouroniichan/tickwright-releases/releases/latest).

</div>

---

## Which file do I need?

| Your computer | Download the file ending in | Requirements |
|---|---|---|
| **Windows** | `-windows-x64.zip` | Windows 10 or 11 (64-bit) |
| **Mac** (Apple Silicon or Intel) | `-macos-universal.zip` | macOS 11 Big Sur or later |
| **Linux** | `-linux-x64.tar.gz` | 64-bit (x86-64), most distributions from 2022 onward |

Every release also contains `SHA256SUMS.txt`, which you can use to [check your download](#check-your-download-optional).

## Install and start

### Windows
1. Unzip the file and open the folder.
2. Double-click **`Tickwright.exe`**.
3. If you see *"Windows protected your PC"*, click **More info → Run anyway**. You only need to do this the first time.
4. Tickwright opens in your web browser. A small console window shows its log; closing that window stops Tickwright.

### Mac
1. Unzip the file and drag **`Tickwright.app`** into **Applications**.
2. Open it. The first time, macOS says it can't check the app. Go to **System Settings → Privacy & Security**, scroll
   down and click **Open Anyway**. You can also right-click the app and choose **Open**.
3. Tickwright opens in your web browser.

<details>
<summary>macOS says the app is “damaged”?</summary>

This happens to unsigned apps downloaded from the internet. Run this once in Terminal, then open the app again:

```bash
xattr -dr com.apple.quarantine /Applications/Tickwright.app
```
</details>

### Linux
```bash
tar -xzf tickwright-*-linux-x64.tar.gz
cd tickwright-*-linux-x64
./tickwright
```
Tickwright opens in your default browser. If it doesn't, open the address shown in the terminal.

### Every system
- Tickwright runs at **http://127.0.0.1:47800**, which is only reachable from your own computer.
- To stop it, click **Quit** in the top bar.
- If you open Tickwright while it's already running, it just brings up the browser tab again.
- Paper trading sessions that were running carry on where they left off the next time you start it.

## What you can do with it

- **Build strategies without code.** Combine indicators (SMA, EMA, RSI, MACD, Bollinger Bands, ATR, SuperTrend, VWAP
  and more), each on its own timeframe, with AND/OR rules. Add stops, targets and trailing stops, and choose how
  positions are sized.
- **Backtest** on downloaded history, with realistic fees and slippage. Results include an equity curve,
  drawdown, a trade list and monthly returns. For crypto, funding payments and liquidation are included.
- **Paper trade on live prices** with virtual money: ₹5,00,000 for India, and 100,000 USDT per crypto venue.
  - You can run a crypto strategy on several venues at once and compare them side by side.
  - Each session gets live P&L, a by-day table and a final report.
- **Risk limits:** daily loss limit with an automatic kill switch, maximum positions, exposure caps, and more.

## Market data

| Market | Account needed? | How to set up |
|---|---|---|
| **Crypto** (Binance, Hyperliquid, Lighter perpetuals) | No | Nothing to set up: it uses public market data |
| **India** (NSE stocks, indices, futures) | Your own **Kotak Neo** account | In Tickwright, go to **Data → India → Connect Kotak Neo** and enter your Trade API token, mobile number, client code, MPIN and TOTP secret. Tickwright then logs in by itself every day. |

Your Kotak details stay on your computer and are only sent to Kotak when Tickwright logs in. Tickwright uses them
**only to read prices**. It never places orders with Kotak, or with any exchange.

## Your data

Everything stays on your computer: strategies, downloaded history, paper sessions, logs and your broker details.
Nothing is uploaded anywhere. Tickwright keeps it all in one folder:

| System | Folder |
|---|---|
| Windows | `%APPDATA%\Tickwright` |
| Mac | `~/Library/Application Support/Tickwright` |
| Linux | `~/.local/share/Tickwright` |

- **Updating:** download the new version and replace the old app. Your data stays where it is.
- **Uninstalling:** delete the app, and delete that folder if you also want to remove your data.

## Check your download (optional)

Compare your file's fingerprint with the matching line in that release's `SHA256SUMS.txt`:

```bash
# Windows (Command Prompt)
certutil -hashfile tickwright-<version>-windows-x64.zip SHA256
# Mac
shasum -a 256 tickwright-<version>-macos-universal.zip
# Linux
sha256sum tickwright-<version>-linux-x64.tar.gz
```

## Questions

<details>
<summary>Why does my computer warn me when I open it?</summary>

Tickwright isn't code-signed yet. Signing needs paid certificates from Apple and Microsoft. The warning only means the
publisher isn't verified. You can check that your download is intact with the checksums above.
</details>

<details>
<summary>Port 47800 is already in use</summary>

Start Tickwright with another port by setting the `IM_PORT` environment variable, for example `IM_PORT=48000`.
</details>

<details>
<summary>Can it place real trades?</summary>

No. Tickwright is a paper-trading and backtesting tool. All trades are simulated on your computer.
</details>

---

<sub>Tickwright is for education and research. It is not investment advice, and past or simulated results do not
guarantee future returns. Market data is provided by the venues and brokers you connect and is subject to their
terms.</sub>
