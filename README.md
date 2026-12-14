# Trading Desk — 3 Apps

Sab kuch browser me chalta hai. Koi server, koi login, koi API nahi.

---

## Apps

| File | Kaam | Kab kholna |
|---|---|---|
| `Nifty-One-Desk.html` | NIFTY — FII data, gap, playbook, levels, confluence | Shaam (FII data) + subah |
| `Multi-Asset-Desk.html` | BTC · ETH · GOLD — levels + confluence + sizing | Trade time |
| `Paper-Trade-Journal.html` | Sab trades — punch, P&L, stats | Trade time + 3:30 |

---

## Install (ek baar)

### GitHub Pages pe (permanent link)

1. github.com → **New repository** → naam `desk` → **Public** → Create
2. **Add file → Upload files** → teeno `.html` upload → **Commit**
3. **Settings → Pages** → Source: `Deploy from a branch` → Branch: **main** → **/(root)** → **Save**
4. 2 min baad link:
   ```
   https://<username>.github.io/desk/Nifty-One-Desk.html
   https://<username>.github.io/desk/Multi-Asset-Desk.html
   https://<username>.github.io/desk/Paper-Trade-Journal.html
   ```

### Phone / tablet pe

1. Link Chrome me kholo
2. **⋮ menu → Add to Home screen**
3. App ki tarah ek tap me khulega

**Zaroori:** teeno app **same browser** me kholo (Chrome se Chrome). Data browser ke andar save hota hai.

---

## Roz ka flow

```
SHAAM (7 baje ke baad)
  Nifty-One-Desk → FII tab → 6 rows ke 12 number bharo
                 → Gap tab → gap % daalo

SUBah (9:15)
  Nifty-One-Desk → Levels tab → price daalo → BUY/SELL/NO TRADE
                 → Confluence tab → 6-8 tap
                 → Final dekho

TRADE (BTC/ETH/GOLD)
  Multi-Asset-Desk → asset select karo
                   → price daalo → zone result
                   → taps → confluence
                   → Final: GO / WAIT
                   → "Journal me note karo" → copy

  Paper-Trade-Journal → Punch tab → entry/SL/target → OPEN
                      → Exit pe price → CLOSE

3:30
  Paper-Trade-Journal → Stats → win rate, PF, avg R, drawdown

SUNDAY
  Dono desk → Backup (.json) → Drive me daalo
```

---

## Rules (paper trading ke liye bhi)

1. **Max 2 trade/din** — 2 ho gaye to band
2. **Level pe hi entry** — beech me NO TRADE
3. **SL level ke bahar** — 20+ points (Nifty), 250+ (BTC)
4. **Ek loss = 15 min break**
5. **Bina note ke trade nahi** — setup likho
6. **Range day = option buy band**

---

## Backup (har hafte)

Dono desks me **Backup** button hai. `.json` file download hogi.

**Kyun zaroori:** browser data clear, phone change, ya file delete = data gaya.

**Restore** se sab wapas aata hai.

---

## Kya mat karo

- ❌ Purani files (`Nifty-Level-Desk.html`, `Nifty-Trade-Card.html`) — delete kar do, One Desk me sab hai
- ❌ GitHub pe password, API key, client ID, personal info — kabhi mat daalo
- ❌ Kisi aur ka bheja hua link — sirf apna bookmark kholo
- ❌ Data ko kabhi `Nifty-FII-Test.xlsx` (Google Sheet) me manually copy — zaroorat nahi

---

## Security

| Check | Status |
|---|---|
| External network calls | ❌ Zero |
| Forms (data bhejne ka raasta) | ❌ Zero |
| External scripts / analytics | ❌ Zero |
| Camera / location / notification permission | ❌ Zero |
| Data kahan | Aapke browser ke localStorage me |

**GitHub pe sirf app hai, aapka data nahi.**

GitHub account pe **2FA on karo** — ye 99% risk khatam kar deta hai.

---

## Sizing reality (yaad rakhna)

| Asset | 1 unit ka risk | ₹400 budget me? |
|---|---|---|
| **BTC** | 0.001 × SL | ✅ Haan (fractional) |
| **ETH** | 0.01 × SL | ✅ Haan (fractional) |
| **GOLD** | 0.01 × SL | ✅ Haan (fractional) |
| **NIFTY** | 65 × SL | ❌ Nahi (lot fixed) |

**₹20k capital pe crypto/gold realistic hain. Nifty options nahi.**
Nifty ke liye ₹80k+ capital chahiye — tab tak paper trade.
