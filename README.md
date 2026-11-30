<div align="center">

<img src="logo.svg" width="72" alt="">

# Avolyx Fitness

A food, training and weight diary for the phone. The interface is in Italian.

<img src="screenshots/cover.png" alt="Avolyx Fitness: diet, diary and activity screens">

</div>

> Showcase repository: presentation and screenshots only. The source code is in a private repository. All screenshots use an invented demo profile.

## What it does

- **Food diary**: logs single foods and computes calories and macros, from a database of over 230 Italian foods
- **Food comparison**: up to three foods side by side, per 100 g or per portion
- **Gym log**: exercises, sets and weights, starting from the values of the last session
- **Running and walking**: speed, pace and estimated calories from the ACSM equations
- **Weight and body composition**: trend against a goal
- **Apple Health**: an iPhone shortcut sends steps, calories burned and weight
- **Offline use**: changes are saved on the phone and synchronised when the connection returns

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

The app started from an idea, without knowing the languages it is written in. AI coding agents (Claude Code, Codex) wrote the code, and the food and award icons are AI generated. I decided what to build, the data and the rules, and directed the work one revision after another.

## Limits

Calories and activity estimates are approximations. The app is a personal project, not a medical tool.

---

<sub>By Nicola ([fenicola](https://github.com/fenicola)). All rights reserved.</sub>
