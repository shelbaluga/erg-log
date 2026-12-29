# Erg log

A training log for rowing machine workouts, set up for college women rowers. It tracks progress separately for each kind of piece and adjusts scores for body weight.

![The erg log with sample data](screenshot.png)

*The screenshot uses sample data.*

## What it does

- Logs test pieces, intervals and steady state, with optional rep splits, stroke rate, heart rate, effort, drag factor and notes
- Works out split, watts, watts per kg and percent of 2k watts as you type
- Charts each piece only against earlier versions of the same piece
- Compares your current 2k with your goal and with approximate women's recruiting times
- Turns your 2k into split and watt ranges for each training zone
- Totals weekly meters, and copies the full log as CSV

## How the numbers work

| Number | Formula |
| --- | --- |
| Watts | `2.8 / (split in seconds / 500)³` |
| Weight-adjusted time | `time × (body weight in lb / 270)^0.222` ([Concept2](https://archived.concept2.com/training/calculators/weight)) |
| Estimated 2k from another distance | 5 seconds of split per doubling of distance (Paul's law) |

The recruiting times are approximate figures from recruiting sites, not NCAA standards. Training zones vary by coach.

## Running it

Everything is in `index.html`: plain HTML, CSS and JavaScript, with no build step.

Saving uses the storage built into Claude artifacts, so the log only keeps data when the page runs as an artifact on claude.ai. Opened straight from this repository, it loads and calculates but does not save.

## How it was made

Built with [Claude Code](https://claude.com/claude-code).
