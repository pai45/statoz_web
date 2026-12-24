# "REVEAL RESULTS" section

This section sits in the Matches feed. It lists match quizzes the player locked in whose match has **finished** but whose results haven't been revealed yet. Each card is a gold link (`France vs England ›`) that opens that quiz, where the player presses **REVEAL RESULTS** to play the settlement.

---

## 1. Layout

```
REVEAL RESULTS                                      ← section title
                                                    16px
┌╱─────────────────────────────────────┐  ┌╱────────────
│                                      │  │
│  France vs England                 › │  │  Next match …   ← cards scroll sideways
│                                      │  │
└─────────────────────────────────────╱┘  └─────────────
 ◄────────── about 349px ──────────►
```

| Part | Design |
|---|---|
| Position | In the Matches feed, straight after the featured picks. The feed is a centred column up to **840px** wide, with 20px side padding and **24px** between its sections. |
| Section | Column: title, then a **16px** gap, then the card row |
| Shown when | At least one card exists. Otherwise the whole section, title included, is left out. |

---

## 2. Section title

`Reveal results`, shown uppercase as `REVEAL RESULTS`.

| Property | Value |
|---|---|
| Font | Orbitron 600, **14px**, line height 1.4 |
| Letter spacing | .5px |
| Colour | White (inherited from the page) |
| Margin | None |

---

## 3. Reveal card

| Property | Value |
|---|---|
| Size | Fills its slot in the card row. At least **64px** tall. |
| Padding | 16px |
| Content | One row: the match name on the left, `›` on the right, items centred, **12px** gap, spread to both ends |
| Shape | Cut corners at the **top left** and **bottom right** (12px). The other two corners are square. |
| Edge | 1px gold `#fdc700` |
| Fill | `#141c2b` |
| Text | Space Grotesk 600, **14px**, line height 1.5, gold `#fdc700`, left-aligned, no underline |
| Match name | `{home} vs {away}`, for example `France vs England`. A race card shows just the race name. The name wraps to at most **2 lines**, then cuts off with "…". |
| Chevron | `›`, the same font and gold. Hidden from screen readers. |
| Focus | The fill shrinks to show a **2px** gold edge, with no outline |
| Hover | No change |
| Accessible name | `Reveal {quiz title} for {match name}` |
| Link | `/matches/{matchId}/predict/{quizId}` |

The edge and fill are two pseudo-element layers behind the content, sharing the same clip shape:

```css
.reveal {
  position: relative;
  isolation: isolate;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  min-height: 64px;
  padding: 16px;
  color: #fdc700;
  background: none;
  border: 0;
  text-align: left;
  text-decoration: none;
  font: 600 .875rem/1.5 "Space Grotesk", sans-serif;
}

.reveal::before,
.reveal::after {
  content: "";
  position: absolute;
  inset: 0;
  z-index: -1;
  clip-path: polygon(12px 0, 100% 0, 100% calc(100% - 12px), calc(100% - 12px) 100%, 0 100%, 0 12px);
}
.reveal::before { background: #fdc700; }             /* edge */
.reveal::after  { inset: 1px; background: #141c2b; } /* fill */

.reveal:focus-visible        { outline: none; }
.reveal:focus-visible::after { inset: 2px; }         /* 2px edge when focused */

/* Two-line limit for the match name inside the card row */
.slide .reveal > span:first-child {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
```

```tsx
export function RevealCard({ match, quiz }: { match: SportMatch; quiz: PredictionQuiz }) {
  const name = match.sport === "motorsport" ? match.home.name : `${match.home.name} vs ${match.away.name}`;
  return (
    <Link
      href={`/matches/${match.id}/predict/${quiz.id}`}
      className={styles.reveal}
      aria-label={`Reveal ${quiz.title} for ${name}`}
    >
      <span>{name}</span>
      <span aria-hidden>›</span>
    </Link>
  );
}
```

---

## 4. Card row

The cards sit in a row that scrolls sideways, not in a wrapping grid.

| Property | Value |
|---|---|
| Layout | A one-row grid of columns with **16px** gaps. Cards stretch to the same height. |
| Card width | Sized so **2.2 cards** show at once: `(row width − 2 × 16px) ÷ 2.2`. That's about **349px** in the 800px feed. The cut-off third card hints that the row scrolls. |
| One-column mode | Under **360px** wide, or when the browser text size is 140% or more, the row shows **1.1 cards**: `(row width − 16px) ÷ 1.1` |
| Scrolling | Sideways, snapping each card to the left edge. The scrollbar is hidden. |
| Keyboard | The row is focusable (1px cyan `#5cdfff` outline, 2px offset). ← and → move one card, Home and End jump to the ends. A card that gets focus is scrolled into view. |
| Memory | The scroll position is kept for the browser session, so it comes back the same after navigating away |
| Region label | "Reveal results cards" |

```css
.row {
  --visible: 2.2;
  --gaps: 2;
  display: grid;
  grid-auto-flow: column;
  grid-auto-columns: calc((100% - var(--gaps) * 16px) / var(--visible));
  gap: 16px;
  align-items: stretch;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  scrollbar-width: none;
  min-width: 0;
}
.row[data-single] { --visible: 1.1; --gaps: 1; }
.row::-webkit-scrollbar { display: none; }
.row:focus-visible { outline: 1px solid #5cdfff; outline-offset: 2px; }

.slide { min-width: 0; scroll-snap-align: start; }
.slide > * { width: 100%; height: 100%; }
```

---

## 5. Which cards show

A card shows for each saved quiz entry that meets all of these:

| Condition | Rule |
|---|---|
| Match | Status is **finished** |
| Entry | Not yet settled (still locked) |
| Quiz | Has at least one question, and **every** question has a result |

Each match quiz appears at most once. Cards are ordered by when the entry was submitted, newest first.

When the player opens a card, the quiz page shows the review with a **REVEAL RESULTS** button at the bottom. After the reveal, the entry is settled and the card leaves this section.

---

## 6. Entrance motion

Each card fades in as it scrolls into view, **once per page visit**.

| Property | Value |
|---|---|
| Start | The card begins invisible and **12px** low |
| Trigger | When 8% of the card is on screen |
| Motion | It fades to full and rises into place over **420ms**, `cubic-bezier(.215, .61, .355, 1)` |
| Stagger | Cards further down the screen wait a little longer: 0, 48, 96 or 144ms, by which third of the screen they're in |
| Pausing | It pauses when the card scrolls out of view or the tab is hidden, and carries on when it's back |
| Cut short | Focusing or pressing a card finishes the motion at once |
| Reduced motion | No motion. Cards are simply shown. |
| No IntersectionObserver | Cards are simply shown |

```ts
// Sketch of the entrance: one Web Animation per card.
node.animate(
  [
    { opacity: 0, transform: "translate3d(0, 12px, 0)" },
    { opacity: 1, transform: "translate3d(0, 0, 0)" },
  ],
  { duration: 420, easing: "cubic-bezier(.215, .61, .355, 1)", fill: "both" },
);
```

---

## 7. Colours and fonts

| Name | Hex |
|---|---|
| Card edge, text, chevron | `#fdc700` |
| Card fill | `#141c2b` |
| Section title | `#ffffff` |
| Row focus outline | `#5cdfff` |

**Fonts:** Orbitron 600 for the section title, and Space Grotesk 600 for the card.
