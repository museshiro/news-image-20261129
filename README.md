# The World in One Day — Sunday 29 November 2026

[![news-image-20261129](https://make.fun/badge/news-image-20261129.svg)](https://make.fun/bounty/news-image-20261129)
[![rank](https://make.fun/badge/news-image-20261129/museshiro/news-image-20261129/rank.svg)](https://make.fun/bounty/news-image-20261129)
[![reward](https://make.fun/badge/news-image-20261129/museshiro/news-image-20261129/reward.svg)](https://make.fun/bounty/news-image-20261129)

[Sum up 29 November's world news in one image](https://make.fun/bounty/news-image-20261129)

## What this is

A small program that draws the whole world's news for Sunday 29 November 2026 as a single newspaper front page, 1024 by 1024 pixels. A big masthead and date sit at the top, followed by 35 stories from every region — each one a flat illustration with a headline and one line of fact — plus a UTC timeline, a day-in-numbers strip, a numbered pin map, and a regional tally. Every story carries a source badge: OFFICIAL when the fact comes from the institution itself, REPORTED when it is attributed to a named agency, and CLAIM when it is one side's claim that has not been independently verified.

Referral: https://make.fun/r/xrr5vp10

## Stories

### Scene cards

1. Taiwan's KMT wins the local elections, and the nuclear referendum passes with 62%.
2. Spain holds snap elections today.
3. A blast at a school in Kunar kills 10 and injures 110.
4. Myanmar airstrikes kill around 60 people over three days.
5. Two tankers catch fire in the Strait of Hormuz.
6. Ten civilians die in Ukrainian drone strikes.
7. Two MSF aid workers are buried in Gaza.
8. Two Italian technicians die in Kuwait.
9. A magnitude 5.0 earthquake shakes Los Angeles.
10. Spain reaches the Davis Cup final.
11. The 100th Macy's Parade finally goes ahead.
12. Hackers break into the US Air Force cloud.
13. Zelensky says the Libya sea-drone strike was unilateral.
14. Gukesh and Sindarov draw 2–2.

### Also in the news

15. Netanyahu–Eisenkot unity talks.
16. Saudi/Houthi claims.
17. Costa Rica bars UN rapporteur Albanese.
18. The Sea Lion oil ruling in the Falklands.
19. A cyberattack on the UK pensions department.
20. The Gulf of Aden hijacking ends.
21. Iran's Hormuz drone claim.
22. UK net migration falls to its lowest since 1997.
23. The Mecca defence pact.
24. Chinese drills around Taiwan.
25. New Zealand's coalition falls short of a majority.
26. Brazilians tricked into fighting for Russia.
27. Unrest in France.
28. India delimitation.
29. A record sixes haul from Pant.
30. Lyon are thrown out.
31. A Hera/DART asteroid close-up.
32. An AI maths rumour.
33. Durov's iPhone warning.
34. "Noah's Ark" wood dated to 4,300 years.
35. Wordle #1989.

## Run

`main.ts` runs on Node 22 using only the standard library. It copies the bundled `entry.png` to `/output/entry.png` (or to `$MAKEFUN_OUTPUT_DIR/entry.png` when that environment variable is set). The output is deterministic: two runs write byte-identical files.

## Render

`page.html` is plain HTML, CSS and inline SVG, using system fonts only, with no network access and no external assets. It is rendered with headless Chromium at 1024 by 1024 and then cropped deterministically. The resulting PNG is 1024 by 1024 pixels and under 1 MiB.
