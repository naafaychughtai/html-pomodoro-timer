# html-pomodoro-timer

A single-file Pomodoro timer. No build step, no dependencies, no external assets —
open `index.html` in a browser and it runs.

**Live:** https://naafaychughtai.github.io/html-pomodoro-timer/

## Usage

Set work length, rest length, and how long you want the whole session to be. The
timer fills that window with work/rest cycles and truncates the final one so the
session never runs over the total you asked for. The setup screen previews the
cycle count before you start.

- **Space** — pause / resume
- **Esc** — reset back to the setup screen

## Features

- **Full-bleed clock.** Giant tabular-figure countdown that scales with the
  viewport, so it stays readable in a narrow window or fullscreen on a monitor.
- **Phase colors.** Work and rest each get their own background, chosen with a
  native color picker. Text is automatically black or white depending on the
  background's relative luminance, using the WCAG threshold where contrast
  against black and against white are equal.
- **Font picker.** Web-safe faces plus Inter, JetBrains Mono, Roboto Mono, and
  Space Mono from Google Fonts. Defaults to a system monospace so the page still
  looks correct with no network; every Google option falls back to monospace.
- **Scheduled start.** Optionally start at a specific wall-clock time. The
  countdown runs to that time and flows straight into cycle 1, with the last 10
  seconds serving as the get-ready window. A time already past rolls to the next
  day.
- **Audio.** Web Audio API only — no sound files. A click each second over the
  final 10 seconds of a phase, and a soft two-tone ring at each phase change.
  The audio context is created on the Start click to satisfy autoplay policy.
- **At a glance.** Total session time remaining bottom-left, live local clock
  bottom-right.

## Notes

Font and color choices are read when you hit Start, so changing them mid-session
takes effect after a reset. Pausing during a scheduled countdown shifts the
target time later by the length of the pause.
