# Desk Rhythm

A sit–stand timer for standing desks. It tells you when to sit and when to stand, based on published research, and keeps a history of your days. You move the desk; it keeps time.

**Live:**[ https://syntaxnomad.github.io/desk-rhythm](https://syntaxnomad.github.io/Desk_Rhythm/)

## Modes

| Mode | Sit | Stand | Standing per 8 h day | Best for |
|------|-----|-------|----------------------|----------|
| Health | 30 min | 30 min | ≈ 4 h | Your body |
| Focus | 45 min | 15 min | ≈ 2 h | Deep work |
| Custom | you choose | you choose | depends | Your own routine |

**Health** follows the research on sit-stand desks: change posture at least every 30–40 minutes, keep a sit-to-stand ratio between 1:1 and 1:3, and build up to 2–4 hours of standing a day.

**Focus** is my own design, not a tested protocol. Studies mostly find that standing doesn't improve thinking, and on hard tasks it can take extra attention. So this mode keeps you seated for longer blocks of deep work and uses the standing time for lighter tasks. It still reaches the 2 hour daily target.

The Research tab in the app explains the reasoning and links every source.

## How it works

1. Pick a mode and press **Start** (or Space).
2. When a block ends, a chime plays, the tab title changes and the page turns orange or grey.
3. Raise or lower your desk, then press **I'm standing** / **I'm sitting**. The next block starts then, so the timer never runs ahead of you.

The **History** tab shows standing time for the last 14 days, your weekly total and average, how many days you reached 2 hours, and a list of every day with sitting time, standing time and switches.

## Your data

Everything is stored in your own browser with `localStorage`. Nothing is sent to a server, there are no accounts, and there's no tracking.

This also means:
- History stays on the device and browser you use. It doesn't sync.
- Clearing your browser data, or using a private window, removes it.

## Tech

One `index.html` file: HTML, CSS and plain JavaScript. No frameworks, no build step, no dependencies.

- The timer uses wall-clock time, so it stays accurate when the tab is in the background or the laptop sleeps.
- The chime is generated with the Web Audio API.
- Desktop notifications are optional and need your permission.

## Run it locally

Download `index.html` and open it in a browser. That's it.

## Deploy

Fork the repo, then turn on **Settings → Pages → Deploy from branch → main**.

## Sources

1. Buckley JP et al. The sedentary office: an expert statement. *Br J Sports Med* 2015;49:1357–62.
2. Fewster KM, Callaghan JP. Sit-stand workstations. CRE-MSD position paper, University of Waterloo, 2020.
3. Callaghan JP. How long should you stand rather than sit at your work station? University of Waterloo.
4. Brakenridge C et al. Do fixed or personalised sit-stand desk ratios improve lower back pain? A randomised trial. *Applied Ergonomics*.
5. Cognitive effects of working seated versus standing: an RCT. *Ergonomics* 2016;59(6):737–44.
6. Does reducing sedentarity with standing desks hinder cognitive performance? *Human Factors* 2020;62(4):603–12.
7. Effect of standing desk use on cognitive performance during high-demand tasks. *Applied Ergonomics* 2021;92:103306.

## Disclaimer

Desk Rhythm is a timing aid, not medical advice. If you have back, leg or circulation problems, ask a clinician how long you should stand.
