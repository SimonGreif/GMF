# 💨 Guess My Fart

A tiny, dependency-free web toy: tap the big button, rip a random synthesized
fart, and — in **Guess mode** — figure out which one you just heard.

Everything lives in a single `index.html`. No build step, no frameworks,
no audio samples: every sound is synthesized live with the Web Audio API.

## Features

- **13 hand-tuned fart presets** (The Classic, The Ripper, The Silent Killer, …)
- **Free play** — tap to rip a random one, with particles, rings and clouds
- **Guess mode** — a mystery fart plays, you pick from 3 options; score,
  streak and best-streak tracking (persisted in `localStorage`)
- **Realistic synthesis** — each sound is built from:
  - a saturated sawtooth "body" (tanh waveshaper)
  - band-passed noise "air"
  - an *irregular* flutter: the sputter LFO's rate wobbles and is perturbed
    by low-passed noise, so no two cycles sound alike
  - body-resonance peaking filters (~170–280 Hz) tuned so phone speakers
    can actually reproduce the sound
  - per-tap randomization of pitch, rate and length — no two farts are equal
- **Master limiter** — a compressor on the master bus so overlapping sounds
  never clip
- **Haptics** — per-sound vibration patterns where supported
- **Accessibility** — `aria-live` status, focus-visible outlines, full
  keyboard support (Space/Enter = rip, 1–3 = guess, M = mute),
  `prefers-reduced-motion` respected, pinch-zoom not disabled

## Running

Open `index.html` in any modern browser. That's it.

> iOS note: audio starts on the first tap (browsers require a user gesture
> to unlock the AudioContext).

## Credits

Created by Šimi based on an idea with Pepé.
