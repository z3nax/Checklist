# Checklist — Offline Mobile Web App

A minimalist, offline-ready mobile checklist web application featuring tactile square checkboxes, zero-shake press-and-hold deletion, and a Thanos-snap dust disintegration effect.

## Features

- **Mobile-First Design:** Tailored to a `414px × 896px` mobile viewport with a clean device frame on desktop and seamless full-bleed scaling on phones.
- **Tactile Square Checkboxes:** Tap any `24px × 24px` rounded square checkbox (or row) to mark a task complete with vibrant green (`#34C759`) feedback and clean strikethrough typography.
- **Zero-Shake Press & Hold to Delete:** Press and hold (`450ms`) on any checklist card to reveal a floating red trash badge on the top-right corner without jarring shake animations.
- **Thanos-Snap Dust Disintegration:** Deleting an item sweeps a left-to-right dissolve across the card while emitting theme-matched ash and paper dust particles before smoothly collapsing the row.
- **Light & Dark Mode:** Toggle between crisp Light Mode and true-black Dark Mode from the top-right header icon.
- **Offline & Local Storage Persistence:**
  - Zero external network dependencies (uses native system fonts and inline SVG icons).
  - Automatically saves tasks, theme preference, and unsent input drafts in `localStorage`.
  - Includes Progressive Web App (PWA) standalone meta tags and a cache-first Service Worker so it works offline even when added to your phone's Home Screen.

## How to Use

1. **Complete a Task:** Tap the square checkbox on the left of any item to turn it green.
2. **Reveal Delete Option:** Press and hold any checklist card for `0.45s` until the red trash icon appears in the top-right corner.
3. **Disintegrate & Remove:** Tap the top-right red trash icon to turn the card into drifting dust. Tap anywhere else to dismiss the delete icon.
4. **Add New Tasks:** Type into the bottom `Add a task...` input bar and tap the blue up-arrow button (or press `Enter`).
5. **Switch Themes:** Tap the moon/sun button in the top-right header to toggle Dark Mode.
