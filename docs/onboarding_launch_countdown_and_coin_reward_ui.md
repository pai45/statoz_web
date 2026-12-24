# Onboarding finish: 3·2·1 launch countdown and +1,000 coins

These are the two screens that play after the last onboarding step. A **3 · 2 · 1 · GO** countdown runs first, then the **+1,000 coins** welcome bonus, then the player lands in the app.

```
CHOOSE CLUBS ──FINISH SETUP / DECIDE LATER──▶ LAUNCH COUNTDOWN ──GO──▶ COIN REWARD ──tap / auto──▶ "/"
                                              3 → 2 → 1 → GO          +0 → +1,000
                                              3.15s                    3.3s + 0.7s
```

| Moment | What happens |
|---|---|
| `FINISH SETUP` (or `DECIDE LATER`) on the last step | The setup screen is swapped for the countdown. **Nothing is saved yet.** `DECIDE LATER` clears the club picks first. |
| Countdown ends (or is skipped) | The profile is saved (name, avatar, banner, sport, leagues, clubs) and onboarding is marked complete. Then the coin screen opens. |
| Coin screen | It shows the 1,000 coins that a new wallet **already holds** (its opening balance). Nothing is added at this moment, and the "WALLET BALANCE" figure is read from the wallet. |
| Coin screen ends | The player goes to `/` |

---

# Part 1: Launch countdown

## 1. Layout

```
┌──────────────────────────────────────┐
│   (arena backdrop, drifting)         │
│                                      │
│        SYS://LAUNCH-SEQUENCE         │  10px cyan
│                                      │  28px
│            ╭──────────╮              │
│          ╭─┼──────────┼─╮            │
│          │ │    3     │ │            │  154px radar ring
│          ╰─┼──────────┼─╯            │
│            ╰──────────╯              │
│                                      │  24px
│          ENTERING STATOZ…            │  13px cyan 70%
│                                      │
└──────────────────────────────────────┘
```

| Part | Design |
|---|---|
| Screen | Full height (`min-height: 100dvh`), content centred both ways, 24px side padding, no overflow |
| `SYS://LAUNCH-SEQUENCE` | Orbitron 800, **10px**, line height 1, letter spacing **.2em**, cyan `#5cdfff` |
| Ring | **154 × 154px**, 28px under the label |
| `ENTERING STATOZ…` | Space Grotesk 700, **13px**, line height 1, letter spacing .02em, cyan at **70%**. It's 24px under the ring. |
| Skip layer | An invisible full-screen button on top (z-index 10, normal cursor). It's focused when the screen opens, so a click, tap, **Enter** or **Space** skips ahead. Its screen-reader label is "Skip the launch countdown". |

## 2. Radar ring (154px)

Everything is drawn in a `viewBox="0 0 154 154"` centred on 77,77, so 1 unit = 1px. All lines are cyan.

| Layer | Shape | Style |
|---|---|---|
| Outer ring | Circle `r=69` | 1px, cyan at 12% |
| Middle ring | Circle `r=49` | 1px, cyan at 12% |
| Inner ring | Circle `r=31` | **1.2px**, cyan at 46% |
| Ticks | 12 lines pointing out from the centre, every 30°, ending at radius 69. Every third tick (at 0°, 90°, 180° and 270°) starts at radius 52; the rest start at 59. | 1px, cyan at 12% |
| Crosshair | One vertical and one horizontal line, both edge to edge | 1px, cyan at 18% |
| Sweep | A disc inset **8px** (138px across), masked to a **3px** band at its edge, filled with a conic gradient. It spins once every 1.8s. | `conic-gradient(from 0deg, transparent 0%, cyan 8% at 68%, cyan 68% at 82%, transparent 100%)` |
| Readout | Centred: `3`, `2`, `1` at **72px**, `GO` at **42px** | Orbitron 900, line height 1, letter spacing .02em, tabular figures, cyan. Glow: `0 0 24px` cyan at 85% and `0 0 42px` cyan at 35%. |
| Breath | The whole ring | Scales 1 → **1.025** → 1, every 1.8s, ease-in-out |

## 3. Timing

| Readout | Shown for | Starts at |
|---|---|---|
| `3` | 850ms | 0ms |
| `2` | 850ms | 850ms |
| `1` | 850ms | 1700ms |
| `GO` | 600ms | 2550ms |
| Coin screen opens | — | **3150ms** |

The number changes instantly with no animation of its own. The continuous sweep and breath carry the beat. Skipping at any point opens the coin screen immediately, and a guard makes sure that happens only once.

**Reduced motion:** the sweep and breath stop (the ring is still), but the count still runs its 3.15s.

## 4. Implementation

```tsx
"use client";
import { useEffect, useRef, useState } from "react";
import styles from "./countdown-ring.module.css";

const STARTS_AT = 3;
const HOLD_MS = 850;     // each number
const GO_HOLD_MS = 600;  // GO
const CYAN = "#5cdfff";
const a = (alpha: number) => `color-mix(in srgb, ${CYAN} ${alpha * 100}%, transparent)`;

export function LaunchCountdown({ onEnter }: { onEnter: () => void }) {
  const [seconds, setSeconds] = useState(STARTS_AT);
  const entered = useRef(false);
  const skipRef = useRef<HTMLButtonElement>(null);

  useEffect(() => { skipRef.current?.focus(); }, []);

  const enter = () => {
    if (entered.current) return;
    entered.current = true;
    onEnter();
  };

  useEffect(() => {
    const timer = window.setTimeout(
      () => (seconds <= 0 ? enter() : setSeconds((s) => s - 1)),
      seconds > 0 ? HOLD_MS : GO_HOLD_MS,
    );
    return () => window.clearTimeout(timer);
  }, [seconds]); // eslint-disable-line react-hooks/exhaustive-deps

  return (
    <div className="relative flex min-h-dvh flex-col items-center justify-center overflow-hidden px-6">
      <ArenaBackdrop />
      <div className="relative flex flex-col items-center">
        <p style={{ font: "800 10px/1 Orbitron", letterSpacing: ".2em", color: CYAN }}>
          SYS://LAUNCH-SEQUENCE
        </p>
        <CountdownRing className="mt-7">{seconds > 0 ? String(seconds) : "GO"}</CountdownRing>
        <p aria-live="polite" className="mt-6"
           style={{ font: "700 13px/1 'Space Grotesk'", letterSpacing: ".02em", color: a(0.7) }}>
          ENTERING STATOZ…
        </p>
      </div>
      <button ref={skipRef} type="button" onClick={enter} className="absolute inset-0 z-10 cursor-default">
        <span className="sr-only">Skip the launch countdown</span>
      </button>
    </div>
  );
}

const ticks = Array.from({ length: 12 }, (_, i) => {
  const angle = (Math.PI * 2 * i) / 12;
  const inner = 77 - (i % 3 === 0 ? 25 : 18);
  const outer = 69;
  return {
    x1: 77 + Math.cos(angle) * inner, y1: 77 + Math.sin(angle) * inner,
    x2: 77 + Math.cos(angle) * outer, y2: 77 + Math.sin(angle) * outer,
  };
});

export function CountdownRing({ children, size = 154, className = "" }:
  { children: string; size?: number; className?: string }) {
  const mask = "radial-gradient(closest-side, transparent calc(100% - 3px), #000 calc(100% - 3px))";
  return (
    <div className={`${styles.breathe} relative grid shrink-0 place-items-center ${className}`}
         style={{ width: size, height: size }}>
      <svg aria-hidden viewBox="0 0 154 154" className="absolute inset-0 size-full" fill="none">
        <circle cx="77" cy="77" r="69" stroke={a(0.12)} strokeWidth="1" />
        <circle cx="77" cy="77" r="49" stroke={a(0.12)} strokeWidth="1" />
        <circle cx="77" cy="77" r="31" stroke={a(0.46)} strokeWidth="1.2" />
        {ticks.map((t, i) => <line key={i} {...t} stroke={a(0.12)} strokeWidth="1" />)}
        <line x1="77" y1="0" x2="77" y2="154" stroke={a(0.18)} strokeWidth="1" />
        <line x1="0" y1="77" x2="154" y2="77" stroke={a(0.18)} strokeWidth="1" />
      </svg>

      <div aria-hidden className={`${styles.sweep} absolute inset-2 rounded-full`}
           style={{
             background: `conic-gradient(from 0deg, transparent 0%, ${a(0.08)} 68%, ${a(0.68)} 82%, transparent 100%)`,
             maskImage: mask, WebkitMaskImage: mask,
           }} />

      <span className="relative tabular-nums" style={{
        color: CYAN,
        font: `900 ${children.length > 1 ? "2.625rem" : "4.5rem"}/1 Orbitron`,
        letterSpacing: ".02em",
        textShadow: `0 0 24px ${a(0.85)}, 0 0 42px ${a(0.35)}`,
      }}>
        {children}
      </span>
    </div>
  );
}
```

```css
/* countdown-ring.module.css */
.breathe { animation: ring-breathe 1.8s ease-in-out infinite; }
.sweep   { animation: ring-sweep 1.8s linear infinite; }

@keyframes ring-breathe { 0%, 100% { transform: scale(1); } 50% { transform: scale(1.025); } }
@keyframes ring-sweep   { from { transform: rotate(0deg); } to { transform: rotate(360deg); } }

@media (prefers-reduced-motion: reduce) {
  .breathe, .sweep { animation: none; }
}
```

## 5. Arena backdrop

The background behind the countdown is a stack of five layers, all absolute, filling the screen, and ignoring clicks:

| # | Layer | Style |
|---|---|---|
| 1 | Base | `linear-gradient(to bottom, #02060f 0%, #06121f 46%, #01040a 100%)` |
| 2 | Arena photo | `/assets/backgrounds/penalty_arena.png`, cover, **34%** opacity. It drifts slowly (below). |
| 3 | Shade | `linear-gradient(to bottom, #0d111a at 50% 0%, at 32% 46%, at 78% 100%)` |
| 4 | Scanlines | `repeating-linear-gradient(to bottom, rgb(0 0 0 / 14%) 0 1px, transparent 1px 3px)` |
| 5 | Vignette | `radial-gradient(115% 115% at 50% 50%, transparent 55%, #070c1f at 50% 100%)` |

```css
.drift { animation: arena-drift 20s linear infinite; will-change: transform; }
@keyframes arena-drift {
  0%    { transform: translate(0, 4px)          scale(1.06); }
  12.5% { transform: translate(4.24px, 2.83px)  scale(1.068); }
  25%   { transform: translate(6px, 0)          scale(1.06); }
  37.5% { transform: translate(4.24px, -2.83px) scale(1.052); }
  50%   { transform: translate(0, -4px)         scale(1.06); }
  62.5% { transform: translate(-4.24px, -2.83px) scale(1.068); }
  75%   { transform: translate(-6px, 0)         scale(1.06); }
  87.5% { transform: translate(-4.24px, 2.83px) scale(1.052); }
  100%  { transform: translate(0, 4px)          scale(1.06); }
}
```

---

# Part 2: +1,000 coins welcome bonus

## 6. Layout

```
┌──────────────────────────────────────┐
│            WELCOME BONUS             │  12px cyan
│         SYS://WALLET LINKED          │  9px muted
│                                      │  (flex space)
│           ┌──────────────┐           │
│           │  coin pack   │           │  232px art, gold glow
│           │     art      │           │
│           └╲────────────╱┘           │  12px bottom cuts
│                                      │  24px
│           (🪙)  +1,000               │  42px coin, 48px gold
│       COINS CREDITED TO WALLET       │  11px
│                                      │  24px
│   ┌ WALLET BALANCE  🪙 1,000 ──────┐  │  balance box
│   └╲─────────────────────────────╱┘  │
│                                      │  (flex space)
│           TAP TO CONTINUE            │  10px muted
└──────────────────────────────────────┘
```

The screen has no arena backdrop: a canvas burst is drawn over the plain page colour.

| Part | Design |
|---|---|
| Screen | `min-height: 100dvh`, page `#0d111a`, no overflow, its own stacking context (`isolation: isolate`) |
| Canvas | Absolute, fills the screen, ignores clicks, behind the content |
| Content | Column, centred, z-index 1. Padding `40px + safe top`, 24px sides, `32px + safe bottom`. Two flexible spacers centre the middle group. |
| `WELCOME BONUS` | Orbitron 800, **12px**, line height 1, letter spacing **4px**, cyan `#5cdfff` |
| `SYS://WALLET LINKED` | 8px below. Orbitron 800, **9px**, letter spacing 2.2px, muted `#90a1b9`. |
| Art | Square, width `min(232px, 58vw, 34vh)`. Bottom corners cut **12px** (top corners square). |
| Art glow | `box-shadow: 0 0 34px 2px` gold `#fdc700` at 46% |
| Art image | `/assets/shop/coins/rookie.png`, cover, clipped with 11px bottom cuts so it sits inside the edge |
| Art edge | SVG over the image, `viewBox="0 0 100 100"`, `preserveAspectRatio="none"`, path `M0 0H100V88L88 100H12L0 88Z`. Stroke: **1.8px** gold at 86%, `vector-effect: non-scaling-stroke`, no fill. |
| Reward line | 24px below the art. A **42px** Oz coin icon, a 12px gap, then the amount. |
| Amount `+1,000` | Orbitron 900, **48px**, line height 1, letter spacing 1.2px, gold `#fdc700`, tabular figures, no wrap. It counts up from `+0`. |
| `COINS CREDITED TO WALLET` | 12px below. Orbitron 800, **11px**, letter spacing 2.8px, white. |
| Balance box | 24px below. A 1px `#314158` edge layer holding a `#1d293d` plate (padding 12px 20px). Both have their bottom corners cut (12px outer, 11px inner). |
| Box contents | `WALLET BALANCE` (Orbitron 800, **9px**, 1.8px letter spacing, muted, 10px right margin), an **18px** coin, then `1,000` (Orbitron 900, **16px**, 0.8px letter spacing, white, tabular). Items 6px apart. |
| `TAP TO CONTINUE` | Orbitron 800, **10px**, letter spacing 2.4px, muted |
| Flash | A full-screen gold `#fdc700` layer at z-index 2. Its opacity is driven by the timeline. |
| Tap layer | A full-screen invisible button at z-index 3, labelled "Continue to StatOz" for screen readers. The focus outline is inset 4px. |

### Responsive changes

| Condition | Change |
|---|---|
| Height **≤ 679px** | Padding becomes `20px + safe area` at the top and bottom. Art width becomes `min(184px, 58vw, 34vh)`. Reward line and balance box move to 16px gaps. |
| Width **≤ 419px** or height ≤ 679px | Reward coin becomes **34px** and the amount **38px** |
| Width **≤ 359px** | Side padding becomes 16px. Box padding becomes 14px at the sides. Label right margin becomes 4px and its letter spacing 1.3px. |

## 7. Timeline (3.3s)

A single timeline value `t` runs from 0 to 1 over **3300ms**. Every frame turns `t` into CSS variables and redraws the canvas, so nothing can drift out of step. Each part runs over its own window of `t`.

| Part | Window of t | Time | What it does | Curve |
|---|---|---|---|---|
| Header in | 0 → .18 | 0–594ms | Fades in and rises **12px** | easeOut `(0, 0, .58, 1)` |
| Art rise | .04 → .30 | 132–990ms | Rises from **110px** below, fades in, scales **.66 → 1** with overshoot | backOut `(.175, .885, .32, 1.275)` |
| Shake | .23 → .38 | 759–1254ms | Moves side to side: `sin(p × 9π) × 8px × (1 − p)` | linear, dying away |
| Flash | .34 → .43 | 1122–1419ms | The gold layer goes up to **.68** opacity and back: `sin(p × π) × .68` | sine |
| Slam | .36 → .58 | 1188–1914ms | The art snaps to **.72** and slams back to 1 with overshoot | backOut |
| Burst (canvas) | .35 → .72 | 1155–2376ms | Two shockwave rings and 24 flying coins | easeOut |
| Reward line | .42 → .57 | 1386–1881ms | Fades in | linear |
| Count-up | .44 → .75 | 1452–2475ms | `+0 → +1,000` | easeOutCubic `(.215, .61, .355, 1)` |
| Settle | .67 → .84 | 2211–2772ms | The reward line drops the last **16px**. `CREDITED` and the balance box fade in, and `CREDITED` scales **.9 → 1**. | backOut |
| Tap hint | .76 → .90 | 2508–2970ms | `TAP TO CONTINUE` fades in | linear |

In window terms, `p = clamp((t − start) / (end − start))`. The art's scale is `.66 + .34 × rise` until t = .36, then `.72 + .28 × slam`. That switch is the slam.

### Finishing

| Case | Result |
|---|---|
| Plays to the end | Holds for **700ms**, then goes to `/` |
| Tapped while t < .78 | Jumps straight to the t = .82 frame (amount full, box shown), stops the loop, and goes on after **1400ms** |
| Tapped while t ≥ .78 | Goes on immediately |
| Reduced motion | Draws the t = 1 frame at once and goes on after **1600ms** |

A guard makes sure the finish runs only once. A hidden live region announces "1,000 coins credited. Balance 1,000 coins."

## 8. Implementation

### Component

```tsx
"use client";
import Image from "next/image";
import { useCallback, useEffect, useRef, type CSSProperties } from "react";
import styles from "./coin-reward.module.css";

const DURATION_MS = 3300;
const NATURAL_HOLD_MS = 700;
const SKIPPED_HOLD_MS = 1400;
const REDUCED_HOLD_MS = 1600;

const easeOut = cubicBezier(0, 0, 0.58, 1);
const backOut = cubicBezier(0.175, 0.885, 0.32, 1.275);
const easeOutCubic = cubicBezier(0.215, 0.61, 0.355, 1);
const fmt = (n: number) => n.toLocaleString("en-US");

export function CoinReward({ amount, balanceAfter, onComplete }:
  { amount: number; balanceAfter: number; onComplete: () => void }) {
  const reduced = usePrefersReducedMotion();
  const scene = useRef<HTMLDivElement>(null);
  const canvas = useRef<HTMLCanvasElement>(null);
  const amountEl = useRef<HTMLSpanElement>(null);
  const tRef = useRef(0);
  const frame = useRef(0);
  const timer = useRef<number | null>(null);
  const finished = useRef(false);

  const clearRun = useCallback(() => {
    cancelAnimationFrame(frame.current);
    if (timer.current !== null) { clearTimeout(timer.current); timer.current = null; }
  }, []);

  const finish = useCallback(() => {
    if (finished.current) return;
    finished.current = true;
    clearRun();
    onComplete();
  }, [clearRun, onComplete]);

  const finishAfter = useCallback((ms: number) => {
    if (timer.current !== null) clearTimeout(timer.current);
    timer.current = window.setTimeout(finish, ms);
  }, [finish]);

  const apply = useCallback((t: number) => {
    const s = scene.current, c = canvas.current;
    if (!s || !c) return;
    tRef.current = t;

    const intro = easeOut(win(t, 0, 0.18));
    const rise = backOut(win(t, 0.04, 0.3));
    const sp = win(t, 0.23, 0.38);
    const shake = Math.sin(sp * Math.PI * 9) * 8 * (1 - sp);
    const slam = backOut(win(t, 0.36, 0.58));
    const count = easeOutCubic(win(t, 0.44, 0.75));
    const settle = backOut(win(t, 0.67, 0.84));
    const flash = clamp(Math.sin(win(t, 0.34, 0.43) * Math.PI));
    const artScale = t < 0.36 ? 0.66 + 0.34 * rise : 0.72 + 0.28 * slam;

    const set = (k: string, v: string | number) => s.style.setProperty(k, String(v));
    set("--intro-opacity", clamp(intro));
    set("--intro-y", `${12 * (1 - intro)}px`);
    set("--art-x", `${shake}px`);
    set("--art-y", `${110 * (1 - rise)}px`);
    set("--art-scale", artScale);
    set("--art-opacity", clamp(rise));
    set("--line-opacity", win(t, 0.42, 0.57));
    set("--line-y", `${16 * (1 - settle)}px`);
    set("--settle-opacity", clamp(settle));
    set("--settle-scale", 0.9 + 0.1 * settle);
    set("--tap-opacity", win(t, 0.76, 0.9));
    set("--flash-opacity", flash * 0.68);

    if (amountEl.current) amountEl.current.textContent = `+${fmt(Math.round(amount * count))}`;
    paintBurst(c, t);
  }, [amount]);

  useEffect(() => {
    finished.current = false;
    clearRun();
    if (reduced) { apply(1); finishAfter(REDUCED_HOLD_MS); return clearRun; }

    apply(0);
    const start = performance.now();
    const tick = (now: number) => {
      const t = Math.min(1, (now - start) / DURATION_MS);
      apply(t);
      if (t < 1) frame.current = requestAnimationFrame(tick);
      else finishAfter(NATURAL_HOLD_MS);
    };
    frame.current = requestAnimationFrame(tick);
    return clearRun;
  }, [apply, clearRun, reduced, finishAfter]);

  // Redraw the canvas at the current frame when the screen resizes.
  useEffect(() => {
    const c = canvas.current;
    if (!c) return;
    const ro = new ResizeObserver(() => paintBurst(c, tRef.current));
    ro.observe(c);
    return () => ro.disconnect();
  }, []);

  const onTap = () => {
    if (finished.current) return;
    if (tRef.current < 0.78) {
      cancelAnimationFrame(frame.current);
      apply(0.82);
      finishAfter(SKIPPED_HOLD_MS);
      return;
    }
    finish();
  };

  const initial = {
    "--intro-opacity": 0, "--intro-y": "12px",
    "--art-x": "0px", "--art-y": "110px", "--art-scale": 0.66, "--art-opacity": 0,
    "--line-opacity": 0, "--line-y": "16px",
    "--settle-opacity": 0, "--settle-scale": 0.9,
    "--tap-opacity": 0, "--flash-opacity": 0,
  } as CSSProperties;

  return (
    <div ref={scene} className={styles.scene} style={initial}>
      <span className="sr-only" role="status" aria-live="polite">
        {fmt(amount)} coins credited. Balance {fmt(balanceAfter)} coins.
      </span>
      <canvas ref={canvas} className={styles.canvas} aria-hidden />

      <div className={styles.content}>
        <header className={styles.header}>
          <p className={styles.eyebrow}>WELCOME BONUS</p>
          <p className={styles.systemLabel}>SYS://WALLET LINKED</p>
        </header>
        <div className={styles.spacer} />

        <div className={styles.artMotion}>
          <div className={styles.artFrame}>
            <Image src="/assets/shop/coins/rookie.png" alt="" fill priority
                   sizes="(max-height: 679px) 184px, 232px" className={styles.artImage} />
            <svg aria-hidden className={styles.artBorder} viewBox="0 0 100 100" preserveAspectRatio="none">
              <path d="M0 0H100V88L88 100H12L0 88Z" />
            </svg>
          </div>
        </div>

        <div className={styles.rewardBlock}>
          <div className={styles.rewardLine}>
            <Coin className={styles.rewardCoin} />
            <span ref={amountEl} className={styles.rewardAmount}>+0</span>
          </div>
          <p className={styles.credited}>COINS CREDITED TO WALLET</p>
        </div>

        <div className={styles.balanceOuter}>
          <div className={styles.balancePlate}>
            <span className={styles.balanceLabel}>WALLET BALANCE</span>
            <Coin className={styles.balanceCoin} />
            <span className={styles.balanceValue}>{fmt(balanceAfter)}</span>
          </div>
        </div>

        <div className={styles.spacer} />
        <p className={styles.continueLabel}>TAP TO CONTINUE</p>
      </div>

      <div className={styles.flash} aria-hidden />
      <button type="button" onClick={onTap} className={styles.tapTarget}>
        <span className="sr-only">Continue to StatOz</span>
      </button>
    </div>
  );
}

function Coin({ className }: { className: string }) {
  return <span aria-hidden className={`${styles.coin} ${className}`}
               style={{ backgroundImage: 'url("/assets/icons/oz_coins.svg")' }} />;
}

/* ---- timeline helpers ---- */
function win(v: number, a: number, b: number) { return clamp((v - a) / (b - a)); }
function clamp(v: number) { return Math.min(1, Math.max(0, v)); }

/** A CSS cubic-bezier evaluated in JS (Newton's method), overshoot included. */
function cubicBezier(x1: number, y1: number, x2: number, y2: number) {
  const sample = (a: number, b: number, t: number) =>
    3 * (1 - t) ** 2 * t * a + 3 * (1 - t) * t * t * b + t ** 3;
  const slope = (a: number, b: number, t: number) =>
    3 * (1 - t) ** 2 * a + 6 * (1 - t) * t * (b - a) + 3 * t * t * (1 - b);
  return (value: number) => {
    const x = clamp(value);
    let t = x;
    for (let i = 0; i < 8; i++) {
      const d = slope(x1, x2, t);
      if (Math.abs(d) < 1e-6) break;
      t = clamp(t - (sample(x1, x2, t) - x) / d);
    }
    return sample(y1, y2, t);
  };
}
```

### Canvas burst

The canvas is sized to the screen at device pixel ratio (capped at 2) and redrawn every frame. Its centre sits at **43%** of the height.

| Layer | When | Drawing |
|---|---|---|
| Glow | Always | Radial gradient out to `R = 0.74 × min(w, h)`. It goes from gold at `.09 + t × .05` (brightening through the run) to clear. |
| Spokes | Always | 12 lines, one every 30°, from `.48R` out to `.82R`, or `.94R` for every other line. 1px gold at 8%. |
| Rings | Always | A circle at `.56R` (gold at 8%) and one at `.78R` (cyan at 5%) |
| Shockwaves | t .35 → .72 | Two rings, the second starting 18% later. Each grows out to `.58 × min(w, h)` (easeOut). The line thins from 3px to .6px and fades from gold at 58% to clear. |
| Coins | t .35 → .72 | 24 small coin outlines (radius 2.5, 3.2 or 3.9px, each with a short bar across the middle) flying outward. Even-numbered coins travel to 92% of the max radius; odd ones to 72%, shifted .07 rad round the circle. 1.2px gold, fading from 90% to clear. |

```ts
function paintBurst(canvas: HTMLCanvasElement, t: number) {
  const w = canvas.clientWidth, h = canvas.clientHeight;
  if (w <= 0 || h <= 0) return;
  const dpr = Math.min(window.devicePixelRatio || 1, 2);
  const pw = Math.round(w * dpr), ph = Math.round(h * dpr);
  if (canvas.width !== pw || canvas.height !== ph) { canvas.width = pw; canvas.height = ph; }
  const ctx = canvas.getContext("2d");
  if (!ctx) return;
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
  ctx.clearRect(0, 0, w, h);

  const gold = (a: number) => `rgba(253, 199, 0, ${clamp(a)})`;
  const cyan = (a: number) => `rgba(92, 223, 255, ${clamp(a)})`;
  const cx = w / 2, cy = h * 0.43, R = Math.min(w, h) * 0.74;

  const glow = ctx.createRadialGradient(cx, cy, 0, cx, cy, R);
  glow.addColorStop(0, gold(0.09 + t * 0.05));
  glow.addColorStop(1, gold(0));
  ctx.fillStyle = glow;
  ctx.fillRect(0, 0, w, h);

  ctx.lineWidth = 1;
  ctx.strokeStyle = gold(0.08);
  for (let i = 0; i < 12; i++) {
    const ang = (i * Math.PI) / 6;
    const inner = R * 0.48, outer = R * (0.82 + (i % 2 === 0 ? 0.12 : 0));
    ctx.beginPath();
    ctx.moveTo(cx + Math.cos(ang) * inner, cy + Math.sin(ang) * inner);
    ctx.lineTo(cx + Math.cos(ang) * outer, cy + Math.sin(ang) * outer);
    ctx.stroke();
  }
  ctx.beginPath(); ctx.arc(cx, cy, R * 0.56, 0, Math.PI * 2); ctx.stroke();
  ctx.strokeStyle = cyan(0.05);
  ctx.beginPath(); ctx.arc(cx, cy, R * 0.78, 0, Math.PI * 2); ctx.stroke();

  const p = win(t, 0.35, 0.72);
  if (p <= 0 || p >= 1) return;
  const eased = easeOut(p), fade = 1 - p, maxR = Math.min(w, h) * 0.58;

  for (const delay of [0, 0.18]) {
    const wave = clamp((p - delay) / (1 - delay));
    if (wave <= 0 || wave >= 1) continue;
    ctx.strokeStyle = gold((1 - wave) * 0.58);
    ctx.lineWidth = 2.4 * (1 - wave) + 0.6;
    ctx.beginPath(); ctx.arc(cx, cy, maxR * easeOut(wave), 0, Math.PI * 2); ctx.stroke();
  }

  ctx.strokeStyle = gold(fade * 0.9);
  ctx.lineWidth = 1.2;
  for (let i = 0; i < 24; i++) {
    const ang = i * ((Math.PI * 2) / 24) + (i % 2 === 1 ? 0.07 : 0);
    const reach = maxR * (i % 2 === 0 ? 0.92 : 0.72);
    const x = cx + Math.cos(ang) * eased * reach, y = cy + Math.sin(ang) * eased * reach;
    const r = 2.5 + (i % 3) * 0.7;
    ctx.beginPath(); ctx.arc(x, y, r, 0, Math.PI * 2); ctx.stroke();
    ctx.beginPath(); ctx.moveTo(x - r * 0.45, y); ctx.lineTo(x + r * 0.45, y); ctx.stroke();
  }
}
```

### Styles

The CSS only reads the variables the timeline writes, so it has no keyframes of its own.

```css
.scene { position: relative; min-height: 100dvh; overflow: hidden; isolation: isolate;
         background: #0d111a; color: #fff; }
.canvas { position: absolute; inset: 0; width: 100%; height: 100%; pointer-events: none; }

.content {
  position: relative; z-index: 1;
  display: flex; flex-direction: column; align-items: center; min-height: 100dvh;
  padding: calc(40px + env(safe-area-inset-top)) 24px calc(32px + env(safe-area-inset-bottom));
}
.spacer { flex: 1 1 0; }

.header { flex: none; text-align: center;
          opacity: var(--intro-opacity); transform: translateY(var(--intro-y)); }
.eyebrow, .systemLabel, .credited, .balanceLabel, .continueLabel {
  font-family: "Orbitron"; font-weight: 800; line-height: 1;
}
.eyebrow     { color: #5cdfff; font-size: 12px; letter-spacing: 4px; }
.systemLabel { margin-top: 8px; color: #90a1b9; font-size: 9px; letter-spacing: 2.2px; }

.artMotion { flex: none; opacity: var(--art-opacity);
             transform: translate(var(--art-x), var(--art-y)) scale(var(--art-scale)); }
.artFrame {
  position: relative; width: min(232px, 58vw, 34vh); aspect-ratio: 1; overflow: hidden;
  box-shadow: 0 0 34px 2px color-mix(in srgb, #fdc700 46%, transparent);
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 12px), calc(100% - 12px) 100%, 12px 100%, 0 calc(100% - 12px));
}
.artImage {
  object-fit: cover;
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 11px), calc(100% - 11px) 100%, 11px 100%, 0 calc(100% - 11px));
}
.artBorder { position: absolute; inset: 0; width: 100%; height: 100%; overflow: visible; pointer-events: none; }
.artBorder path { fill: none; stroke: color-mix(in srgb, #fdc700 86%, transparent);
                  stroke-width: 1.8; vector-effect: non-scaling-stroke; }

.rewardBlock { flex: none; margin-top: 24px; text-align: center;
               opacity: var(--line-opacity); transform: translateY(var(--line-y)); }
.rewardLine  { display: flex; align-items: center; justify-content: center; gap: 12px; }
.coin        { display: block; background: center / contain no-repeat; }
.rewardCoin  { width: 42px; height: 42px; flex: none; }
.rewardAmount { color: #fdc700; font: 900 48px/1 "Orbitron"; letter-spacing: 1.2px;
                font-variant-numeric: tabular-nums; white-space: nowrap; }
.credited { margin-top: 12px; font-size: 11px; letter-spacing: 2.8px;
            opacity: var(--settle-opacity); transform: scale(var(--settle-scale)); }

.balanceOuter {
  flex: none; margin-top: 24px; padding: 1px; background: #314158; opacity: var(--settle-opacity);
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 12px), calc(100% - 12px) 100%, 12px 100%, 0 calc(100% - 12px));
}
.balancePlate {
  display: flex; align-items: center; gap: 6px; padding: 12px 20px; background: #1d293d;
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 11px), calc(100% - 11px) 100%, 11px 100%, 0 calc(100% - 11px));
}
.balanceLabel { margin-right: 10px; color: #90a1b9; font-size: 9px; letter-spacing: 1.8px; white-space: nowrap; }
.balanceCoin  { width: 18px; height: 18px; flex: none; }
.balanceValue { font: 900 16px/1 "Orbitron"; letter-spacing: .8px; font-variant-numeric: tabular-nums; }

.continueLabel { flex: none; color: #90a1b9; font-size: 10px; letter-spacing: 2.4px; opacity: var(--tap-opacity); }

.flash { position: absolute; inset: 0; z-index: 2; background: #fdc700;
         opacity: var(--flash-opacity); pointer-events: none; }
.tapTarget { position: absolute; inset: 0; z-index: 3; cursor: default; }
.tapTarget:focus-visible { outline-offset: -4px; }

@media (max-height: 679px) {
  .content { padding-top: calc(20px + env(safe-area-inset-top)); padding-bottom: calc(20px + env(safe-area-inset-bottom)); }
  .artFrame { width: min(184px, 58vw, 34vh); }
  .rewardBlock, .balanceOuter { margin-top: 16px; }
}
@media (max-width: 419px), (max-height: 679px) {
  .rewardCoin { width: 34px; height: 34px; }
  .rewardAmount { font-size: 38px; }
}
@media (max-width: 359px) {
  .content { padding-inline: 16px; }
  .balancePlate { padding-inline: 14px; }
  .balanceLabel { margin-right: 4px; letter-spacing: 1.3px; }
}
```

---

# Wiring

```tsx
type Phase = "setup" | "launch" | "reward";
const [phase, setPhase] = useState<Phase>("setup");
const [balance, setBalance] = useState(1000);

// Last step: FINISH SETUP (DECIDE LATER clears the club picks first)
const finishSetup = () => setPhase("launch");

const onLaunchDone = useCallback(() => {
  saveProfileSetup(result);       // name, avatar, banner, sport, leagues, clubs
  completeOnboarding();           // mark the account as onboarded
  setBalance(readWallet().coins); // a new wallet opens with 1,000
  setPhase("reward");
}, [result]);

if (phase === "launch") return <LaunchCountdown onEnter={onLaunchDone} />;
if (phase === "reward")
  return <CoinReward amount={1000} balanceAfter={balance} onComplete={() => router.push("/")} />;
```

---

# Colours, fonts and assets

| Name | Value |
|---|---|
| Page | `#0d111a` |
| Cyan (countdown, `WELCOME BONUS`) | `#5cdfff` |
| Gold (amount, glow, flash, burst) | `#fdc700` |
| Muted labels | `#90a1b9` |
| Balance edge / plate | `#314158` / `#1d293d` |
| Vignette | `#070c1f` |
| Arena base | `#02060f` → `#06121f` → `#01040a` |

**Fonts:**
- Orbitron 800 for the labels.
- Orbitron 900 for the countdown digits, the amount and the balance.
- Space Grotesk 700 for `ENTERING STATOZ…`.

| Asset | Path | Note |
|---|---|---|
| Arena photo | `/assets/backgrounds/penalty_arena.png` | Countdown background |
| Coin pack art | `/assets/shop/coins/rookie.png` | 1024 × 1024. The file is actually JPEG data despite its `.png` name. |
| Oz coin icon | `/assets/icons/oz_coins.svg` | Used at 42px, 34px and 18px |
