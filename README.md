# Checklist PWA

A mobile-first, gesture-driven Checklist Progressive Web App built with HTML5, CSS, and Vanilla JavaScript, persisting state in `localStorage`.

## Features

* **Two-View Navigation (`Main Page` & `Categories`):** Switch between your general task list and organized category folders via the bottom pill switcher.
* **Custom Emoji Categories:** Create folders with any emoji from your device keyboard, view remaining task counts per folder, and tap a folder's emoji badge to edit its name or emoji, or delete the category.
* **Press & Hold `+` Category Assignment:** Tap `+` to add a task directly to the active list, or press and hold `+` (`450ms`) to pick a category folder.
* **Long-Press Task Removal & Thanos Dust Animation:** Press and hold any task card (`480ms`) to reveal the corner `×` badge; tapping `×` disintegrates the card into drifting canvas particles.
* **Persistent Dark & Light Theme:** Toggle between light and dark mode with automatic system-preference fallback and `localStorage` persistence.
* **Gesture & Selection Lock:** Prevents accidental text selection and context menus outside input fields, with `visualViewport` height syncing for mobile keyboards.

## Tech Stack

* **Markup & Styling:** HTML5, CSS3 custom properties, safe-area inset handling, and `visualViewport` layout syncing
* **Scripting:** Vanilla JavaScript (`ES6+`) and HTML5 `<canvas>` particle animation
* **Storage:** Browser `localStorage` for tasks, categories, and theme preference

## Usage

1. Open the app in a mobile or desktop browser (or add it to your Home Screen as a PWA).
2. Type a task in **Add a task...** and tap **`+`** to add it to **Main Page** (or to the currently opened category folder).
3. **Press and hold `+`** to open the **Add to Category** picker and assign a task to a specific folder.
4. Tap **Categories** in the bottom pill bar to browse folders, tap **`New Category`** to add a folder with a custom keyboard emoji, or tap a folder's emoji badge to rename, change its emoji, or delete it.
5. **Press and hold** a task card to reveal its **`×`** button and trigger the dust disintegration effect.
