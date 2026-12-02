# Amber Monochrome Theme

Custom Omarchy theme: retro CRT amber phosphor monochrome.

## Maintaining This File

This file records design intent and working rules only.

- Do not record concrete values here: hex colors, blend ratios, sizes, or other parameters. The theme files are the source of truth for values.
- Do not describe how a file or override is implemented, or how Omarchy processes it. Read the file or Omarchy itself instead.
- Tweaking a value or an implementation does not require updating this file. Update it only when the design intent or a working rule changes.

## Design Concept

- Deep warm-black background, like old CRT glass, with soft glowing amber text
- A single accent is reserved for the brightest highlights
- Every color stays in the black, dark amber-brown, golden amber, bright amber family; no cool grays or unrelated hues
- Alerts stay within the amber family and still read on an amber tube
- Text-heavy surfaces stay close to neutral, with only a hint of amber

## Local Development

After editing theme files, re-apply the theme with `omarchy theme refresh` (or `omarchy theme set <name>`). Saving a file is not enough.

## Public Repository

This repo is public. Keep committed docs and messages useful to any reader, not just this machine.

- Do not commit host-specific paths, clone names, or "this machine" setup
- Describe workflows in generic terms so they apply to anyone installing or developing the theme
- Commit messages follow the existing English history; do not mention local checkout layout or unpublished machine state
