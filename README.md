<div align="center">

<img src="logo.svg" width="72" alt="">

# Avolyx Fitness

A food, training and weight diary for the phone. The interface is in Italian.

<img src="screenshots/cover.png" alt="Avolyx Fitness: diet, diary and activity screens">

</div>

> This repository contains a description and screenshots. The source code is private. All screenshots use a made-up demo profile.

## What it does

- **Food diary**: records foods and calculates calories and macros using a database of over 230 Italian foods
- **Food comparison**: up to three foods side by side, per 100 g or per portion
- **Gym log**: records exercises, sets and weights, using the last session as a starting point
- **Running and walking**: shows speed, pace and estimated calories using the ACSM equations
- **Weight and body composition**: tracks changes against a goal
- **Apple Health**: an iPhone shortcut sends steps, calories burned and weight
- **Offline use**: saves changes on the phone and syncs them when the connection returns

<table>
<tr>
<td width="33%"><img src="screenshots/foods.png" alt="Food list"></td>
<td width="33%"><img src="screenshots/compare.png" alt="Food comparison"></td>
<td width="33%"><img src="screenshots/activity.png" alt="Training week"></td>
</tr>
</table>

## How it is built

| Part | Choice |
|---|---|
| Interface | Installable web app in HTML, CSS and JavaScript, no framework |
| Data | Supabase, with a local copy and a queue for offline changes |
| Hosting | Cloudflare Pages |
| Checks | Automated browser tests with Playwright on a test profile |

## Role of AI

The app started from an idea, without knowledge of the languages it uses. The work involved choosing features, data and rules, then testing and revising the app, revision after revision. AI coding agents (Claude Code, Codex) wrote the code. The food and award icons are AI generated.

## Limits

Calorie and activity estimates are approximate. The app is a personal project, not a medical tool.

---

<sub>By Nicola ([fenicola](https://github.com/fenicola)). All rights reserved.</sub>
