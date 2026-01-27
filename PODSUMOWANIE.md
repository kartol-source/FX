# SMC Trading Project - Podsumowanie

## Pliki wskaźników

| Plik | Opis |
|------|------|
| `smc_full.pine` | Główny wskaźnik SMC (aktualnie używany) |
| `smc_indicator.pine` | Oryginalna wersja (backup) |
| `smc_indicator_v2.pine` | Wersja z systemem scoringowym OB |
| `smc_simple.pine` | Uproszczona wersja (tylko structure) |

---

## Funkcje wskaźnika SMC

### Structure (HH/HL/LH/LL)
- Automatyczne wykrywanie swing highs/lows
- Porównanie z poprzednim swingiem
- Zielony = bullish (HH, HL), Czerwony = bearish (LH, LL)

### BOS / CHoCH
- **BOS** (Break of Structure) - kontynuacja trendu
- **CHoCH** (Change of Character) - zmiana trendu

### Order Blocks (OB)
- Bearish OB (czerwony) - strefa sprzedaży
- Bullish OB (zielony) - strefa kupna
- Gwiazdki (★) = siła OB

### Fair Value Gap (FVG)
- Luki cenowe do wypełnienia
- Potencjalne strefy entry

### Liquidity Levels
- **PDH/PDL** - Previous Day High/Low
- **$$$ LIQ** - Major liquidity (silne poziomy)
- **EQH/EQL** - Equal Highs/Lows
- **liq** - Zwykła liquidity

### Sweep Detection (X)
- Oznacza liquidity grab
- Cena wybija poziom i wraca = potencjalne odwrócenie

---

## Strategia TJR (z researchu)

### Multi-Timeframe Approach
```
1H/4H = Bias + Key Levels
15M = Setup identification
5M/1M = Entry execution
```

### Entry Process
1. Zaznacz key levels (session H/L, EQH/EQL, PDH/PDL)
2. Czekaj na sweep liquidity
3. Szukaj BOS confirmation
4. Entry na retracement do OB/FVG
5. SL za structure, TP na kolejnym liquidity level

### Liquidity Hierarchy
1. Session Highs/Lows (najsilniejsze)
2. Equal Highs/Lows
3. Trendline liquidity

### Risk Management
- Max 1% per trade
- Nie przesuwaj SL
- Journal każdy trade

---

## Przykładowy Trade Plan

### SHORT Setup:
```
Warunek: 1H pokazuje bearish structure (LH, LH)

1. Cena idzie do PDH / Bearish OB
2. Czekam na rejection
3. BOS down na 15M/5M
4. Entry przy OB
5. SL: powyżej OB
6. TP: $$$ LIQ / PDL
```

### LONG Setup:
```
Warunek: 1H pokazuje bullish structure (HL, HL)

1. Cena idzie do PDL / Bullish OB
2. Czekam na rejection
3. BOS up na 15M/5M
4. Entry przy OB
5. SL: poniżej OB
6. TP: $$$ LIQ / PDH
```

---

## Źródła wiedzy

### TJR Trades
- YouTube: TJR Trades (750+ videos)
- Strategia: Liquidity Sweep + BOS + OB entry
- Focus: Session analysis, multi-TF

### Crypto Stasiak
- Polski trader/influencer
- Focus: BTC/ETH, on-chain + TA
- Discord: 28k+ członków

### ICT (Inner Circle Trader)
- Michael J. Huddleston
- Koncepty: OTE, Kill Zones, SMT Divergence
- YouTube: darmowe materiały

---

## Kluczowe koncepty SMC/ICT

| Koncept | Opis |
|---------|------|
| **Liquidity** | Pending orders (stop lossy) powyżej highs / poniżej lows |
| **Sweep** | Cena wybija liquidity i wraca |
| **BOS** | Break of Structure - przebicie poprzedniego swing |
| **CHoCH** | Change of Character - pierwsza zmiana struktury |
| **OB** | Order Block - ostatnia świeca przed ruchem |
| **FVG** | Fair Value Gap - luka cenowa (3 świece) |
| **OTE** | Optimal Trade Entry - Fib 61.8%-79% |
| **Kill Zone** | Godziny największej aktywności (London/NY open) |
| **SMT** | Smart Money Technique - divergence między skorelowanymi assets |

---

## Ustawienia wskaźnika

```
Pivot Length: 5 (dla 15M)
Structure: ON
Order Blocks: ON
FVG: ON
Liquidity: ON
```

---

## Do zrobienia (opcjonalnie)

- [ ] Session Highs/Lows (auto Asia/London/NY)
- [ ] Kill Zones (podświetlenie godzin)
- [ ] Alerts (powiadomienia przy sweep+BOS)
- [ ] Multi-TF Dashboard
- [ ] Trading Journal template

---

## Notatki

- Nie wchodzić bez BOS confirmation
- 1H dla bias, 15M dla entry
- Cierpliwość > ilość trades
- Journal każdy trade

---

*Ostatnia aktualizacja: 2026-01-23*
