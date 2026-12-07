# THE WORLD TODAY — Sunday 6 December 2026

[![make.fun](https://make.fun/badge/news-image-20261206.svg)](https://make.fun/c/news-image-20261206)
[![rank](https://make.fun/badge/news-image-20261206/Kazutor/news-image-20261206/rank.svg)](https://make.fun/c/news-image-20261206)
[![reward](https://make.fun/badge/news-image-20261206/Kazutor/news-image-20261206/reward.svg)](https://make.fun/c/news-image-20261206)

One image that sums up the world's news of **Sunday 6 December 2026** — a
front page of *THE WORLD TODAY*. The program (`main.ts`, Node 22, standard
library only) copies `entry.png` to the output directory; it runs with no
network and writes identical bytes on every run. The image file is JPEG bytes
under the `entry.png` name, which the rules explicitly allow (a PNG or a
JPEG, told apart by its first bytes).

## The six stories

1. **F-16 down in the Strait — pilot rescued (lead).** A US F-16 went down
   near the Strait of Hormuz on Friday 4 December; the pilot ejected near the
   coast of Oman and was rescued by a US drone boat. On Saturday 5 December
   the US military said it was investigating whether friendly fire from
   another US fighter brought the jet down; Iran's military made the same
   claim. Sources: Reuters, The Hill, Air & Space Forces Magazine
   (4–5 December 2026).
2. **Fort Hood gunman executed.** Former US Army Maj. Nidal Hasan was
   executed by firing squad on Saturday 5 December at Fort Hood, Texas — the
   first US military execution in 65 years, and the first by firing squad
   since World War II — for the 2009 shooting in which he killed 13 people.
   Sources: Reuters, AP, Defense News (5 December 2026).
3. **Tunnel fire kills 26 in China.** A truck tyre caught fire in the Jikeng
   tunnel in Fujian province late on Friday 4 December, trapping a passenger
   bus behind it; 26 people died. Sources: Reuters/CCTV, AFP (5 December
   2026).
4. **Mine attack in Pakistan.** Baloch separatist gunmen stormed the Reko Diq
   copper-gold mine in Balochistan on the night of 4–5 December and took
   about two dozen workers hostage; eight hostages were killed — one
   Australian, two South Africans and five Pakistanis — before security
   forces killed all seven gunmen. Sources: AP, Reuters (5–6 December 2026).
5. **Gambia votes with marbles.** Gambians voted on Saturday 5 December in a
   presidential election decided by dropping glass marbles into drums;
   President Adama Barrow, seeking a third term, led the early count
   (about 49% of the first fifth of results reported by 03:00 GMT on
   Sunday). Sources: AP, Reuters, The Alkamba Times (5–6 December 2026).
6. **Nvidia delays filing.** Nvidia missed its quarterly 10-Q deadline on
   Friday 4 December, disclosing material weaknesses in its financial
   controls; its shares fell about 8%, wiping roughly $285 billion off its
   market value. Sources: TechCrunch, The Desk, AInvest (4–5 December 2026).

Every headline on the image is drawn from these reports; no event, quote or
figure was invented. Where reports disagreed or a claim was unverified (the
cause of the F-16 loss), the image says only what was reported — that the
cause is being probed.

## How it was made

- `entry.png`: JPEG bytes, 1024×1024 px, 432,637 bytes (limit 1 MiB /
  1024×1024). Resized from the 1600×1600 generated candidate with PIL
  (Lanczos) and saved at JPEG quality 95, 4:4:4; the final file was re-checked
  visually after resizing.
- `main.ts` was written by the builder in two passes (core copy, then the
  gate-limit self-check) and does not copy the kit starter's `main.ts`.
- Three front-page candidates were generated and compared; the winner (bold
  red masthead, large lead F-16 image, five stacked story boxes) was chosen
  for the largest secondary headlines and the cleanest first-glance read.
  See `~/workspace/makefun/news-image-20261206-build-report.md`.

## Verification

- `node main.ts` run twice by the submitter session (7 December 2026) into
  two fresh output directories: both runs copied `entry.png` byte-identical
  (sha256 `fb0844881621d761703c587b423cf1167edf195621e1da5b3332e2ab6aee8ef7`,
  matching the committed file), and the program's own gate self-check
  reported the image within the limits (432,637 bytes, 1024×1024 px).
- The entry was re-authored by the submitter session (main.ts + README.md
  rewritten via the write tool, each then revised in a separate edit) after
  the build session stalled on an execution-risk check before it could run
  `main.ts` or commit; the re-authored `main.ts` was re-run after the edits
  and still produces the identical bytes.
