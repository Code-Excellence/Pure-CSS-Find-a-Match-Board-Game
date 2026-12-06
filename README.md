# Pure-CSS-Find-a-Match Board Game

A **Find a Match** board game built using **pure HTML `<table>` and CSS without JavaScript**, crafted as a personal self-practice project to explore layout structure, visual polish, and pure-CSS interaction mechanics. Built to showcase craft and technical discipline over repository count, it demonstrates how a traditional table grid and modern CSS can come together into a tactile, expressive interface.

## Live Demo

- **View Live Project:** [https://code-excellence.github.io/Pure-CSS-Find-a-Match-Board-Game/](https://code-excellence.github.io/Pure-CSS-Find-a-Match-Board-Game/)

## Philosophy & Craft Vision & Learning Context

This project belongs to my ongoing CSS learning journey and self-practice—not client work. Real growth as a developer comes from working thoughtfully with the tools at hand, understanding core mechanics deeply, and pushing visual craft rather than inflating repository numbers with superficial builds. Instead of inflating repository counts with superficial builds, the focus is on **craft, creative problem-solving, and mastering core tools**: seeing how far pure HTML tables and CSS can go without relying on JavaScript.


## About the Project

Designed around a pure HTML `<table>` structure and styled purely with CSS, this board game focuses on layout precision, surface depth, and state-driven visual transitions without writing a single line of JavaScript.

## Key Features, Styling & Pure-CSS Mechanics

* **Pure HTML `<table>` Grid:** Structures the board using `<table>`, `<tr>`, and `<td>` elements with `border-collapse: separate`, `border-spacing`, and `table-layout: fixed`.
* **Glassmorphism & Layered Depth:** Combines `backdrop-filter: blur(12px)`, semi-transparent crimson/rose surfaces, subtle borders, and multi-layered inner and outer `box-shadow`s to create depth and visual and tactile surface contrast.
* **Ambient Background Motion:** Uses positions blurred `.bg-shapes` circles behind the frosted board, animating `.c3` with `@keyframes floatY` for subtle vertical movement.
* **Pure-CSS State Toggles & Hover Motion:** Pairs hidden checkboxes (`input[type="checkbox"]`) with `label` elements using `:checked + label` to switch between `.card-front` and `.card-back`, along with a `rotateY(360deg)` hover transform.
* **Zero JavaScript:** Every visual state change, hover transition, and animation runs strictly through HTML and CSS.

## What This Project Shows & Scope

* **What Pure HTML & CSS Can Do:** Structured grids, frosted glass surfaces, layered shadows, state selectors, and smooth motion can be crafted without scripting.
* **Pure-CSS Scope:** Because JavaScript is intentionally left out to keep the focus on HTML and CSS mechanics, this build covers the visual and UI-level board practice layer—not full game logic such as randomized shuffling, pair-match validation, timers, or score tracking.

## Project Structure

* `index.html` — Pure HTML `<table>` board markup and card/label structure.
* `style.css` — Layout, glassmorphism, shadows, state selectors, and animations.
* `README.md` — Project documentation.

---

Designed & developed by **CODE.EXCELLENCE**