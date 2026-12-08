# VAULT // 3D: Design

Date: 2026-12-07 · Status: draft, waiting for Jeremy's OK

## Intent and why

VAULT // 3D is a savings-goal app for a school app/game competition. Your money lives inside an interactive 3D
vault: depositing drops a bar inside, spending lifts one out, and the vault upgrades as you get closer to your goal.
It should be **genuinely useful** (hitting a goal, catching impulse buys and subscription leaks) and **fun to touch**
(the vault is a toy, not a chart).

It is judged on a 100-point rubric: Functionality 30, Utility & Concept 25, Visual Design 25, Build & Deployment 20.
Judges will open a public link on a phone or a computer with no setup, so the first ten seconds matter most.

The heart of the app is the vault and the deposit/spend moment. Everything else is built around it.

## Goals

- A live public link on GitHub Pages that works on phones and computers.
- An interactive 3D vault (drag to spin, tap to open/close) whose contents and tier reflect real savings.
- Four tabs: **Vault**, **Impulse**, **Leaks**, **Survive** (details below).
- Data saves automatically on the device (`localStorage`). No accounts.
- A clean, documented repo (`README.md` + `BUILD_SPEC.md`) that publishes itself on every push to `main`.

## Non-goals

- No backend, no login, no syncing between devices.
- No real bank connections, no real payments, no investment advice.
- No multi-currency; amounts are plain dollars (`$`).

## Anti-goals (would be a failure even if it works)

- The generic "AI" look: purple/cyan neon glow, glassmorphism, gradient text, emoji labels.
- A spreadsheet with a 3D picture stuck on: the vault must react to what you do.
- Anything a judge can break: dead buttons, blank 3D area, lost data after a reload, layout overflowing on a phone.
- Slow on an average phone (target 60fps; never a stutter when a bar drops in).

## Constraints

- Hosted on GitHub Pages from the public repo `EvoCat123/vault-3d`. The site must work at
  `https://evocat123.github.io/vault-3d/`, so all asset paths are relative (`base: './'`).
- Must work offline once loaded: no runtime calls to other sites (fonts and libraries are bundled at build time).
- Sounds are made in code (Web Audio API), never audio files.
- Any 3D model files that are added later must be **CC0** (free, no strings attached). The vault itself uses none.

## Approaches considered

1. **React + Vite + Tailwind + Three.js, published by a GitHub Action (chosen).** The standard modern setup that
   judges recognise, which helps the 20 "build & deployment" points. Components keep four tabs and shared state
   manageable. Needs a build step, which the GitHub Action does automatically.
2. **Plain HTML/CSS/JS files, no build.** Simplest to host, but scores worse on "clean setup files" and gets messy
   with four tabs, shared state and a game.
3. **A ready-made 3D vault model plus a simple page.** Free safe models are usually one solid piece, so the door,
   wheel and bolts could not animate. Rejected for the vault; models are still allowed for small extras later.

Jeremy agreed to approach 1 and to build the vault from code shapes, with optional CC0 models for extras.

## Tech decisions

- React 18 + Vite, Tailwind CSS, Three.js (via `@react-three/fiber` + `@react-three/drei` is the builder's call;
  plain Three.js inside one React component is also fine), `lucide-react` icons.
- `vite.config.js` sets `base: './'`.
- `.github/workflows/deploy.yml` uses the official GitHub Pages actions to build and publish on every push to `main`.
- PWA basics: `manifest.json` and app icons so it can be added to a phone home screen. A service worker is optional.
- Fonts self-hosted through npm packages (for example `@fontsource/...`), never loaded from Google at runtime.
- Unit tests with Vitest for all money maths and saving/loading. CI runs tests and the build before publishing.

## Look

Industrial hardware, in the spirit of Teenage Engineering, Nothing and Braun. Matches the mock-up Jeremy shared:
dark graphite panels, thin 1px borders, monospace numbers, and only two loud colours.

| Token | Graphite (dark, default) | Titanium (light) |
| --- | --- | --- |
| Background | `#111315` | `#ECECE7` |
| Card | `#1A1D21` | `#FFFFFF` |
| Border | `#2A2F36` | `#D6D6CF` (builder may tune) |
| Text | `#F4F4F1` | `#141618` |

Accents (both themes): Signal Orange `#FF5500` (spend, primary actions, bolts), Vault Emerald `#10D98A` (deposits,
progress, "on track"), Alert Red `#FF3B30` (over budget, leaks).

Type: a clean geometric sans for headings and labels; a monospace with `font-variant-numeric: tabular-nums` for every
amount, date and percentage. Exact fonts are the builder's call.

## Layout

**Computer (wider than ~900px):** split screen. Left ~55% is the 3D vault with a small overlay: app name, `DEMO`
badge when demo data is showing, status pill (`ON TRACK` / `CAREFUL` / `OVER BUDGET`), and bottom-left tier name,
balance and percent. Right ~45% is the tab bar and the active tab.

```
+---------------------------+-------------------+
| VAULT // 3D  DEMO  ON TRACK| Vault Impulse ... |
|                           | [goal card]       |
|        [3D vault]         | [weekly budget]   |
|                           | [+ Deposit][-Spend]|
| TIER 2 · CARBON  $640 53% | [recent activity] |
+---------------------------+-------------------+
```

**Phone:** top ~40% is the vault with floating balance and days-left pills; the middle scrolls with the active tab;
a fixed bottom bar holds the four tabs, padded for the phone's safe area. Nothing scrolls sideways at 360px wide.

## The 3D vault

- Built from code shapes (boxes, cylinders): body, hinged door, spoke wheel, locking bolts, interior shelves, plinth
  on a subtle grid floor. Studio lighting, soft shadow.
- Drag to orbit (mouse and touch, limited angles so it never flips upside down). Tap/click the vault to open or close
  the door.
- **Contents** grow with `% funded` of the active goal: more bars fill the shelves as you save. The user picks
  what is inside: **Gold Bars**, **Emerald Energy Cells**, or **Cash Stacks**.
- **Deposit moment:** door swings open, the bolts and wheel spin, the new bar(s) drop in and settle with a small
  bounce, the door clunks shut, with sound.
- **Spend moment:** door opens, bar(s) lift out and fade away. It should feel a little bit like a loss (Claude's call;
  Jeremy can change it). The door closes.
- **Tiers** by `% funded`: 0–39% **Steel Safe** (compact brushed steel), 40–74% **Carbon Vault** (dark plates, dual
  bolts, accent rails), 75–100% **Titanium Reserve** (titanium and gold trim, lit crown bar on top). Crossing a tier
  plays a short upgrade animation.
- **Status light** on the vault and the status pill: emerald when on track, amber while an Impulse price is being
  previewed on the Impulse tab or weekly spending is at 75%+ of the limit, red when over the weekly limit.
- If WebGL is not available, show a flat drawn vault (SVG) with the same numbers so nothing looks broken.
- Respect "reduce motion": skip the bounces and swings, keep instant state changes.

## Tab 1: Vault

- **Goals:** create, edit, delete and switch goals. A goal has a name, a target amount, a planned weekly saving
  amount, and shift pay (what one work shift earns). Exactly one goal is active; the vault shows the active goal.
- **Goal card:** name, `balance / target`, percent, progress bar, and **days left** with a projected hit date.
- **Weekly budget meter:** spending this week (Monday to Sunday) against one weekly limit shared by all goals. Tap the
  meter to edit the limit. Turns amber at 75%, red above 100%.
- **Goal reached:** at 100% the goal card shows "Goal reached" with a short vault celebration. Deposits still work;
  the vault stays full and the percent shows 100% (the balance can go above the target).
- **Quick logger:** big `+ Deposit` and `− Spend` buttons, amount presets, a custom amount, and a category: Food,
  Fun, Gear, Transit (spends) or Job Shift, Side Hustle, Allowance (deposits).
- **Recent activity:** newest first, with one-tap delete and an undo toast.
- **Vault contents selector:** Gold Bars / Emerald Energy Cells / Cash Stacks.

## Tab 2: Impulse ("Should I buy this?")

- Enter a price (presets `$15 Food`, `$65 Game`, `$140 Shoes`) and an optional item name.
- The verdict card updates live: **Goal delay** (`+N days`), **Work cost** (`N.N shifts`), **Vault impact**
  (`53% → 41%`). While a price is entered, the vault status light is amber.
- **Skip it & lock into vault:** adds the price to a lifetime "Impulse money dodged" counter and plays the vault
  lock animation. It does not change the balance.
- **Buy anyway:** logs it as a spend from the active goal.

## Tab 3: Leaks (subscriptions)

- Add, delete and toggle monthly subscriptions (name + monthly price).
- **Annual drain** of the active ones (for example `−$720/year`) and **days of saving** that money equals.
- Toggling one off shows what you get back per year and in days toward the goal.

## Tab 4: Survive (30-day money game)

- A 2-minute game, played with pretend money. It never touches the real goals or activity.
- Start: pretend cash and a mood/energy meter. Each turn shows a realistic situation (concert invite, cracked phone
  screen, extra Saturday shift, flash-sale FOMO, reselling old gear, a hidden free-trial charge...) with two or three
  choices. Each choice changes cash and mood, and the vault reacts (bars in or out). While the game runs, the vault
  shows the pretend cash against a pretend target; leaving the tab or finishing returns it to the active goal.
- About 10 turns cover the 30 days, drawn from a pool of at least 20 situations so replays differ.
- End: report card with rank **S / A / B / C** from final cash and mood, plus a saved personal best.

## Data and maths

- Everything is saved in `localStorage` under one key, with a version number so the format can change later.
  Bad or missing saved data falls back to a fresh start instead of crashing.
- Each goal's balance is the sum of its activity (deposits minus spends), so deleting an entry changes the balance.
  Deposits add to the active goal; spends take from it. A spend larger than the balance is limited to the balance,
  with a short message, and deleting a deposit that would push the balance below zero is refused with a message
  (Claude's calls). Deleting a goal deletes its activity, after a confirm.
- Daily saving rate = weekly saving amount ÷ 7.
  - Days left = (target − balance) ÷ daily saving rate, rounded up. If the rate is 0, show "set a weekly amount".
  - Goal delay for a price = price ÷ daily saving rate, rounded up.
  - Work cost = price ÷ shift pay, one decimal.
  - Vault impact = percent now → percent after taking the price out of the balance.
  - Leak days = yearly cost ÷ daily saving rate, rounded up.
- Weekly budget counts spends dated in the current Monday-to-Sunday week, local time.

## Demo mode, sound and theme

- **First visit** loads realistic demo data (three goals, the laptop goal at about 53%, a week of activity, four
  subscriptions) and shows the `DEMO` badge, so judges see a full vault right away.
- **Start fresh** (one tap, with a confirm) clears everything so they can enter their own numbers. A **Load demo**
  option brings the sample back.
- **Sound** on/off toggle; mechanical clicks, door clunk and bar drops made with the Web Audio API. Sound starts only
  after the first tap (browser rule).
- **Theme** toggle: Graphite (dark, default) and Titanium (light). Both are saved.

## Build order

1. Skeleton: Vite/React/Tailwind setup, layout for computer and phone, empty tabs, theme tokens.
2. The 3D vault with tiers, contents and the open/close door.
3. Vault tab: goals, deposit/spend with the drop-in/lift-out animations, budget, activity, saving.
4. Publish on GitHub Pages; Jeremy tests on his phone and computer.
5. Impulse tab. 6. Leaks tab. 7. Survive game.
8. Demo mode, sound, light theme. 9. `README.md` and `BUILD_SPEC.md`. 10. Final judge-style test.

Each step is its own pull request that Jeremy reviews before merging.

## Left to the builder

Exact fonts; Three.js wrapper choice; exact animation timings and easing; preset amounts; exact game situations,
numbers and rank thresholds; app icon design; light-theme border tint.
