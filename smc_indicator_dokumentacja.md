# SMC Pro Indicator - Dokumentacja

## Data utworzenia: 2026-01-22

---

## Co zostalo zrobione:

### 1. ORDER BLOCKS (OB)
- Wykrywanie bullish i bearish OB
- System scoringu (max 9 punktow):
  - **SW+ (3pkt)** = Sweep przed OB
  - **DSC+/PRM+ (2pkt)** = Discount/Premium zone
  - **DSP+ (2pkt)** = Duzy displacement
  - **FVG+ (1pkt)** = FVG w poblizu
  - **TR (1pkt)** = Zgodny z trendem
- Wyswietlanie gwiazdek: ★ (3-4pkt), ★★ (4-5pkt), ★★★ (6+pkt)
- Tooltip na hover - pokazuje szczegoly scoringu
- Tylko 1 bullish OB i 1 bearish OB na raz (najlepsze)

### 2. FVG (Fair Value Gap)
- Automatyczne wykrywanie luk cenowych
- Bullish FVG (zielone) i Bearish FVG (czerwone)
- Minimum size % (konfigurowalne)
- Usuwane gdy cena wypelni 50% gapu

### 3. LIQUIDITY
- **liq** - male poziomy plynnosci (swing high/low)
- **EQH** - Equal Highs (grubsza linia)
- **EQL** - Equal Lows (grubsza linia)
- **X** - oznaczenie sweep (plynnosc zebrana)
- Logika: pokazuje tylko NIEZBRANE poziomy
- Gdy cena przebije i zamknie powyzej/ponizej - usuwa poziom

### 4. MAJOR LIQUIDITY
- **$$$ LIQ** - glowna plynnosc (highest/lowest 100 swiec)
- **PDH** - Previous Day High
- **PDL** - Previous Day Low
- Rozowe grube linie - glowne targety smart money

### 5. STRUKTURA RYNKU
- **HH** - Higher High
- **HL** - Higher Low
- **LH** - Lower High
- **LL** - Lower Low
- Auto-detect trendu na podstawie struktury

### 6. BOS/CHoCH
- **NIE DZIALA** - do zrobienia w przyszlosci
- Probowalem rozne podejscia ale zadne nie wykrywalo poprawnie

---

## Ustawienia (inputs):

- Structure Length: 10 (pivot detection)
- Show Structure: true/false
- Show OB: true/false
- Show FVG: true/false
- FVG Min Size %: 0.4
- Show Liquidity: true/false
- Pivot Length (liq): 10
- Kolory: Bullish, Bearish, Liquidity, Major Liquidity

---

## Pliki:

- `/Users/krzysztofpolak/smc_indicator.pine` - glowny kod indicatora

---

## Do zrobienia w przyszlosci:

1. **BOS/CHoCH** - naprawic wykrywanie break of structure
2. **Kill Zones** - sesje London Open, NY Open, Asian
3. **Premium/Discount** - linia 50% range
4. **Multi-timeframe** - OB z wyzszego TF na nizszym
5. **Confluence zones** - gdzie OB + FVG + LIQ sie nakladaja
6. **Breaker Blocks** - gdy OB zawiedzie
7. **Alerty** - powiadomienia na telefon
8. **OTE** - Optimal Trade Entry (Fib 0.618-0.786)

---

## Wazne koncepty SMC (notatki z rozmowy):

### Liquidity vs Support/Resistance
- Tradycyjne S/R: cena ODBIJA od poziomu
- SMC Liquidity: cena PRZEBIJA poziom (sweep), POTEM zawraca
- $$$ LIQ to nie "wsparcie" - to TARGET dla smart money
- Im bardziej oczywisty poziom, tym wieksza plynnosc do zebrania

### Scoring OB - co zwieksza prawdopodobienstwo:
1. Sweep przed OB (najwazniejsze!)
2. OB w discount zone (dla bullish) lub premium zone (dla bearish)
3. Duzy displacement (silny ruch z OB)
4. FVG w poblizu OB
5. Zgodnosc z trendem HTF

### Sweep
- Cena przebija poziom (wicks przez high/low)
- Zamyka z powrotem ponizej/powyzej
- = plynnosc zebrana, potencjalny reversal

---

## Uzywane timeframe'y (user):
- 5 min
- 15 min
- 1H
- 4H
- Daily
- Crypto day trading i krotkie swingi
