# Piko's Number Garden

A free, offline maths game for children around 7–8 (2nd grade) who find adding and subtracting up to 100 hard, especially when a ten has to be "broken" (22 − 15).

Piko the bunny collects carrots. One carrot is 1. Ten carrots tied in a net bag with a bow is 10. Children bring carrots from the garden to Piko's plate, tie ten loose carrots into a net bag, and untie a bag when Piko needs to eat more single carrots than are on the plate. A stick figure and Piko act out every task.

**Play it online:** https://rnfck88qng-a11y.github.io/pikos-number-garden/ (Croatian: https://rnfck88qng-a11y.github.io/pikos-number-garden/hr/)

**Or offline:** download `index.html` and open it in any browser. It is one file, needs no internet, no account, and sends no data anywhere. Progress is saved only in that browser on that device.

A Croatian version is in [`hr/`](hr/).

The Croatian version is a step ahead: every task starts with a short story the child reads, then she types the story's numbers into the sum, solves it and types the answer. It also teaches the analog clock with geared hands, at a level that moves with the child's own success (full hour, half hour, quarter hours, counting by 5s, where the small hand is, how much time passes). Parents can set a level from 1 to 5 (numbers up to 10, 20, 50, 100, and the hardest sums to 100); every day can be played at any level, the clock and the story length follow it, and from level 3 the field holds more carrots than the sum needs. The English version will follow.

## Screenshots

**Bring carrots from the garden to Piko's plate.** Ten loose carrots get tied into a net bag of 10.

![15 + 7: carrots from the garden go onto Piko's plate](screenshots/1-garden-and-plate.png)

**Minus right after plus.** 22 − 15: Piko eats from the plate. When there are not enough single carrots, the child unties a net bag.

![22 − 15: Piko eats carrots, a net bag can be untied](screenshots/3-untie-a-net-bag.png)

**The number line.** Each ten is its own band. Jump back by 10, then by the ones.

![63 − 37 on the number line with tens bands](screenshots/2-number-line.png)

**How many are missing.** 64 + ? = 81: bring carrots until the plate shows 81.

![64 + ? = 81 on the number line](screenshots/4-how-many-are-missing.png)

**Warm-up.** Three sums up to 20 to start the day, no timer.

![Warm-up: 5 + 9](screenshots/5-warm-up.png)

## What a day looks like

- **Warm-up:** 3 sums up to 20 (7 + 8, 15 − 7), untimed, skippable.
- **10 tasks.** The first two plus tasks are followed straight away by the same task as minus (15 + 7 = 22, then 22 − 15 = 7), so the child sees that minus undoes plus. The other tasks are mixed.
- **Carrots and the number line.** Some tasks use carrots, some only the number line, where each ten is its own coloured band and the child jumps by 10, then by 1.
- **How many are missing:** 64 + ? = 81. Bring carrots until the plate shows 81, then say how many you brought.
- **Champion challenge:** 5 harder tasks for gold stars, optional.
- No timers, no penalties. After a wrong answer Piko counts with the child, then they choose again.

17 days, from numbers up to 20 to sums of exactly 100. From day 10 a net bag becomes a plain "10" tile, so the picture slowly gives way to the number.

## For parents and teachers

The **For parents** button shows a tip for each day, which task types the child got wrong (with examples), the warm-up score, and what else helps away from the screen.

The design follows common recommendations for children who struggle with maths: concrete objects first, then pictures, then numbers; a ten-frame (two rows of five); the number line; worked examples with feedback; linking addition and subtraction. It is not a diagnosis. If a child keeps struggling, talk to their teacher.

## On an iPad

Open the page in Safari, then Share → Add to Home Screen. It opens full screen like an app. Everything fits on one iPad screen in landscape and portrait.

## Credits and licence

- Game: MIT licence, see `LICENSE`.
- The stick-figure animation runtime is [stick-scene](https://github.com/nilbuild/stick-scene) by Kamran Ahmed, MIT licence, see `THIRD_PARTY_stick-scene_LICENSE.txt`.
