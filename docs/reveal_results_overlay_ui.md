# Reveal results overlay ("RESULTS ARE IN" → "PREDICTION SETTLED")

This overlay plays when a player reveals a finished match quiz they had locked in. It marks each answer right or wrong one at a time while the XP adds up, then shows a summary with a **CONTINUE** button.

The result is worked out and saved **before** the overlay opens, including any contest prize. The overlay only reveals it.

---

## 1. How it opens

| Trigger | Result |
|---|---|
| A **REVEAL RESULTS** card in the Matches feed | Opens the quiz page `/matches/{id}/predict/{quizId}` |
| The **REVEAL RESULTS** button at the bottom of that page | Settles the quiz and opens this overlay |
| Locking a quiz whose match has already finished and been scored | The overlay opens straight after the "PREDICTION LOCKED" moment ends |

The button only shows when the match is **finished**, every question has a result, and the player's entry is **locked**, not yet settled.

### REVEAL RESULTS button (bottom of the quiz page)

| Property | Value |
|---|---|
| Dock | Padding 20px 16px, and at the bottom `22px + 78px + safe area` (to clear the floating bottom bar) |
| Button | Full width, at least **46px** tall, cyan `#5cdfff` fill, no border |
| Shape | Cut corners: **12px** at top-left and bottom-right, **3px** at top-right and bottom-left |
| Text | `REVEAL RESULTS`, Orbitron 900, **11px**, letter spacing .1em, `#081019`, centred |
| Hover | Brightness 108% and lifts 1px (150ms) |

```css
--clip-compact-hud: polygon(12px 0, calc(100% - 3px) 0, 100% 3px, 100% calc(100% - 12px),
                            calc(100% - 12px) 100%, 3px 100%, 0 calc(100% - 3px), 0 12px);
```

---

## 2. Overlay shell

| Property | Value |
|---|---|
| Position | Covers the quiz area: `position: absolute; inset: 0`, z-index 6. From **1024px** wide it covers the whole screen: `position: fixed`, z-index 60. |
| Fill | Page colour `#0d111a` at **92%** |
| Layout | A grid centring one column, with 24px padding |
| Column ("sheet") | Up to **460px** wide, full width below that, **14px** gaps, text left-aligned |
| Role | `dialog`, labelled "Prediction settled" |
| Other celebrations | While the overlay is open it holds the screen, so other full-screen moments (for example a streak celebration) wait until it closes |

The overlay has two stages: the **count**, where rows reveal one at a time, then the **summary**.

---

## 3. Stage 1: the count

```
┌────────────────────────────────────────────┐
│               RESULTS ARE IN               │  20px white
│               FRA vs ENG                   │  12px muted
│      SETTLING 4 FUTURES  ·  +90 XP         │  12px muted, XP gold
│                                            │
│ ┌────────────────────────────────────────┐ │
│ │[Q1] Predict the full-time score   ✓ +60│ │  green row
│ │     2 - 1                              │ │
│ └────────────────────────────────────────┘ │
│ ┌────────────────────────────────────────┐ │
│ │[Q2] Which team will win…   ⚡  ✓   +30 │ │  green, boosted
│ │     France                             │ │
│ └────────────────────────────────────────┘ │
│ ┌────────────────────────────────────────┐ │
│ │[Q3] Both teams will score…     ✕    0  │ │  red row
│ │     False → True                       │ │
│ └────────────────────────────────────────┘ │
│                                            │
│                TAP TO SKIP                 │  12px muted
└────────────────────────────────────────────┘
```

(Example values for illustration.)

### Header

| Line | Design |
|---|---|
| `RESULTS ARE IN` | Orbitron 900, **20px**, letter spacing .12em, **white**, centred |
| `FRA vs ENG` | The two teams' short names. Space Grotesk, **12px**, muted `#90a1b9`. |
| `SETTLING 4 FUTURES  ·  +90 XP` | 12px muted, with the count in tabular figures. The `+90 XP` part is **bold gold** `#fdc700`, tabular. |
| Spacing | 4px between lines, all centred |

### Verdict list

| Property | Value |
|---|---|
| List | 8px gaps, up to **42vh** tall, then scrolls |
| Row | Items centred, **10px** gaps, padding 9px 10px, square corners |
| Row colour | Right answer: green `#05df72`. Wrong answer: red `#ff4d4d`. |
| Row border | 1px, row colour at 40% (green `#0a633d`, red `#6e292e`) |
| Row fill | Row colour at 8% over `#0f172b` (green `#0e2731`, red `#221b2e`) |
| Entrance | Each row fades in and rises **10px** over 320ms, `cubic-bezier(.22, 1, .36, 1)` |

Row contents, left to right:

| Part | Design |
|---|---|
| Number `Q1` | **30 × 30px** box with a 1px border and text in the row colour, cyan at 14% fill. Orbitron 900, **10px**. |
| Question | Fills the row. Space Grotesk 700, **12px**, white, one line cut off with "…". |
| Answer | 2px below. Space Grotesk, **10px**, muted. Right: the player's pick (`2 - 1`). Wrong: `pick → right answer` (`False → True`). |
| Boost | Only if the player boosted this question: a 14px gold ⚡ bolt |
| Mark | 16px ✓ (right) or ✕ (wrong), in the row colour |
| XP | `+60` when right, `0` when wrong. Orbitron 900, **11px**, row colour, tabular. |

### `TAP TO SKIP`

Space Grotesk, **12px**, muted, centred, under the list.

### Timing

| Moment | When (4 questions) |
|---|---|
| Header alone | 0ms |
| Row Q1 | **1100ms** |
| Row Q2 | 1920ms (+820ms) |
| Row Q3 | 2740ms |
| Row Q4 | 3560ms |
| Summary | **4380ms** (820ms after the last row) |

In general: row *k* appears at `1100 + (k − 1) × 820` ms, and the summary at `1100 + n × 820` ms.

**XP in the header:** each row's XP is added when the **next** row appears, so the header trails one row behind. With 4 rows it shows `+0` while Q1 is on screen, then adds Q1 when Q2 lands, and so on. The last row's XP first shows in the summary total.

**Skipping:** tapping or clicking anywhere on the overlay during the count jumps straight to the summary.

---

## 4. Stage 2: the summary

```
┌────────────────────────────────────────────┐
│               PERFECT QUIZ                 │  gold if all right,
│              4 / 4 CORRECT                 │  else PREDICTION SETTLED (white)
│                                            │
│ ┌────────────┐ ┌────────────┐ ┌──────────┐ │
│ │ XP EARNED  │ │  CORRECT   │ │  FIELD   │ │  8px labels
│ │   +150     │ │    4/4     │ │    6     │ │  15px values
│ └────────────┘ └────────────┘ └──────────┘ │
│                                            │
│ ┌────────────────────────────────────────┐ │  (contest only)
│ │         🏆 SCORELINE CONTEST           │ │
│ │          FINISHED #1 OF 6              │ │
│ │        🪙 +2000 OZ CREDITED            │ │
│ └────────────────────────────────────────┘ │
│                                            │
│          YOU BEAT 80% OF PREDICTORS        │  cyan
│                                            │
│ ┌╱──────────────── CONTINUE → ─────────╲┐  │  cyan button
└────────────────────────────────────────────┘
```

### Header

| Line | Design |
|---|---|
| Title | `PERFECT QUIZ` in **gold** `#fdc700` when every answer is right. Otherwise `PREDICTION SETTLED` in **white**. Orbitron 900, **20px**, letter spacing .12em, centred. |
| `4 / 4 CORRECT` | Space Grotesk, **12px**, muted, tabular, centred, 4px below |

### Totals

A grid of 3 equal cells, 8px apart.

| Property | Value |
|---|---|
| Cell | Padding 9px, 1px `#314158` border, `#0f172b` fill, centred, square corners |
| Label | Orbitron 900, **8px**, letter spacing .12em, muted |
| Value | 4px below. Orbitron 900, **15px**, tabular. |

| Cell | Value | Colour |
|---|---|---|
| `XP EARNED` | `+150`: the sum of each right answer's XP (boosted) | Gold `#fdc700` |
| `CORRECT` | `4/4` | White |
| `FIELD` | Free quiz: the number of players (`6`). Contest: `#1 of 6`. | Cyan `#5cdfff` |

### Contest prize box (paid contest quizzes only)

| Property | Won (top 3) | Off the podium |
|---|---|---|
| Accent | Gold `#fdc700` | Muted `#90a1b9` |
| Box | Padding 12px, 4px gaps, centred. 1px border in the accent at 55% (`#91750c`), fill in the accent at 12% (`#2a2717`). Glow: `0 0 26px` gold at 30%. | Same, in muted (border `#556071`, fill `#1d222d`), **no glow** |
| Line 1 | 🏆 13px + `SCORELINE CONTEST` | `SCORELINE CONTEST` (no icon) |
| Line 2 | `FINISHED #1 OF 6`, Orbitron 900, **18px**, tabular | Same text, muted |
| Line 3 | 🪙 13px + `+2000 OZ CREDITED` | `OFF THE PODIUM — NO PRIZE` |

Lines 1 and 3 are Orbitron 900, **9px**, letter spacing .12em, tabular, centred, in the accent colour.

**Prizes:** #1 wins 2,000 Oz, #2 wins 1,000, #3 wins 500. Rank is 1 plus the number of rivals with more right answers, so ties share the better rank.

### `YOU BEAT 80% OF PREDICTORS`

The share of rivals the player matched or beat on right answers, rounded. Orbitron 900, **11px**, letter spacing .13em, cyan, centred. It's hidden when there are no rivals.

### CONTINUE button

The same cyan button as REVEAL RESULTS (at least 46px tall, cut corners 12/3px, Orbitron 900 11px .1em, `#081019`), with a 16px → arrow after the text, 8px apart. It closes the overlay. The quiz page behind then shows the settled review.

There is no auto-close and no Escape key. The summary stays until **CONTINUE** is pressed.

**Reduced motion:** the overlay opens directly on the summary.

---

## 5. Implementation

```tsx
"use client";
import { useEffect, useState, type CSSProperties } from "react";
import styles from "./reveal.module.css";

const STEP_MS = 820;          // between rows
const HEADER_HOLD_MS = 1100;  // before the first row

type Result = {
  text: string; pickedLabel: string; correctLabel: string;
  correct: boolean; earnedXp: number; multiplier?: "x2" | "x15";
};
type Outcome = {
  results: Result[]; correctCount: number; xp: number;
  rank: number; fieldSize: number; prizeOz: number; beatenShare: number | null;
};

export function SettlementRevealOverlay({ match, outcome, isContest, onDone }: {
  match: { home: { shortName: string }; away: { shortName: string } };
  outcome: Outcome; isContest: boolean; onDone: () => void;
}) {
  const reduced = usePrefersReducedMotion();
  const results = outcome.results;
  const summaryStage = results.length + 1;
  const [stage, setStage] = useState(reduced ? summaryStage : 0);

  // Stage 0 = header only; stage k = k rows shown; summaryStage = summary.
  useEffect(() => {
    if (reduced || stage >= summaryStage) return;
    const t = window.setTimeout(() => setStage((s) => s + 1), stage === 0 ? HEADER_HOLD_MS : STEP_MS);
    return () => window.clearTimeout(t);
  }, [reduced, stage, summaryStage]);

  const onSummary = stage >= summaryStage;
  const revealedXp = onSummary
    ? outcome.xp
    : results.slice(0, Math.max(0, stage - 1)).reduce((sum, r) => sum + r.earnedXp, 0);
  const perfect = results.length > 0 && outcome.correctCount === results.length;

  return (
    <div className={styles.overlay} role="dialog" aria-label="Prediction settled"
         onClick={() => !onSummary && setStage(summaryStage)}>
      {onSummary ? (
        <div className={styles.sheet}>
          <header className={styles.head}>
            <h2 className={styles.title} style={perfect ? undefined : { color: "#fff" }}>
              {perfect ? "PERFECT QUIZ" : "PREDICTION SETTLED"}
            </h2>
            <p className={styles.sub}>{outcome.correctCount} / {results.length} CORRECT</p>
          </header>

          <dl className={styles.totals}>
            <Cell label="XP EARNED" value={`+${outcome.xp}`} color="#fdc700" />
            <Cell label="CORRECT" value={`${outcome.correctCount}/${results.length}`} />
            <Cell label="FIELD" color="#5cdfff"
                  value={isContest ? `#${outcome.rank} of ${outcome.fieldSize}` : `${outcome.fieldSize}`} />
          </dl>

          {isContest ? <PrizeBox rank={outcome.rank} field={outcome.fieldSize} prizeOz={outcome.prizeOz} /> : null}

          {outcome.beatenShare != null ? (
            <p className={styles.beaten}>YOU BEAT {Math.round(outcome.beatenShare * 100)}% OF PREDICTORS</p>
          ) : null}

          <button type="button" className={styles.cta} onClick={onDone}>
            CONTINUE <ArrowRightIcon size={16} aria-hidden />
          </button>
        </div>
      ) : (
        <div className={styles.sheet}>
          <header className={styles.head}>
            <h2 className={styles.title} style={{ color: "#fff" }}>RESULTS ARE IN</h2>
            <p className={styles.sub}>{match.home.shortName} vs {match.away.shortName}</p>
            <p className={styles.sub}>
              SETTLING {results.length} FUTURES{"  ·  "}
              <b style={{ color: "#fdc700" }}>+{revealedXp} XP</b>
            </p>
          </header>

          <div className={styles.list}>
            {results.slice(0, Math.min(stage, results.length)).map((r, i) => (
              <VerdictRow key={r.text} index={i + 1} result={r} />
            ))}
          </div>

          <p className={styles.sub} style={{ textAlign: "center" }}>TAP TO SKIP</p>
        </div>
      )}
    </div>
  );
}

function VerdictRow({ index, result }: { index: number; result: Result }) {
  const accent = result.correct ? "#05df72" : "#ff4d4d";
  return (
    <div className={styles.row} style={{ "--accent": accent } as CSSProperties}>
      <span className={styles.index} style={{ borderColor: accent, color: accent }}>Q{index}</span>
      <span className={styles.copy}>
        <span className={styles.question}>{result.text}</span>
        <span className={styles.answer}>
          {result.pickedLabel}{result.correct ? "" : ` → ${result.correctLabel}`}
        </span>
      </span>
      {result.multiplier ? <BoltIcon size={14} aria-hidden style={{ color: "#fdc700" }} /> : null}
      {result.correct
        ? <CheckIcon size={16} aria-hidden style={{ color: accent }} />
        : <CloseIcon size={16} aria-hidden style={{ color: accent }} />}
      <span className={styles.stamp}>{result.correct ? `+${result.earnedXp}` : "0"}</span>
    </div>
  );
}

function PrizeBox({ rank, field, prizeOz }: { rank: number; field: number; prizeOz: number }) {
  const won = prizeOz > 0;
  const accent = won ? "#fdc700" : "#90a1b9";
  return (
    <section className={`${styles.prize} ${won ? styles.prizeWon : ""}`}
             style={{ "--prize": accent } as CSSProperties}>
      <span className={styles.meta} style={{ color: accent }}>
        {won ? <TrophyIcon size={13} aria-hidden /> : null} SCORELINE CONTEST
      </span>
      <strong className={styles.prizeRank} style={{ color: accent }}>FINISHED #{rank} OF {field}</strong>
      <span className={styles.meta} style={{ color: accent }}>
        {won ? <><PaidIcon size={13} aria-hidden /> +{prizeOz} OZ CREDITED</> : "OFF THE PODIUM — NO PRIZE"}
      </span>
    </section>
  );
}

function Cell({ label, value, color }: { label: string; value: string; color?: string }) {
  return (
    <div className={styles.cell} style={{ "--cell": color } as CSSProperties}>
      <dt>{label}</dt>
      <dd>{value}</dd>
    </div>
  );
}
```

### Styles

```css
.overlay {
  position: absolute; inset: 0; z-index: 6;
  display: grid; place-items: center; padding: 24px;
  background: color-mix(in srgb, #0d111a 92%, transparent);
  text-align: center;
}
@media (width >= 1024px) { .overlay { position: fixed; z-index: 60; } }

.sheet { display: grid; width: 100%; max-width: 460px; gap: 14px; text-align: left; }
.head  { display: grid; gap: 4px; text-align: center; }
.title { margin: 0; color: #fdc700; font: 900 20px "Orbitron"; letter-spacing: .12em; }
.sub   { margin: 0; color: #90a1b9; font: 400 12px "Space Grotesk"; font-variant-numeric: tabular-nums; }
.sub b { font-weight: 700; }

/* Count */
.list { display: grid; gap: 8px; max-height: 42vh; overflow-y: auto; }
.row {
  display: flex; align-items: center; gap: 10px; padding: 9px 10px;
  border: 1px solid color-mix(in srgb, var(--accent) 40%, transparent);
  background: color-mix(in srgb, var(--accent) 8%, #0f172b);
  animation: rise 320ms cubic-bezier(.22, 1, .36, 1) both;
}
@keyframes rise { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: none; } }

.index {
  display: grid; place-items: center; width: 30px; height: 30px; flex: none;
  border: 1px solid; background: color-mix(in srgb, #5cdfff 14%, transparent);
  font: 900 10px "Orbitron"; letter-spacing: .08em;
}
.copy     { min-width: 0; flex: 1; }
.question { display: block; overflow: hidden; text-overflow: ellipsis; white-space: nowrap;
            color: #fff; font: 700 12px "Space Grotesk"; }
.answer   { display: block; margin-top: 2px; color: #90a1b9; font: 400 10px "Space Grotesk"; }
.stamp    { flex: none; color: var(--accent); font: 900 11px "Orbitron"; font-variant-numeric: tabular-nums; }

/* Summary */
.totals { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 8px; margin: 0; }
.cell   { padding: 9px; border: 1px solid #314158; background: #0f172b; text-align: center; }
.cell dt { color: #90a1b9; font: 900 8px "Orbitron"; letter-spacing: .12em; }
.cell dd { margin: 4px 0 0; color: var(--cell, #fff); font: 900 15px "Orbitron"; font-variant-numeric: tabular-nums; }

.prize {
  display: grid; gap: 4px; padding: 12px; text-align: center;
  border: 1px solid color-mix(in srgb, var(--prize) 55%, transparent);
  background: color-mix(in srgb, var(--prize) 12%, transparent);
}
.prizeWon  { box-shadow: 0 0 26px color-mix(in srgb, var(--prize) 30%, transparent); }
.prizeRank { font: 900 18px "Orbitron"; letter-spacing: .08em; font-variant-numeric: tabular-nums; }
.meta {
  display: flex; align-items: center; justify-content: center;
  font: 900 9px "Orbitron"; letter-spacing: .12em; font-variant-numeric: tabular-nums;
}

.beaten { margin: 0; color: #5cdfff; font: 900 11px "Orbitron"; letter-spacing: .13em; text-align: center; }

.cta {
  display: flex; align-items: center; justify-content: center; gap: 8px;
  min-height: 46px; border: 0; background: #5cdfff; color: #081019;
  clip-path: polygon(12px 0, calc(100% - 3px) 0, 100% 3px, 100% calc(100% - 12px),
                     calc(100% - 12px) 100%, 3px 100%, 0 calc(100% - 3px), 0 12px);
  font: 900 11px "Orbitron"; letter-spacing: .1em; cursor: pointer;
  transition: filter 150ms ease, transform 150ms ease;
}
.cta:hover { filter: brightness(1.08); transform: translateY(-1px); }

@media (prefers-reduced-motion: reduce) { .row { animation: none; } }
```

---

## 6. How the result is worked out

All of this happens once, when **REVEAL RESULTS** is pressed, before the overlay opens:

| Value | Rule |
|---|---|
| Right / wrong | The player's pick equals the question's result. An unanswered question is wrong. |
| XP per row | A right answer earns the question's reward. A **2x** boost doubles it and a **1.5x** boost multiplies it by 1.5, rounded up. A wrong answer earns 0. |
| XP EARNED | Sum of every row's XP |
| FIELD | Rivals + the player |
| Rank (contests) | 1 + the number of rivals with more right answers |
| Prize (contests) | #1 2,000 Oz, #2 1,000 Oz, #3 500 Oz, otherwise 0. It's credited to the wallet as "SCORELINE QUIZ PRIZE". |
| Beat share | Rivals the player matched or beat ÷ all rivals |
| Saved | The entry is marked **settled** with its right-answer count, XP, rank and prize. Revealing it again shows the same result and pays nothing. |

After **CONTINUE**, the REVEAL RESULTS card for this match disappears from the Matches feed.

---

## 7. Colours and fonts

| Name | Hex |
|---|---|
| Overlay fill | `#0d111a` at 92% |
| Gold (title when perfect, XP, prize) | `#fdc700` |
| Green (right) | `#05df72`, border `#0a633d`, fill `#0e2731` |
| Red (wrong) | `#ff4d4d`, border `#6e292e`, fill `#221b2e` |
| Cyan (field, beat line, buttons) | `#5cdfff` |
| Button text | `#081019` |
| Cell border / fill | `#314158` / `#0f172b` |
| Muted text | `#90a1b9` |
| White | `#ffffff` |

**Fonts:**
- Orbitron 900 for titles, labels, numbers and buttons.
- Space Grotesk for the fixture line, the question and answer text, and `TAP TO SKIP`.
