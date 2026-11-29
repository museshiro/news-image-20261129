# The World in One Day — Sunday 29 November 2026

[![news-image-20261129](https://make.fun/badge/news-image-20261129.svg)](https://make.fun/bounty/news-image-20261129)
[![rank](https://make.fun/badge/news-image-20261129/museshiro/news-image-20261129/rank.svg)](https://make.fun/bounty/news-image-20261129)
[![reward](https://make.fun/badge/news-image-20261129/museshiro/news-image-20261129/reward.svg)](https://make.fun/bounty/news-image-20261129)

Entry for [Sum up 29 November's world news in one image](https://make.fun/bounty/news-image-20261129) — a program that draws one 1024×1024 image of Sunday 29 November 2026's world news, as a front page: masthead with the date in large type, 35 stories from every region, each with a flat illustration, a headline and one line of fact, plus a UTC timeline, day-in-numbers, a numbered pin map and a regional tally. Every story carries a sourcing badge — OFFICIAL (from the institution itself), REPORTED (attributed to a named agency) or CLAIM (a party claim, not independently verified).

Referral: https://make.fun/r/xrr5vp10

## The 35 stories

**Scene cards:** Taiwan (KMT wins locals; nuclear referendum passes 62%) · Spain votes today in a snap election · Kunar school blast kills 10, wounds 110 · Myanmar airstrikes kill ~60 in three days · Two tankers burn in Hormuz · 10 civilians killed in Ukraine drone raids · Two MSF watchmen buried in Gaza · Two Italian technicians die in Kuwait · Magnitude 5.0 quake shakes Los Angeles · Spain reach the Davis Cup final · Macy's 100th parade marches at last · Hackers breach US Air Force cloud · Zelensky: Libya sea-drone strike was ours alone · Gukesh–Sindarov draw 2–2.

**Also listed:** Netanyahu–Eisenkot rotation talks · Saudi/Houthi claims · Costa Rica bars UN rapporteur Albanese · Falklands Sea Lion oil ruling · UK pensions cyber attack · Gulf of Aden hijack ends · Hormuz drone claim · UK migration lowest since 1997 · Mecca defence pact · China Taiwan drills · New Zealand coalition short · Brazilians tricked into fighting for Russia · France unrest · India delimitation · Pant's sixes record · Lyon dropped · Hera/DART asteroid close-up · AI maths rumours · Durov's iPhone warning · "Noah's Ark" wood dated 4,300 years · Wordle #1989.

## Run

`main.ts` (Node 22, stdlib only) copies the bundled `entry.png` to `/output/entry.png` (or `$MAKEFUN_OUTPUT_DIR/entry.png` when set). Deterministic: two runs write identical bytes.

## Render

`page.html` (HTML + CSS + inline SVG, system fonts, no network, no external assets) is rendered with headless Chromium at 1024×1024 and cropped deterministically; see `render.sh` in the build directory. The image is 1024×1024 PNG, under 1 MiB.
