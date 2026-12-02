# Margaret's Phone

A simple, easy-to-read phone for Margaret, who loves calling family and friends and sharing photos. Small text, confusing icons and accidental taps make ordinary phones frustrating, so this design focuses on:

- **Big, clear text** (Atkinson Hyperlegible, a font made for low vision) and high contrast
- **Large buttons with words, not just icons**, spaced apart to avoid mis-taps
- **"Are you sure?" steps** before calling or sending a photo
- **Back and Home buttons on every screen**, so she can't get lost

## Try it

Open the live phone in any browser (works on a real phone too): **https://hcavataio.github.io/MargaretsPhone/**

The whole app is one file, `index.html`, so GitHub Pages serves it as-is. To change the people, appointments, messages or photos, edit the *Sample content* section near the top of the script in `index.html`.

## Features

- **Call:** tap a name, confirm, and call. Speaker button and a big End call button.
- **Messages:** see new messages, have them read out loud, reply by typing, by voice, or with one-tap quick replies, or start a new message.
- **Calendar:** today's and tomorrow's plans in plain language.
- **Photos:** browse, pick a family member, confirm, and share.
- **I need help:** two taps to call family or 911.

## Design files

The `design/` folder holds the prototype screens from Claude's Design canvas:

| File | What it is |
| --- | --- |
| `SimpleList.dc.html` | **Option C (chosen):** one simple list, dark and high contrast. Fully clickable. |
| `Main.dc.html` | Option A: four big colored buttons. Clickable. |
| `PeopleFirst.dc.html`, `PeopleFirstPerson.dc.html` | Option B: people first (static screens). |
| `canvas.json` | How the screens are laid out on the canvas. |

These files run inside the Design canvas, not on their own in a browser (`index.html` is the standalone version of Option C). Design canvas: https://claude.ai/artifact/4sYR2tgQZFPFCiaXCpoiec

Names, appointments, messages and photos are sample content.
