# Unsown: voiceover script, final (v2 cut), ready to record

Cut: `arbiter/demo_v2.mp4`, 1920x1080, 30 fps, 2:57.0, silent (no audio track).
Start times and windows are the caption times in `scripts/89_demo_v2.py`, which match the v2_plan.md "as built" table.
Say each line so it starts about 0.3 s after its start time. Read time = words x 0.4 s (150 words a minute, an estimate, not measured on your voice).
Slack = window - 0.3 s - read time. Under +0.3 s means read it briskly, or re-read.

Record 22 clips, one per ID, 2-3 takes each with a 2 s pause between, named by ID (A1.m4a ... H.m4a), plus 10 s of room silence.
(The plan said "19 files", but its own line IDs add up to 22: A1-A5, B1-B6, C, D1-D6, E, F, G, H.)

| ID | Start | Window | Words | Read | Slack | Say |
|---|---|---|---|---|---|---|
| A1 | 0:00.0 | 8.3 | 20 | 8.0 | +0.0 | I'm Will, and this is Unsown. It estimates how much farmland was too wet to plant, using radar from space. |
| A2 | 0:08.3 | 8.9 | 19 | 7.6 | +1.0 | This is real radar from NISAR, NASA and ISRO's new satellite, over twelve counties in North and South Dakota. |
| A3 | 0:17.2 | 6.2 | 15 | 6.0 | -0.1 | Dickey County: green is crops in July, deep blue is ground still soaked in May. |
| A4 | 0:23.4 | 6.7 | 16 | 6.4 | +0.0 | Fields rise by their chance of never being planted; the model never saw this county's answers. |
| A5 | 0:30.1 | 6.4 | 9 | 3.6 | +2.5 | Farmers reported 12.8 percent unplanted. The model estimated 8.4. |
| B1 | 0:36.9 | 7.7 | 17 | 6.8 | +0.6 | So how does it work? Take one field. NISAR passed over it eighteen times, March to October. |
| B2 | 0:44.6 | 13.0 | 27 | 10.8 | +1.9 | Each pass gives a leaf echo and a soil echo, compared with the fields around it. Seventy percent of what the model learned comes from those comparisons. |
| B3 | 0:57.6 | 9.0 | 14 | 5.6 | +3.1 | A clear photo from June 30 taught it, with 3,092 examples of unplanted fields. |
| B4 | 1:06.6 | 18.0 | 35 | 14.0 | +3.7 | The model is 400 small decision trees, each asking up to five yes-or-no questions. In tree one, this field's July leaf echo is four decibels below its neighbors', and its answers nudge its chance up. |
| B5 | 1:24.6 | 12.0 | 22 | 8.8 | +2.9 | After all 400 trees, its chance is 98 percent. A field planted on time ends near zero; a hard one, near half. |
| B6 | 1:36.9 | 9.7 | 18 | 7.2 | +2.2 | Adding up every field's chance, acre by acre, gives one share for the county: 8.4 percent for Dickey. |
| C | 1:46.6 | 8.9 | 20 | 8.0 | +0.6 | Here's how it's built. NISAR makes the estimate; a camera satellite and field maps teach it; farmers' reports check it. |
| D1 | 1:55.8 | 5.6 | 15 | 6.0 | -0.7 | This is the real pipeline on one 10 kilometer square: eighteen radar passes from NASA, |
| D2 | 2:01.4 | 3.8 | 5 | 2.0 | +1.5 | averaged over each field's outline, |
| D3 | 2:05.2 | 4.8 | 8 | 3.2 | +1.3 | then compared with the typical field around it. |
| D4 | 2:10.0 | 4.5 | 9 | 3.6 | +0.6 | Purple fields are the photo examples which teach it. |
| D5 | 2:14.5 | 5.5 | 12 | 4.8 | +0.4 | Then the trees give every field a chance; brighter blue is likelier. |
| D6 | 2:20.0 | 5.1 | 10 | 4.0 | +0.8 | And the chances add up to one share per county. |
| E | 2:25.0 | 9.8 | 17 | 6.8 | +2.7 | Every score is on counties it never saw: 0.90 correlation on the first twelve, 0.77 across 97. |
| F | 2:34.9 | 6.0 | 9 | 3.6 | +2.1 | Built with Python, XGBoost, Blender and Three.js, on Cloudflare. |
| G | 2:40.9 | 10.4 | 22 | 8.8 | +1.3 | It still counts too few acres. Next, I'll check it against FSA's final numbers in January, and run it during the season. |
| H | 2:51.3 | 5.7 | 12 | 4.8 | +0.6 | Try the live demo at the link on screen. Thanks for watching. |

End of video 2:57.0.

## Wording matches the video's captions
Every line is word for word what the caption band in demo_v2.mp4 shows (SCRIPT in scripts/89_demo_v2.py), so voice and captions agree.
Two lines are tight, so read them briskly: A3 (about 0.1 s over its window) and D1 (about 0.7 s over). A1 and A4 have no slack.
If a take runs over, the plan's fix applies: the next caption fades in on the take's actual timing when captions are re-timed, or hold the section's last frame up to 1.5 s.

## How to say it
- NISAR "NYE-sar"; ISRO "IZ-roh"; FSA "F S A"; XGBoost "X G boost"; Three.js "three J S".
- 12.8 "twelve point eight"; 8.4 "eight point four"; 0.90 "point nine oh"; 0.77 "point seven seven"; 3,092 "three thousand ninety-two".
- Leave a beat after "Take one field." in B1 and after "Thanks for watching." in H.

## Every number against the live site (site_arbiter, checked Dec 20)
| Said | Site shows | Where |
|---|---|---|
| twelve counties, North and South Dakota (10 ND + 2 SD) | yes | index, story, results |
| green = crops (Jul 22), deep blue = soaked ground (May 23) | yes | index |
| 12.8% reported, 8.4% model (Dickey) | yes | index |
| eighteen passes, Mar 12 to Oct 14 | yes | story, built |
| 70% from neighbor comparisons | yes | built, model |
| 3,092 examples of 53,335 fields, Jun 30 photo | yes | built, model |
| 400 trees, up to five questions (depth 5), 107 inputs | yes | model data (trees 400, depth 5) |
| tree 1: Jul 22 leaf echo -4.08 dB vs neighbors ("four decibels below") | yes | model data (v -4.08, threshold -1.09, answer yes) |
| 98% / near zero / near half (0.9829 / 0.0004 / 0.4983) | yes | model data |
| 10 km square, brighter blue = likelier | yes | built |
| 0.90 first twelve, 0.77 across 97 | yes | results, built |
| counts too few acres (185k vs 255k) | yes | several pages |
| FSA final numbers January | yes | several pages |

Not checkable from the site files: the labels drawn inside the Blender film (rendered into the frames) and the end-card address. Eyeball them in the final cut.
