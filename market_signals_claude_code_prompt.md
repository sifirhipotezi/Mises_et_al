# MARKET SIGNALS — v1 alpha implementation prompt

build a complete browser game as a single `index.html` file. no frameworks, no build tools, no dependencies. vanilla HTML + CSS + JS (ES6+). everything inline. the file should be self-contained and deployable by opening it in any modern browser.

---

## WHAT THIS GAME IS

a strategy/management game about allocating scarce industrial inputs across competing uses. the player runs a manufacturing board. each round they have a stock of inputs (steel, rubber, electronics, labor) and must decide: build cars for dealers, or let outside sectors (hospitals, defense, telecom, construction, transit) buy those inputs instead.

the game has two modes played sequentially on the same seed:
1. **blind mode**: outside demand for inputs is hidden. player sees only vague pressure levels.
2. **revealed mode**: exact outside bids for each input are shown. player replays the same 6 rounds.

the pedagogical point: the same economy feels radically easier once you can see what inputs are worth in their alternative uses. that difference IS the game's thesis.

---

## TECH REQUIREMENTS

- single HTML file, all CSS and JS inline
- no external dependencies (no react, no chart libraries, no npm)
- load fonts from google fonts: use 'IBM Plex Mono' for numbers/data, 'Instrument Sans' for UI text. fallback to system monospace/sans-serif.
- desktop-first, but don't break on mobile
- all game state in a single JS object
- seeded PRNG (mulberry32) so blind and revealed modes produce identical hidden values

```javascript
function mulberry32(seed) {
  return function() {
    seed |= 0; seed = seed + 0x6D2B79F5 | 0;
    let t = Math.imul(seed ^ seed >>> 15, 1 | seed);
    t = t + Math.imul(t ^ t >>> 7, 61 | t) ^ t;
    return ((t ^ t >>> 14) >>> 0) / 4294967296;
  };
}
```

---

## AESTHETIC DIRECTION

**industrial bureaucratic minimalism.** dark backgrounds, high-contrast data, the feel of a classified planning document crossed with a bloomberg terminal.

- background: very dark desaturated blue-black (#08090d)
- primary text: off-white (#d4d4d8)
- secondary text: muted steel (#71717a)
- accent: muted amber (#d4973b) for important numbers, warnings, highlights
- positive values: desaturated green (#4ade80)
- negative values / losses: muted red (#f87171)
- panels: slightly lighter than background (#111318) with subtle 1px borders (#1e1e2a)
- no gradients, no shadows, no rounded corners larger than 4px. keep it flat and utilitarian.
- monospace for all numbers. proportional for labels and prose.
- use CSS custom properties for the full palette so it's easy to tweak.

the mood should be: you are sitting in a ministry office at 2am staring at allocation tables, chain-smoking, and trying to figure out whether electronics should go to hospitals or sedans. not fun-colorful. tense-functional.

---

## GAME CONSTANTS

### inputs (4 types)

```javascript
const INPUTS = {
  steel:       { name: 'Steel',       icon: '▮', startStock: 25, restockPerRound: 18, carryoverRate: 0.5 },
  rubber:      { name: 'Rubber',      icon: '●', startStock: 20, restockPerRound: 14, carryoverRate: 0.5 },
  electronics: { name: 'Electronics', icon: '⚡', startStock: 10, restockPerRound: 7,  carryoverRate: 0.5 },
  labor:       { name: 'Labor',       icon: '⛏', startStock: 40, restockPerRound: 30, carryoverRate: 0.0 }  // use-it-or-lose-it
};
```

carryover: at round end, unused inputs carry to next round but are CAPPED at `carryoverRate × restockPerRound`. labor does not carry over at all (resets to restockPerRound each round). this prevents hoarding as a strategy.

### outputs (3 car types)

```javascript
const PRODUCTS = {
  economy: {
    name: 'Economy Car',
    recipe: { steel: 3, rubber: 2, electronics: 1, labor: 4 }
  },
  sedan: {
    name: 'Family Sedan',
    recipe: { steel: 4, rubber: 2, electronics: 2, labor: 5 }
  },
  van: {
    name: 'Delivery Van',
    recipe: { steel: 5, rubber: 3, electronics: 1, labor: 6 }
  }
};
```

### outside sectors (5)

these compete for the player's inputs by submitting bids each round.

```javascript
const SECTORS = [
  { id: 'hospital',     name: 'Hospital Authority',    primaryInput: 'electronics', secondaryInput: 'steel' },
  { id: 'telecom',      name: 'Telecom Board',         primaryInput: 'electronics', secondaryInput: 'labor' },
  { id: 'defense',      name: 'Defense Contractor',    primaryInput: 'electronics', secondaryInput: 'steel' },
  { id: 'construction', name: 'Construction Bureau',   primaryInput: 'steel',       secondaryInput: 'labor' },
  { id: 'transit',      name: 'Transit Agency',        primaryInput: 'rubber',      secondaryInput: 'steel' }
];
```

---

## ROUND DATA GENERATION (seeded)

each round's data is generated from the seed at game start. generate ALL 6 rounds upfront and store them. this guarantees blind and revealed modes use identical data.

### dealer orders (fixed prices, variable quantities)

each round, dealers want to buy some quantity of each product at a fixed price. the player cannot negotiate prices. prices are constant across all 6 rounds. quantities vary slightly per round (seeded).

```
base dealer prices (constant):
  economy car: $8,200
  family sedan: $11,500
  delivery van: $13,800

base dealer quantities per round (vary ±1-2 via seed):
  economy car: 3-5
  family sedan: 2-4
  delivery van: 1-3
```

the player can build UP TO the dealer quantity. if they build more than dealers want, excess is unsold (wasted — no inventory carry for finished goods in alpha).

### outside bids for inputs

each round, generate 4-7 outside bids from the sectors. each bid specifies:
- sector name
- input type
- quantity wanted (1-6 units)
- price per unit

bid prices should be generated from base ranges with per-round seeded variation:

```
electronics bids: $1800 - $3500 per unit (high value, scarce)
steel bids:       $800 - $1600 per unit
rubber bids:      $500 - $1100 per unit
labor bids:       $300 - $700 per unit
```

IMPORTANT: calibrate bids so that sometimes the outside bid value EXCEEDS the marginal value of using that input in car production, and sometimes it doesn't. this is critical. if outside bids are always lower than car production value, there's no dilemma. if they're always higher, the player should never build cars. the sweet spot is: roughly 40-60% of the time, at least one input would be better sold externally than used in the marginal car.

to calculate whether this balance holds: the "internal value" of 1 unit of electronics used in a sedan is roughly (sedan price / total recipe cost in input units) × 1 unit. but since the player doesn't know input prices, they can't do this calc in blind mode. in revealed mode, they can.

generate bids such that in each round:
- at least 2 bids are clearly worth fulfilling over marginal car production
- at least 2 bids are clearly not worth it
- 1-3 bids are ambiguous / close calls

this creates genuine decision tension every round.

### demand shocks

at rounds 3 and 5, apply a demand shock:
- round 3: one input's outside bids spike 40-80% (which input is seed-determined)
- round 5: one product's dealer quantity drops by 2 AND one input's bids spike

these shocks invalidate whatever heuristic the player has built up.

### pressure hints (for blind mode)

for each input, compute a "pressure level" from the total outside bid volume and average bid price:
- if total bid value > 2× restock value → "critical"
- if total bid value > 1.2× restock value → "high"  
- if total bid value > 0.6× restock value → "moderate"
- else → "low"

also generate one qualitative flavor hint per round (seeded from a pool):

```javascript
const HINT_POOL = [
  { trigger: 'electronics_high', text: 'Hospital procurement offices report unusual equipment stress.' },
  { trigger: 'electronics_high', text: 'Defense ministry flagged electronics as priority acquisition.' },
  { trigger: 'steel_high', text: 'Construction tenders for steel appear aggressive this period.' },
  { trigger: 'steel_low', text: 'Infrastructure spending reportedly paused. Steel demand may soften.' },
  { trigger: 'rubber_high', text: 'Transit maintenance requests for rubber compounds are rising.' },
  { trigger: 'rubber_low', text: 'Tire inventory reports suggest rubber pressure is easing.' },
  { trigger: 'labor_high', text: 'Multiple sectors competing for skilled labor this period.' },
  { trigger: 'shock', text: 'Market conditions shifted unexpectedly. Previous assumptions may not hold.' },
  { trigger: 'general', text: 'Outside procurement activity appears elevated across several inputs.' },
  { trigger: 'general', text: 'Sector memos suggest moderate competition for key materials.' },
];
```

pick 1-2 relevant hints per round based on actual bid state. hints should be CORRELATED with reality but not precise.

---

## ROUND FLOW

### phase 1: BRIEFING (read-only)

show the player:
- current round number (e.g., "ROUND 3 / 6")
- current mode ("BLIND ALLOCATION" or "REVEALED MARKET")
- available input stocks (after restock and carryover)
- dealer orders for this round (product, quantity wanted, price per unit)
- if blind mode: pressure levels per input + flavor hint
- if revealed mode: full outside bid table per input (sector, quantity, price)
- if round > 1: last round's results summary (compact)

### phase 2: ALLOCATION (player interaction)

the player sets production quantities for each product:
- economy car: [number input, 0 to max feasible]
- family sedan: [number input, 0 to max feasible]  
- delivery van: [number input, 0 to max feasible]

as the player adjusts quantities, show in REAL TIME:
- total inputs required (sum of all recipes × quantities)
- remaining inputs after production
- warning if any input is overallocated (red highlight, disable confirm button)
- in revealed mode ONLY: show the implied opportunity cost — i.e., the total value of outside bids that would be displaced by using those inputs internally

the player can also set all quantities to 0 (build nothing, sell everything externally). this should be a valid and sometimes optimal strategy.

**confirm button**: locks in the allocation. cannot be undone.

### phase 3: RESOLUTION (automatic, animated)

compute in order:

1. **internal production**: consume inputs per recipes. produce finished goods.
2. **dealer sales**: sell finished goods up to dealer order quantities. revenue = units sold × dealer price.
3. **external sales**: remaining unused inputs are sold to outside bidders, highest bid first, until stock runs out or all bids filled. revenue = sum of filled bids.
4. **waste**: any inputs left after external sales have no value this round. they carry over per carryover rules.

show an animated resolution sequence:
- production line: "produced X economy cars, Y sedans, Z vans"
- dealer sales: "sold X economy @ $8,200 = $..." (tick up)
- external sales: list each filled bid ("Hospital Authority bought 4 electronics @ $2,500 = $10,000")
- total round revenue with animated counter

### phase 4: POSTMORTEM

this is the most important screen. it must explain WHY the player's allocation was good or bad.

compute and display:

#### a. round score
```
car sales revenue:        $XX,XXX
external input sales:     $XX,XXX
total revenue:            $XX,XXX
```

#### b. benchmark score
the best feasible allocation for this round. compute by brute-force or greedy:
- enumerate reasonable production combinations (given input stocks)
- for each combination, calculate: car revenue + external sales of remaining inputs
- pick the combination with highest total revenue
- show its revenue as the benchmark

```
benchmark revenue:        $XX,XXX
your revenue:             $XX,XXX
gap:                      -$X,XXX
```

#### c. opportunity cost breakdown
for each product the player built, show the opportunity cost of the inputs used:

```
each family sedan consumed:
  4 steel  — displaced outside bids worth $4,800
  2 rubber — displaced outside bids worth $1,600
  2 electronics — displaced outside bids worth $5,400
  5 labor — displaced outside bids worth $2,500
  total input opportunity cost: $14,300
  sold for: $11,500
  net value vs external sale: -$2,800  ← you lost money building this
```

in BLIND mode: show this breakdown AFTER the round but WITHOUT the specific bid prices. instead say:
```
each family sedan consumed inputs that outside sectors valued at approximately $14,300.
you sold it for $11,500.
net value vs releasing inputs: -$2,800
```

in REVEALED mode: show the full itemized breakdown as above.

#### d. qualitative postmortem (1-3 sentences)

generate a plain-language explanation of the biggest mistake or best decision. examples:

- "electronics were the scarcest input this round. using 2 for sedans displaced hospital bids worth $5,400. the sedan only earned $11,500 total — less than releasing all its inputs would have yielded."
- "building economy cars was your best move. their low electronics demand avoided displacing high-value outside bids."
- "you correctly identified that van production was worthwhile despite high steel demand — dealer prices exceeded total opportunity cost."
- "building nothing and selling all inputs externally would have earned $X more this round."

#### e. cumulative tracker
show running totals across all rounds:
```
cumulative revenue:    $XXX,XXX
cumulative benchmark:  $XXX,XXX
cumulative gap:        -$XX,XXX
efficiency:            XX%
```

---

## GAME FLOW

### 1. title screen

```
MARKET SIGNALS

you run a manufacturing board.
you have steel, rubber, electronics, and labor.

dealers want cars. outside sectors want your inputs.
you must decide who gets what.

in the first run, you won't see what outsiders are offering.
in the second run, you will.

the difference is the lesson.

[ START BLIND RUN ]
```

minimal, centered, dark background. the title should be in a large monospace font. the description in a smaller proportional font. the button is amber/highlighted.

### 2. blind run (6 rounds)

play through 6 rounds in blind mode. pressure levels shown, bids hidden. postmortem shows aggregate opportunity cost but not itemized bids.

after round 6, show BLIND RUN SUMMARY:
```
BLIND RUN COMPLETE

total revenue:       $XXX,XXX
benchmark revenue:   $XXX,XXX
efficiency:          XX%

you allocated inputs across 6 rounds without seeing what outside sectors were willing to pay.

now replay the same economy with full bid visibility.

[ START REVEALED RUN ]
```

### 3. revealed run (same 6 rounds, same seed)

replay with identical data. now outside bids are fully visible. postmortem shows itemized opportunity costs. the player should perform significantly better.

### 4. final comparison screen

after round 6 of revealed run, show the FULL COMPARISON:

```
MARKET SIGNALS — FINAL REPORT

                    BLIND       REVEALED    BENCHMARK
round 1             $XX,XXX     $XX,XXX     $XX,XXX
round 2             $XX,XXX     $XX,XXX     $XX,XXX
round 3             $XX,XXX     $XX,XXX     $XX,XXX
round 4             $XX,XXX     $XX,XXX     $XX,XXX
round 5             $XX,XXX     $XX,XXX     $XX,XXX
round 6             $XX,XXX     $XX,XXX     $XX,XXX
─────────────────────────────────────────────────────
TOTAL               $XXX,XXX    $XXX,XXX    $XXX,XXX
efficiency          XX%         XX%         100%

improvement from price visibility: +$XX,XXX (+XX%)
```

below the table, show a brief thesis statement:

```
with 4 inputs and 5 outside sectors, visible factor bids improved
your allocation by XX%.

the real economy has millions of inputs and billions of competing uses.

the calculation problem is not a thought experiment.
you just played it.
```

then:
```
[ PLAY AGAIN (new seed) ]
```

---

## BENCHMARK CALCULATOR

the benchmark (best feasible allocation) should be computed per round as follows:

1. enumerate all possible production combinations: for each product, try quantities from 0 to max feasible (limited by inputs and dealer orders). since there are only 3 products with small quantities, the total combinations are small enough to brute-force (probably < 500 combinations per round).

2. for each combination:
   a. check input feasibility (does not exceed stocks)
   b. calculate car revenue (units × dealer price, capped at dealer order qty)
   c. calculate remaining inputs after production
   d. calculate external revenue: for each remaining input unit, sell to highest unfilled outside bid
   e. total = car revenue + external revenue

3. pick the combination with highest total. that's the benchmark.

this should run in <50ms per round. no optimization needed.

---

## REVEALED MODE: OPPORTUNITY COST DISPLAY

in revealed mode, when the player adjusts production quantities, show a LIVE opportunity cost panel:

```
IMPLIED OPPORTUNITY COST OF CURRENT PLAN

inputs consumed:
  steel: 12 units → displaces bids worth $14,400
  rubber: 7 units → displaces bids worth $6,300
  electronics: 4 units → displaces bids worth $11,200
  labor: 15 units → displaces bids worth $7,500

total opportunity cost: $39,400
expected car revenue:   $43,700
net value of building:  +$4,300

[vs selling everything: external revenue would be $41,200]
```

this panel updates in real time as the player changes quantities. it makes the tradeoff calculation TRIVIALLY EASY — which is the point. the same problem that was agonizing in blind mode becomes a simple comparison with prices.

the displaced bid calculation: sort all outside bids for each input by price descending. the first N units consumed internally displace the top N bids. sum those displaced bid values.

---

## UI DETAIL

### layout

use CSS grid. three-column layout on desktop, single-column stack on mobile.

```
┌──────────────┬──────────────────────────┬─────────────────┐
│              │                          │                 │
│   BRIEFING   │     ALLOCATION PANEL     │   INPUT STOCKS  │
│   & HINTS    │                          │   & BIDS        │
│              │  [product]  [qty] [cost] │                 │
│  round info  │  [product]  [qty] [cost] │  steel: 18      │
│  dealer      │  [product]  [qty] [cost] │  rubber: 14     │
│  orders      │                          │  electronics: 7 │
│  hints/bids  │  total inputs needed:    │  labor: 30      │
│              │  remaining after build:  │                 │
│              │                          │  [bid table     │
│              │  [ CONFIRM ALLOCATION ]  │   or pressure   │
│              │                          │   indicators]   │
├──────────────┴──────────────────────────┴─────────────────┤
│                                                           │
│   RESULTS / POSTMORTEM / CUMULATIVE TRACKER               │
│                                                           │
└───────────────────────────────────────────────────────────┘
```

### allocation panel detail

for each product, show a row:

```
ECONOMY CAR                              qty: [  3  ] [+] [-]
recipe: 3▮ 2● 1⚡ 4⛏                    revenue: $24,600
dealer wants: up to 4 @ $8,200          (builds 3, sells 3)
```

the qty input should be a number field with +/- buttons. constrain to 0 through min(dealer order qty, max producible from current stocks).

below the product rows, show:

```
INPUTS REQUIRED          REMAINING AFTER BUILD
▮ Steel:       12/18     ▮ Steel:       6
● Rubber:       7/14     ● Rubber:      7
⚡ Electronics:  4/7      ⚡ Electronics: 3
⛏ Labor:       15/30     ⛏ Labor:      15
```

if any input is overallocated, highlight that row in red and disable the confirm button.

### bid table (revealed mode)

in the right panel, show outside bids grouped by input:

```
⚡ ELECTRONICS — outside bids
  Defense Contractor    2 units @ $3,100  = $6,200
  Hospital Authority    3 units @ $2,500  = $7,500
  Telecom Board         1 unit  @ $2,200  = $2,200

▮ STEEL — outside bids
  Construction Bureau   5 units @ $1,200  = $6,000
  Transit Agency        3 units @ $950    = $2,850

● RUBBER — outside bids
  Transit Agency        4 units @ $800    = $3,200

⛏ LABOR — outside bids
  Construction Bureau   6 units @ $550    = $3,300
  Telecom Board         4 units @ $400    = $1,600
```

sort bids by price descending within each input. highlight bids that would be DISPLACED by the player's current allocation (i.e., the top N bids where N = units consumed internally). displaced bids should have a strikethrough or dimmed style with a "displaced" label.

### pressure indicators (blind mode)

replace the bid table with:

```
⚡ ELECTRONICS — demand pressure: ■■■■□ CRITICAL
▮ STEEL       — demand pressure: ■■■□□ HIGH
● RUBBER      — demand pressure: ■■□□□ MODERATE
⛏ LABOR       — demand pressure: ■■■□□ HIGH

sector memo:
"Hospital procurement offices report unusual electronics stress.
 Multiple sectors competing for skilled labor this period."
```

use filled/empty squares for the pressure bar. color-code: critical = red, high = amber, moderate = default, low = green.

### postmortem panel

slides up from the bottom after resolution. show the results, benchmark comparison, opportunity cost breakdown, and qualitative explanation. use a tab or accordion if needed for space.

the qualitative postmortem text should be generated programmatically:

```javascript
function generatePostmortem(roundData, playerAllocation, benchmark) {
  const lines = [];
  
  // find biggest mistake
  const gap = benchmark.revenue - playerAllocation.totalRevenue;
  if (gap < 500) {
    lines.push('Strong allocation this round. You were within $' + gap + ' of the benchmark.');
  } else {
    // identify which product was most wasteful
    // (product where input opportunity cost > revenue)
    // or which input was most misallocated
    // generate specific explanation
  }
  
  // identify scarcest input (highest avg bid price)
  // identify most displaced value
  // etc.
  
  return lines;
}
```

make these explanations SPECIFIC. not "you could have done better" but "building 2 sedans consumed 4 electronics that hospitals valued at $10,000. the sedans earned $23,000 total but their inputs were worth $27,400 externally. net loss: $4,400."

### animations

- number counters: when revenue appears, animate from 0 to final value over ~800ms. use requestAnimationFrame.
- panel transitions: postmortem panel slides up with a CSS transition (transform + opacity, 300ms ease-out)
- mode indicator: "BLIND ALLOCATION" in amber, "REVEALED MARKET" in green. subtle pulse animation on mode text.
- displaced bids in revealed mode: when player changes qty, displaced bids fade to 40% opacity with a strikethrough animation.
- round transition: brief fade between rounds.

keep animations tasteful and fast. this is a planning game, not a slot machine.

### responsive behavior

on screens < 900px wide, stack the three columns vertically: briefing on top, allocation in middle, stocks/bids at bottom. postmortem stays at bottom. everything should remain usable on a tablet.

---

## IMPORTANT IMPLEMENTATION NOTES

1. **generate all round data at game start.** store it in an array of 6 round objects. both blind and revealed modes read from the same array. the seed is set once and never changes during a game.

2. **the benchmark calculator must be correct.** this is the credibility of the game. if the benchmark claims an allocation earns $X, it must actually be feasible given the input stocks and dealer orders. brute-force enumerate all valid production combos — the search space is small enough.

3. **opportunity cost calculation must be precise.** when computing "displaced bids," sort all bids for each input by price descending. the top N bids (where N = units consumed internally) are the displaced ones. sum their values. this is the true opportunity cost.

4. **the comparison screen is the climax.** spend extra effort making it clear and impactful. the round-by-round table showing blind vs revealed vs benchmark, with the final efficiency percentages, is the entire thesis of the game condensed into one screen.

5. **do not add features not in this spec.** no sound, no settings, no save/load, no tutorials beyond the title screen text, no intermediate goods, no output pricing, no political systems, no campaign mode. those are all v2+.

6. **the game should be playable in 15-20 minutes total** (6 rounds blind + 6 rounds revealed + reading postmortems). if rounds feel too long, the UI needs streamlining, not the game needs shortening.

7. **test with this scenario:** if the player builds maximum cars every round in blind mode, they should score roughly 40-60% of benchmark. if they build nothing and sell everything externally, they should score roughly 50-70% of benchmark. the optimal strategy is always a MIX of building some cars and selling some inputs. tune the bid ranges and dealer prices to ensure this.

8. **the qualitative postmortem must never be generic.** every postmortem should reference specific products, specific inputs, specific sectors, and specific dollar amounts. "you could have done better" is a bug. "building 2 vans consumed 6 labor that construction valued at $3,300, while the vans only earned $1,200 more than releasing their total inputs" is correct.

---

## FILE STRUCTURE

single file: `index.html`

internal structure:
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Market Signals</title>
  <link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500;600&family=Instrument+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    /* all CSS here — use custom properties for the color palette */
  </style>
</head>
<body>
  <!-- all HTML here — screens managed by showing/hiding sections -->
  <script>
    // all JS here — game engine, UI updates, animations
  </script>
</body>
</html>
```

manage screens (title, game round, postmortem, run summary, final comparison) by toggling visibility of section elements. no routing needed.

---

build the complete working game. focus on getting the core loop airtight: allocation → resolution → postmortem → next round. the postmortem quality and the final comparison screen are the two most important things to get right. everything else is scaffolding for those two moments.
