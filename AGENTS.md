# Agent instructions

## Purpose

- Learn C and assembly for small PIC microcontrollers by working through the
  Gooligum tutorials: https://github.com/gooligumelec/PIC-tutorials
- This is the owner's "fun" primary skill, worked on mostly on Fridays and
  often recorded on video
- C is 2 with a goal of 4; assembly is 1 with no goal decided yet. Scores are
  maintained in https://github.com/rwxrob/learning, not decided by agents
- Longer term this is a building block toward computer engineering

## Helping

- The point is learning: explain and guide, and let the owner write lesson
  solutions unless asked to write them

## Layout

- One folder per lesson under a PIC family folder (`baseline/`, later
  `midrange/` and `enhanced/`), named `NN-short-name`
- Each lesson has `README.md` (notes, what broke, video link), `asm/` and `c/`

## Tools

- Port the examples to current tools: XC8 (`xc8-cc` for C, `pic-as` for
  assembly). The tutorials use older tools, including MPASM, so note the
  differences in each lesson's notes
- The tutorial author offers no support
- The host is Ubuntu under WSL2; a USB programmer must be passed through from
  Windows (for example with `usbipd`)
- `setup` only checks for tools; keep it safe to run repeatedly

## Open questions

Ask rather than assume, and record the answers here:

- Which Gooligum board and PIC devices are on hand
- Which programmer is on hand, and whether current tools support it
- Which XC8 version to use

## Licensing

- This repo is CC BY-SA 4.0 because lesson code is adapted from the tutorials;
  credit Gooligum and say what was changed
- Do not commit the tutorial ZIP or PDF files; link to them
- Commit source and notes only, never build output

## Git and GitHub

- Never commit or push directly to `main`; use a branch and a pull request,
  ideally one per lesson
- Sign every commit and never bypass signing
- Squash merge only, and only when asked to
- The repo is public, so don't commit private details. Never change its
  visibility without being asked

## Maintenance

- Update this file when new preferences, conventions, or facts are established
