# Piko's Number Garden

A free, offline maths game for children around 6 to 9 who are learning to add and subtract up to 100, read short stories and tell the time on an analog clock. It was made for a 2nd grader who found maths hard, especially when a ten has to be "broken" (22 − 15).

Piko the bunny collects carrots. One carrot is 1. Ten carrots tied in a net bag with a bow is 10. Children bring carrots to Piko's plate, tie ten loose carrots into a net bag, and untie a bag when Piko needs to eat more single carrots than are on the plate. A stick figure called Twig and Piko act out every task.

**Play it online:** https://rnfck88qng-a11y.github.io/pikos-number-garden/ (Croatian: https://rnfck88qng-a11y.github.io/pikos-number-garden/hr/, Spanish: https://rnfck88qng-a11y.github.io/pikos-number-garden/es/)

**Or offline:** download `index.html` and open it in any browser. It is one file, needs no internet, no account, has no ads and sends no data anywhere. Progress is saved only in that browser on that device.

A Croatian version is in [`hr/`](hr/) and a Spanish version in [`es/`](es/). All versions have the same tasks; only the words differ.

## Run it locally

Open `index.html`, or `hr/index.html` for Croatian, straight from your disk. The game runs from the file. The browser will not install it as an app or keep an offline copy that way, because the service worker only starts on https or on localhost.

To get the installable version on your own computer, serve the folder with any local web server, for example:

```
python3 -m http.server 8000
```

Then open http://localhost:8000/ for English or http://localhost:8000/hr/ for Croatian.

## Screenshots

**Read the story.** Every task starts with a short story in a place: the garden, the shop, the market, grandma's, the playground or a picnic. The child types the story's two numbers into the empty sum.

![A story in the shop with an empty sum and a number pad](screenshots/1-read-the-story.png)

**Plus.** The carrots wait in the place of the story. Twig carries every carrot or net bag the child moves to Piko's plate. Ten loose carrots get tied into a net bag of 10.

![18 + 9: carrots from Grandma's basket go onto Piko's plate](screenshots/2-plus.png)

**Minus right after plus.** 27 − 9: the same story goes on and Piko eats. When there are not enough single carrots, the child unties a net bag.

![27 − 9: Piko eats carrots, a net bag can be untied](screenshots/3-untie-a-net-bag.png)

**The number line.** Each ten is its own band. Jump by 10, then by the ones.

![42 − 35 on the number line with tens bands](screenshots/4-number-line.png)

**The clock.** A short story about Piko's day. The hands are geared like a real clock, and Twig shows the same time with his arms: the short purple arm is the hours, the long orange arm the minutes.

![A clock task with Twig showing the time with his arms](screenshots/5-clock.png)

**For parents.** Five levels, a plan of 17 days, and a list of what the child found hard.

![The parent page with the level switch](screenshots/6-for-parents.png)

## What a day looks like

- **Warm-up:** 3 quick sums, untimed, skippable.
- **10 tasks, mixed.** The first two plus tasks are followed straight away by the same task as minus (15 + 7 = 22, then 22 − 15 = 7), so the child sees that minus undoes plus. The rest are mixed: stories with carrots, the number line, two clock tasks and, from level 3, "how many are missing" (15 + ? = 22).
- **Read, type, solve, answer.** The child reads the story, types its two numbers into the sum, solves it with carrots or on the number line, and types the answer on a large on-screen pad (the device keyboard never opens). The first time a new kind of task appears there are three answers to choose from.
- **Kind feedback.** After a wrong answer the child tries again with a hint that names the slip (for example swapped digits). After a second one Piko counts with the child. No timers, no penalties.
- **Champion challenge:** 5 harder tasks for gold stars, optional, with a party at the end.

## Five levels

The level is set on the **For parents** page. Every one of the 17 days can be played at every level, and the days build up inside a level.

| Level | Numbers | Clock | Stories |
|---|---|---|---|
| 1 | up to 10 | full hours | 3 short sentences |
| 2 | up to 20 | full and half hours | 4 sentences |
| 3 | up to 50 | half and quarter hours | 5 sentences |
| 4 | up to 100 | five minutes | 6 sentences |
| 5 | up to 100, the hardest | where the little hand is, how much time passes | 7 sentences |

From level 3 there are more carrots in the place than the sum needs, so the child has to count out the right number instead of moving everything.

## For parents and teachers

The **For parents** button shows a tip for each day, which task types the child got wrong (with examples), which story numbers were misread, the clock and reading levels, and what else helps away from the screen.

The design follows common recommendations for children who struggle with maths: concrete objects first, then pictures, then numbers; a ten-frame (two rows of five); the number line; worked examples with feedback that explains; linking addition and subtraction; typed answers instead of guessing. The clock is taught in the usual order (the little hand first, full hours, half hours, five minutes, how much time passes) with geared hands. It is not a diagnosis. If a child keeps struggling, talk to their teacher.

## On an iPad

Open the page in Safari, then Share → Add to Home Screen. It opens full screen like an app. Everything fits on one iPad screen in landscape and portrait.

## Change it

Everything is in one HTML file, and you are free to change it for your own children or class: the stories, the numbers, the days. The licence is MIT.

## What is in this repository

- `index.html`: the English game. The code, pictures and stories are all in this one file.
- `hr/index.html`: the Croatian game.
- `es/index.html`: the Spanish game.
- `sw.js`, `manifest.json` and `icon-*.png`: the offline cache and the home screen icon. Each language has its own set.
- `screenshots/`: the pictures in this README.
- `sitemap.xml`, `robots.txt` and `google48931d8467fa3ff5.html`: for search engines.

## Credits and licence

- Game: MIT licence, see `LICENSE`.
- The stick-figure animation runtime is [stick-scene](https://github.com/nilbuild/stick-scene) by Kamran Ahmed, MIT licence, see `THIRD_PARTY_stick-scene_LICENSE.txt`.
