# Design: Cannonball Frog

Two things are described here: the fidget (`widget.json`), which the park draws, and the page around it (`dist/index.html`), which shows it on its own.

## Overview

The visitor walks through a park at night and should understand the fidget from ten metres away: a toy circus cannon, a frog in the muzzle, a big
cushion, and a loop of lamps that shows the way from one to the other. It looks like a shiny toy: thick shapes, glossy plastic, strong colours, gold
trims. The frog is the only soft figure.

The page stays out of the way. It has one name, one button and the 3D view, and nothing else.

## Colors

### The fidget (`widget.json`)

| Colour | Look | Job |
|---|---|---|
| `#f0222f` red | plastic | barrel, tyres, stripes of the cushion stand |
| `#2a5bff` blue | plastic | stage, carriage, hubs, helmet |
| `#ffc02e` gold | metal | muzzle, bands, stage edge, piping, frame of the loop |
| `#ffc21a`, `#ffb31a` warm gold | plastic with a glow, or glow | stars |
| `#ff4fa0` pink and `#ffc414` yellow | plastic | the cushion, and only the cushion |
| `#5fd63a` green, `#e6ff9e` belly, `#ffb52e` hands and feet | toon | the frog, and only the frog |
| `#ff3040` with `#ffffff` stripes | plastic | scarf |
| `#ffe27a`, `#ff8fc4`, `#8fe8ff` | glow | lamps |
| `#1b1f6b` with `#ffe27a` or `#8dffb0` letters | sign | the front sign, and the brighter sign at the dark back |

### The page (`dist/index.html`)

| Value | Job | Contrast, computed from the two values |
|---|---|---|
| `#05060c` | page background | |
| `#ffffff` | name, focus ring | 20.23:1 on the page background |
| `#ff4b1f` | the button, the only filled action | |
| `#14181b` | label of the button | 5.34:1 on the button |
| `#2a0d10` with `#ffd9d2` | list of problems, only when `widget.json` is broken | 13.84:1 |

The values are written in the `<style>` block. There are no custom properties and there is no light theme, because it is always night in the park.

## Typography

| Role | Font | Size |
|---|---|---|
| Name (`h1`), and the signs on the fidget | Dela Gothic One 400, from `display.woff2`, fallback `sans-serif` | `clamp(20px, 4vw, 30px)`, line height 1.1 |
| Button | `system-ui`, 600 | 19px, line height 1.4, on one line. 17px in a low, wide window |
| Problems | `ui-monospace`, 500 | 15px, line height 1.6 |

## Layout

- The canvas fills the window. The name sits 20px from the left and 16px from the top. The button is centred, 22px from the bottom or at the safe area.
- One breakpoint, for a phone on its side: `(min-aspect-ratio: 3/2) and (max-height: 520px)`. There the button moves to the right corner, 12px from the
  edge or at the safe area, with 12px side padding, so that it does not cover the name on the stage.
- The name scales with the window, and below an aspect ratio of 0.8 `viewer.js` moves the camera 1.5 times further away, so
  the whole fidget stays visible on a phone.
- Checked at 320x640, 390x844, 568x320, 667x375, 844x390 and 1440x900: no horizontal scroll, and the name and the button are in view.
- In the fidget, the stage is 2.56 m wide and 1.72 m deep, and the loop is 2.88 m high. The cannon is on the left, the cushion on the right, and the
  loop of lamps stands behind both. The frog flies in front of it.

## Elevation & Depth

The name has a soft dark text shadow, so that it stays readable over sparks. The button is flat. All other depth is real geometry: stars are raised
plates, signs stand 2 to 6 mm in front of the stage, and the barrel is hollow.

## Shapes

- Page: one radius, 14px, on the button.
- Fidget: round edges everywhere, rings as piping, and one five-pointed star in several sizes on the barrel, hubs, stage, helmet and loop.

## Components

- **Button** (`#press`): 55px high, 52px in a low, wide window. Its label comes from `button` in `widget.json`. Hover: pointer cursor. Focus: 3px white ring, 3px away. While the
  fidget moves it is `disabled` at 55% opacity. Enter and Space on the page press it too.
- **View** (`#view`): a canvas with `role="img"` and a label. Drag turns the camera, the wheel moves it closer.
- **Problems** (`#problems`): `role="alert"`, hidden while the file is right.

### Motion of the fidget

| Time | What happens |
|---|---|
| At rest | The frog breathes and blinks, the scarf waves, a small ember waits on the fuse |
| Press, 4 s | The fuse burns for 1 s and the frog ducks with its arms at its sides. Bang: the arms go up, it flies the loop for 1.5 s, and the lamps light up as it passes. It sinks into the cushion and bows. The surprise: the cannon bows too |
| Wait, two acts of 6 s | Both acts: two bounces, a hop into the barrel with the arms at the sides, a new fuse, a bang. Act one: one loop and a bow. Act two: a turn in the air, a somersault into the barrel, a double loop and two pirouettes |
| End, 1.9 s | The frog hops back and lands in the barrel with a plop, a puff of smoke comes out, and the fuse springs up again |

With `prefers-reduced-motion` the viewer stops the movement at rest. The movement after a press stays, because the visitor asked for it.

## Do's and Don'ts

- Keep green for the frog and pink for the cushion. They are what the eye follows.
- Every lamp and star touches the frame, the barrel or the stage. Nothing floats. The stars of the loop sit about 5 to 9 mm deep in its tube.
- Keep the frog's arms at its sides (`armL` +118 and `armR` -118 degrees from rest) while it is below the rim. Anything wider goes through the barrel.
- The frog's `fly`, the `cannon` and the `barrel` move at the same moments. Change one, and change the others.
- The wait starts and ends with the frog standing on the cushion. `done` starts there too.
- Change the page only in `dist/index.html`. The `index.html` in the root belongs to the park.
