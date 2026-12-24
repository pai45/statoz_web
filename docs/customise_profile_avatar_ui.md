# "CUSTOMISE PROFILE" avatar picker

This overlay opens from the pencil on the profile hero. The player picks the face their profile wears. The pick is held inside the overlay until **DONE** is pressed. Closing it any other way keeps the avatar that was already saved.

---

## 1. Layout

```
┌╱──────────────────────────────────────────────╲┐
│  CUSTOMISE PROFILE                          ✕  │  header
├────────────────────────────────────────────────┤
│                  ┌──────────┐                  │
│                  │ preview  │                  │  110px live preview
│                  └──────────┘                  │
│   ──────────────────────────────────────────   │  divider
│        ┌✓──────┐  ┌───────┐  ┌───────┐         │
│        │ Adams │  │ Bell. │  │ Raph. │         │  3-column grid
│        └───────┘  └───────┘  └───────┘         │
│        ┌───────┐  ┌───────┐  ┌───────┐         │
│        │ Cama. │  │ Ndiaye│  │ Rodri │         │
│        └───────┘  └───────┘  └───────┘         │
│                                                │  (body scrolls)
├────────────────────────────────────────────────┤
│  ┌╱────────────────── DONE ─────────────────╲┐  │  footer
└╲──────────────────────────────────────────────╱┘
```

---

## 2. Overlay shell

| Part | Design |
|---|---|
| Scrim | Fixed over the whole screen, z-index 50, `rgb(0 0 0 / 84%)`. Clicking it closes without saving. |
| Panel position | **Phone:** full width, docked to the bottom. **From 640px:** centred, max width **640px**. |
| Panel height | Fixed, not hugging its content: **92dvh** on a phone, **88dvh** from 640px. |
| Shape | 12px octagon (all four corners cut 12px) |
| Edge | Two stacked clipped layers. The back layer is cyan `#5cdfff` at **55%**; the front layer, inset 1px, is the page `#0d111a`. The result is a 1px cyan edge that follows the cut corners. |
| Shadow | `filter: drop-shadow(0 6px 0 #04060b)`, a hard 6px block underneath with no blur |
| Inside | Column: header, divider, scrolling body, footer |

### Header

| Part | Design |
|---|---|
| Row | Padding 16px 18px 14px, items centred, 10px gaps |
| Title `CUSTOMISE PROFILE` | Orbitron 900, **11px**, line height 1, letter spacing .12em, cyan `#5cdfff`. It fills the row. |
| Close `✕` | **36 × 36px** button with a 20px icon, pulled 6px into the right padding. Muted `#90a1b9`, white on hover. |
| Divider | 1px, full width, `#243654` |

### Footer

| Part | Design |
|---|---|
| Box | 1px top border `#243654`. Padding 16px on the top and sides; the bottom is 16px or the safe-area inset, whichever is larger. |
| `DONE` button | Full width, **44px** tall, 10px octagon. Fill: cyan `#5cdfff`. Text: Space Grotesk 600, **14px**, no letter spacing, `#081019`, centred. |
| Hover / press | Lifts 1px and brightens to 110% (150ms). It drops back when pressed. |

The button is set to glow, but the cut-corner clip also hides the glow, so none shows (as in the screenshot). If you want a glow, put it on a wrapper outside the clip.

---

## 3. Body

Padding 20px on the top and sides, 24px at the bottom. Contents are centred in a column, and the body scrolls inside the panel when the grid is taller than the space.

### Live preview

| Property | Value |
|---|---|
| Size | **110 × 110px**, square corners |
| Border | **2px** cyan `#5cdfff` |
| Fill | `#1d293d`, behind the image |
| Image | The chosen avatar, `object-fit: cover`, anchored to the top. It updates the moment a tile is picked. |

### Divider

20px below the preview. 1px, full width of the body (inside the 20px padding), `#243654`.

### Avatar grid

| Property | Value |
|---|---|
| Position | 20px below the divider, centred |
| Grid | **3 columns**, **16px** gaps, full width up to a **460px** maximum |
| Tile size | Square. That's about **142px** each at the 460px maximum, and `(screen width − 72px) ÷ 3` on a phone. |
| Role | `radiogroup` labelled "Avatar". Each tile is a `radio` named by the player's name. |

### Avatar tile

| State | Design |
|---|---|
| Resting | Square corners. Fill: `#0f172b`. Border: 1px `#20293e`. |
| Hover | Border turns `#45556c` and the tile lifts 1px |
| Selected | Border: **2px** lime `#51ff94`. Glow: `box-shadow: 0 0 14px -2px` lime at 18%. |
| Seal (selected only) | A **26 × 26px** lime square in the top-left corner with a **17px** check mark in `#0d111a` |
| Image | The portrait fills the tile, `object-fit: cover`, anchored to the top |
| Transition | Border, glow, fill and lift change over 150ms |

The tile is the same control the onboarding avatar step uses, so picking a face looks the same in both places.

---

## 4. Avatars

These six always show, in this order:

| # | Label | Image |
|---|---|---|
| 1 | Adams | `/assets/avatars/adams.webp` (navy background, chosen in the screenshot) |
| 2 | Bellingham | `/assets/avatars/bellingham.webp` (lilac) |
| 3 | Raphinha | `/assets/avatars/raphinha.webp` (yellow) |
| 4 | Camavinga | `/assets/avatars/camavinga.webp` (blue) |
| 5 | Ndiaye | `/assets/avatars/ndiaye.webp` (light grey) |
| 6 | Rodri | `/assets/avatars/rodri.webp` (red) |

Portraits of player cards bought in the shop are added after these six, labelled with the player's short name. Extra rows make the body scroll.

---

## 5. Behaviour

| Action | Result |
|---|---|
| Open | The overlay starts on the saved avatar (or Adams if the saved one is unknown). Focus moves into the panel and the page behind stops scrolling. |
| Tap a tile | That tile becomes selected and the preview changes. Nothing is saved yet. |
| `DONE` | Saves the chosen avatar and closes |
| `✕`, scrim, or Escape | Closes **without saving** |

---

## 6. Motion

| Moment | Motion |
|---|---|
| Scrim | Fades in over 160ms, ease-out |
| Panel on a phone | Rises **16px** and fades in over 240ms, `cubic-bezier(.16, 1, .3, 1)` |
| Panel from 640px | Scales from **.97 → 1** and fades in, with the same 240ms and curve |

```css
.scrim { animation: fade-in 160ms ease-out both; }
@keyframes fade-in { from { opacity: 0; } }

.sheet { animation: sheet-up 240ms cubic-bezier(.16, 1, .3, 1) backwards; }
@keyframes sheet-up { from { transform: translateY(16px); opacity: 0; } }

@media (min-width: 40rem) {
  .sheet { animation-name: sheet-in; }
}
@keyframes sheet-in { from { transform: scale(.97); opacity: 0; } }
```

---

## 7. Shapes

```css
/* 12px octagon: the panel */
--clip-panel: polygon(12px 0, calc(100% - 12px) 0, 100% 12px, 100% calc(100% - 12px),
                      calc(100% - 12px) 100%, 12px 100%, 0 calc(100% - 12px), 0 12px);

/* 10px octagon: the DONE button */
--clip-field: polygon(10px 0, calc(100% - 10px) 0, 100% 10px, 100% calc(100% - 10px),
                      calc(100% - 10px) 100%, 10px 100%, 0 calc(100% - 10px), 0 10px);
```

---

## 8. Colours and fonts

| Name | Hex |
|---|---|
| Scrim | `rgb(0 0 0 / 84%)` |
| Panel fill | `#0d111a` |
| Panel edge | `#5cdfff` at 55% |
| Panel shadow | `#04060b` |
| Dividers | `#243654` |
| Title, preview border, DONE fill | `#5cdfff` |
| DONE text | `#081019` |
| Preview fill | `#1d293d` |
| Tile fill | `#0f172b` |
| Tile border / hover | `#20293e` / `#45556c` |
| Selected edge and seal | `#51ff94` |
| Close icon | `#90a1b9`, white on hover |

**Fonts:** Orbitron 900 for the title, and Space Grotesk 600 for `DONE`.
