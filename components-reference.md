# Component Quick Reference

This file supplements SKILL.md. Use it to quickly pick the right component and recall key rules.

---

## Component Decision Tree

```
Is it a number/stat?           → stat-card  (add .stat-card CSS if needed)
Is it a list of features?      → feature-card grid-3  (add .feature-card CSS if needed)
Is it a step-by-step process?
  ≤ 4 steps, interactive?      → simulator  (update totalSimSteps in JS)
  > 4 steps or static?         → step-cards
Is it a before/after?          → comparison-grid  (add CSS if needed)
Is it a key quote/insight?     → think-aloud box  (data-icon attr, not CSS entity)
Is it a tip/warning/note?      → callout  (pick color variant)
Is it a flow/pipeline?         → workflow-diagram
Is it a hidden answer?         → reveal-box
Is it a knowledge check?       → quiz  (unique id="quizN", correct option gets true)
Is it a summary/checklist?     → checklist ul
Is it code/config?             → code-block or node-config
Is it side-by-side scenarios?  → scenario-container  (add CSS if needed)
Industry/use-case list?        → industry-card  (add CSS if needed)
```

---

## Components That Need Extra CSS (not in base)

These are in Section 5 of PRESENTATION-INSTRUCTIONS.md. Add their CSS block to the `<style>` tag only when used:

- `stat-card` (5.14)
- `feature-card` (5.15)
- `industry-card` (5.16)
- `comparison-grid` + `comparison-box` (5.17)
- `scenario-container` + `scenario-box` (5.18)

---

## Critical Unicode Rules

| Where | Rule | Example |
|---|---|---|
| CSS `content:` | Use literal char or CSS escape | `content: '▹'` or `content: '\25B9'` |
| HTML tag body | HTML entities are fine | `<span>&#10003;</span>` |
| `data-icon` attr | HTML entity is fine (rendered by CSS `attr()`) | `data-icon="&#128161;"` |

**Never:** `content: '&#9657;'` — CSS does not parse HTML entities.

---

## Callout Color Variants

```html
<div class="callout">           <!-- orange accent (default) -->
<div class="callout success">   <!-- teal — for benefits, wins -->
<div class="callout warning">   <!-- orange-yellow — for caution -->
<div class="callout error">     <!-- red — for problems, mistakes -->
<div class="callout purple">    <!-- purple — for strategy/theory -->
<div class="callout blue">      <!-- blue — for info/context -->
```

---

## Workflow Node Color Classes

```html
<div class="workflow-node trigger">   <!-- green border -->
<div class="workflow-node process">   <!-- blue border -->
<div class="workflow-node decision">  <!-- orange border -->
<div class="workflow-node action">    <!-- accent border -->
<div class="workflow-node output">    <!-- purple border -->
```

Arrow between nodes: `<div class="workflow-arrow">&#10132;</div>`

---

## Quiz Setup Checklist

- Give container a unique id: `id="quiz1"`, `id="quiz2"`, etc.
- Feedback div id must match: `id="quiz1-feedback"`
- Only ONE option gets `true` in `checkQuiz('quiz1', this, true)`
- All other options get `false`
- Randomize the position of the correct answer (not always option B)

---

## Simulator Setup Checklist

- Set `const totalSimSteps = N;` in JS to match the number of `.sim-step` divs
- Only the first `.sim-step` gets `class="sim-step active"`; others have no active/completed class
- Buttons: `id="simPrev"`, `id="simNext"`, `id="simReset"` (required for JS)
- If NO simulator in the presentation, remove the simulator JS block entirely

---

## Google Fonts (always include these two in `<head>`)

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;600;700&family=Space+Grotesk:wght@500;700&display=swap" rel="stylesheet">
```

---

## HTML Skeleton Checklist

Every presentation must have, in order:
1. `<!DOCTYPE html>` + `<html lang="en">`
2. `<head>` with charset, viewport, title, Google Fonts link, `<style>` (all CSS inline)
3. `.progress-container` + `.progress-bar` + `.progress-text` (fixed top)
4. `.orb.orb-1` + `.orb.orb-2` + `.orb.orb-3` (ambient background)
5. `<main class="container">`
6. `<header class="hero">` with `.hero-icon`, `.tag`, `<h1 class="gradient-text">`, `<p>`
7. One or more `<section class="card" data-section="N">` blocks
8. `<footer>` with topic name and "OnlyAI Academy"
9. `</main>`
10. `<script>` (all JS inline)
