[README.md](https://github.com/user-attachments/files/36859790/README.md)
# Does a workday tell us how much light someone gets on a day off?

This project uses a week of wrist-sensor recordings from adults in Manchester, UK, to ask a simple question. If you know how much bright light a person got on a workday, do you know how much they get on a day off?

**The short answer is no.** Days off were brighter on average, by about 44 minutes of very bright light between 10:00 and 16:00. They were also far less predictable: two days off for the same person differed almost as much as a workday and a day off did.

![Two line charts showing the share of time in very bright light from 10:00 to 16:00. In both study phases the free-day line sits above the workday line for most of the day.](images/01_bright_light_through_the_day.png)

*Time spent in very bright light on workdays (blue) and days off (yellow) for the same people. Higher means more time in bright light. The shaded bands show the uncertainty.*

---

## Contents

1. [The findings in one minute](#the-findings-in-one-minute)
2. [Why this question matters](#why-this-question-matters)
3. [Five ideas you need first](#five-ideas-you-need-first)
4. [Where the data came from](#where-the-data-came-from)
5. [How the analysis works](#how-the-analysis-works)
6. [What the analysis found](#what-the-analysis-found)
7. [Does the result hold up?](#does-the-result-hold-up)
8. [What this project cannot tell you](#what-this-project-cannot-tell-you)
9. [What could come next](#what-could-come-next)
10. [A guide to the notebook](#a-guide-to-the-notebook)
11. [How to run it yourself](#how-to-run-it-yourself)
12. [Data, licences and credit](#data-licences-and-credit)
13. [Glossary](#glossary)

---

## The findings in one minute

| Question | Answer |
|---|---|
| Are days off brighter than workdays? | Yes, on average. People spent about 12 percentage points more of the 10:00 to 16:00 window in very bright light, roughly 44 minutes. This was true for 49 of 65 people. |
| Can a workday stand in for a day off? | Not reliably. The two differ by more than two workdays do. |
| Can one day off stand in for another? | Not really. Days off varied from each other almost as much as they varied from workdays. |
| What kind of light changes? | Mostly very bright light, the level you usually only meet outdoors or right beside a window. |
| Does recent light relate to sleepiness? | Yes, modestly. People rated themselves slightly less sleepy after a brighter half hour than usual. |
| Does the eye's sensitivity to light explain who gets brighter days off? | No clear link was found, but the group was small. |

Everything here is a pattern seen in everyday life. None of it proves that one thing caused another.

---

## Why this question matters

Light does more than help us see. It helps set the body clock, and it affects how alert we feel and when we get sleepy. Many of us spend the brightest part of the day indoors, where light is usually far dimmer than it is outside, even under cloud.

Researchers now measure this with small wearable light sensors. Recording is effort, though, so it is tempting to take a few ordinary days and treat them as typical. That only works if one kind of day resembles another. If someone's Tuesday at work says little about their Sunday, a study that mostly captures workdays will get that person's light exposure wrong.

This project tests that assumption directly, using data that other scientists collected and shared openly.

---

## Five ideas you need first

**1. Lux.** Lux is a unit for how much light lands on a surface. Indoor lighting often gives a few hundred lux. Outdoor daylight is commonly thousands, and direct sun can be tens of thousands.

**2. Light as the body clock sees it.** The body clock responds most strongly to blue-rich light, such as daylight. Scientists therefore use an adjusted scale called *melanopic EDI* (shown as **mEDI** in the figures). It is still measured in lux, but weighted towards the light the body clock notices. Every light level in this project is on that scale.

**3. "Very bright" means above 1,000 lux.** This is the project's main cut-off. For comparison, [an expert group recommends](https://doi.org/10.1371/journal.pbio.3001571) at least 250 lux at the eye during the day, so 1,000 is a demanding bar that indoor lighting rarely reaches.

**4. Percentage points.** The main measure is the share of the six hours from 10:00 to 16:00 that a person spent in very bright light. If that share goes from 12% to 24%, it has risen by 12 *percentage points*. One percentage point of a six-hour window is 3.6 minutes.

**5. Ranges in brackets.** A result such as **12.2 (7.9 to 16.6)** gives the best estimate, then a range showing how much it might move with a different group of similar people. A range that includes zero means the data cannot rule out "no difference".

---

## Where the data came from

The recordings come from the [UK Wearable Light Dataset](https://github.com/altugdidikoglu/UK_Wearable_Light_Dataset), collected by scientists at the University of Manchester and released publicly without names. **This project did not recruit anyone or collect new data.** It is a fresh analysis of theirs.

| What | Details |
|---|---|
| **People** | 119 adults, mostly aged 18 to 35 |
| **Place** | Manchester, UK |
| **Length** | About one week per person |
| **Phase 1** | 59 people, February to July 2022 |
| **Phase 2** | 60 people, July to September 2022 and May to August 2023 |
| **Light sensor** | Worn on the wrist, one reading every 30 seconds (about 2.4 million readings in total) |
| **Daily diary** | Wake time, bedtime, whether yesterday was a workday, and roughly how long was spent outdoors |
| **Sleepiness ratings** | 3,237 ratings on a 1 to 10 scale, made whenever people chose to |
| **Eye test** | 41 people from phase 2 also had a lab test of how their pupils respond to light |

A day counts as a "workday" or a "day off" because **the person said so** in their diary. It is not guessed from the calendar. This matters: 79 of the 220 usable days off fell between Monday and Friday, and 16 of the 372 usable workdays fell on a weekend. The figures call days off "free days".

---

## How the analysis works

```mermaid
flowchart TD
    A["Light readings"] --> C["Clean and match by date"]
    B["Daily diaries"] --> C
    C --> D["Keep complete days"]
    D --> E["Measure very bright light"]
    E --> F["Compare each person's days"]
    F --> G["Average across people"]
    G --> H["Test the result"]
```

### Step 1: decide the rules before looking at the answer

The first cell writes down every key choice: the time window, the brightness cut-off, and what counts as a usable day. It then stores a digital fingerprint of that list, and if anything is changed later the notebook stops and says so.

The comparison method was worked out on phase 1 alone and locked before phase 2 was analysed. This guards against a common trap, which is adjusting the method (even by accident) until a pleasing answer appears. It is not a formal preregistration, meaning the plan was not lodged with an outside registry.

### Step 2: keep only days that can be trusted

A day was used only if the person had woken by 10:00 and the sensor had captured at least 90% of the window with no gap longer than 10 minutes. Missing light was never treated as darkness.

| Stage | Days left | People left |
|---|---:|---:|
| All diary days | 1,125 | 119 |
| Known to be a workday or a day off | 974 | 119 |
| Wake time recorded | 825 | 119 |
| Awake by 10:00 | 719 | 118 |
| Has a light recording for that date | 706 | 118 |
| Recording is nearly complete | 592 | 113 |
| Person has at least one of each kind of day | 511 | 87 |
| **Person has at least two of each kind (main analysis)** | **410** | **65** |

The main analysis needs two days of each kind, because you cannot ask how much someone's days off vary from only one of them.

### Step 3: compare people with themselves

Everyone's life is different. An office worker and a gardener will have very different light, whatever day it is. So each person is only ever compared with themselves, and the results are then averaged so that every person counts equally.

Two numbers come out for each person:

- **The brightness gap** (called **D** in the notebook): how much brighter their days off are than their workdays. Above zero means days off are brighter.
- **The excess difference** (called **E**): how much more a workday and a day off differ than two days of the *same* kind do. Above zero means the kind of day matters beyond ordinary day-to-day variation.

<details>
<summary><b>A worked example with made-up numbers</b></summary>
<br>

Imagine someone whose share of time in very bright light was:

- **10%** and **20%** on two workdays
- **30%** and **40%** on two days off

**Brightness gap (D).** Days off average 35% and workdays average 15%, so D = **+20** points.

**Excess difference (E).** Compare every pair of days:

- Workday against day off: the four differences are 20, 30, 10 and 20, which average **20**.
- Workday against workday: **10**.
- Day off against day off: **10**.

Days of the same kind already differ by 10, so E = 20 − 10 = **+10** points.

E is needed because light varies from day to day anyway. Without it, ordinary ups and downs could be mistaken for an effect of the working week.

</details>

### Step 4: measure the uncertainty

To see how much the results depend on who happened to take part, the computer redraws the group of people 5,000 times at random and repeats the calculation each time. That is where the ranges in brackets come from.

### Step 5: go back and audit the whole thing

After the first twelve steps were finished, a second round of eight cells re-examined the work. It fixed mistakes in labels and rounding, tested other explanations, and added the pupil analysis, whose files could not be downloaded the first time. Because these checks were chosen *after* seeing the first results, the notebook labels them exploratory.

---

## What the analysis found

### 1. Days off were brighter, on average

People spent **12.2 percentage points (7.9 to 16.6)** more of the window in very bright light on days off. That is about **44 minutes** out of six hours.

- 49 of the 65 people had brighter days off. The other 16 did not.
- The gap was larger in phase 1 (17.6 points) than in phase 2 (7.6 points). The phases involved different people, seasons and procedures, so the reason for this is unknown.

The chart at the top of this page shows the pattern through the day. Workdays stay fairly flat, while days off climb from late morning.

### 2. Days off were also much harder to predict

This is the result that answers the project's question. The table shows how much two days from the *same person* typically differed:

| Pair of days compared | Typical difference | In minutes |
|---|---:|---:|
| Two workdays | 11.8 points | 42 |
| Two days off | 21.0 points | 75 |
| A workday and a day off | 21.8 points | 78 |

Workdays are the steadier kind, though they still vary. Days off differ from workdays, **but they differ from each other almost as much**.

![Dot chart with uncertainty bars. The difference between work/free pairs and work/work pairs is about 10 points. The difference between work/free pairs and free/free pairs is close to zero.](images/03_which_days_differ.png)

*How to read this: each dot is an estimate and each bar is its uncertainty. The first row shows that workday/day-off pairs differ much more than workday pairs. The second row sits near zero, so they differ about as much as pairs of days off. The grey rows are a check described [further down](#does-the-result-hold-up).*

Put together, the excess difference (E) was **5.4 points (2.6 to 8.7)**. The kind of day matters on average, but not for everyone: the figure was above zero for 36 of 65 people, only a little over half.

![Left: a scatter plot with one dot per person, spread on both sides of a diagonal line. Right: a dot chart of E and D for phase 1, phase 2 and everyone combined, all above zero.](images/02_each_person_and_overall_result.png)

*How to read this: on the left, each dot is one person. Dots above the dashed line are people whose workdays and days off differ more than their ordinary day-to-day variation. The spread shows how much people vary. On the right are the averages for each phase and for everyone, and all of them are above zero.*

### 3. The change is mainly in very bright light

Days off were not simply brighter across the board. Time appears to shift out of medium light and into very bright light.

| Light level | Days off compared with workdays |
|---|---|
| Very bright (over 1,000 lux) | about 44 minutes **more** |
| Medium (250 to 1,000 lux) | about 30 minutes **less** |
| Dim (under 250 lux) | about 14 minutes less, but the range includes zero |

![Left: three bars showing less dim light, less medium light and more very bright light on days off. Right: a curve showing the gap between days off and workdays at each brightness cut-off, peaking at 1,000 lux.](images/04_which_brightness_levels_change.png)

*How to read this: bars above zero mean more of that light on days off, and bars below zero mean less. The curve on the right repeats the comparison with many different cut-offs. The gap is widest at 1,000 lux.*

Bright light also came in longer stretches. The longest unbroken spell averaged about 23 minutes on days off and 16 minutes on workdays.

### 4. Time outdoors may explain part of it

Diary entries and sensor readings broadly agreed. The more time people said they spent outside, the more very bright light the sensor recorded:

| Time outdoors, from the diary | Share of window in very bright light |
|---|---:|
| Less than 1 hour | 10% |
| 1 to 2 hours | 14% |
| 2 to 4 hours | 23% |
| More than 4 hours | 35% |

When the analysis takes reported outdoor time into account, the gap between days off and workdays shrinks by about 42%, from 12.6 to 7.3 points. That fits the common-sense idea that people get outside more on days off. It does not prove it, because the diary covers the whole day and the sensor window covers only six hours.

### 5. A brighter half hour went with feeling slightly less sleepy

Through the week, people rated their sleepiness from 1 to 10, where 10 is extremely sleepy. Each rating was matched to the light in the 30 minutes before it, and compared with that same person's usual level.

When recent light was about ten times brighter than usual, sleepiness was **0.31 points lower (0.22 to 0.41)**. Stepping outside from a dim room can easily be a tenfold change. The effect is consistent but small on a 10-point scale. It draws on 2,263 ratings from 118 people, and allows for time of day, hours awake and the previous night's sleep.

![A line falling from about 5.6 to 3.7 on the sleepiness scale as recent light goes from dimmer than usual to brighter than usual.](images/05_recent_light_and_sleepiness.png)

*How to read this: further right means brighter than that person's usual, and lower means less sleepy. These are raw averages, so part of the slope is simply that evenings are both dim and sleepy. The 0.31 figure above adjusts for that.*

**What about the reverse?** If someone feels sleepier than usual, is their *next* half hour dimmer? Slightly, yes: about 5% dimmer for each extra point of sleepiness. The link is weak and faded to uncertain in one of the checks. It might be stronger on days off, but the data could not settle that.

![Left: two downward-sloping lines, steeper for days off than workdays, with overlapping shaded bands. Right: a bar chart showing most ratings were made between 08:00 and midnight.](images/06_sleepiness_and_the_next_half_hour.png)

*How to read this: on the left (workdays in blue, days off in red), moving right means sleepier than usual, and lower means the following half hour was dimmer. The wide, overlapping bands show how uncertain the difference between workdays and days off is. The right side shows when people made their ratings.*

### 6. No clear link with how the eye responds to light

Some people's eyes respond more strongly to light than others'. Could that explain who gets brighter days off? For 34 people the notebook could compare the two, using a lab test that measures how the pupil reacts after a flash of light.

**No clear relationship appeared.** With so few people the range is wide, so a modest link in either direction could still exist. The eye test also took place after the week of recording, so even a clear link would not show which came first.

![A scatter plot of 34 people with a nearly flat trend line.](images/07_pupil_response.png)

*How to read this: each dot is one person. If eye sensitivity mattered a lot, the dots would line up along a clear slope. They do not.*

---

## Does the result hold up?

A result that disappears when you change one small choice is not worth much. So the notebook changes the choices one at a time and looks again.

| What was changed | Brightness gap (D) | Excess difference (E) |
|---|---:|---:|
| **Nothing (main result)** | **12.2** (7.9 to 16.6) | **5.4** (2.6 to 8.7) |
| Use only 12:00 to 16:00, same days | 15.2 (10.0 to 20.4) | 5.8 (2.5 to 9.6) |
| Drop the first and last day of each recording (64 people) | 11.9 (7.5 to 16.3) | 5.1 (2.4 to 8.2) |
| Allow slightly more missing data | 12.1 (7.8 to 16.4) | 5.4 (2.6 to 8.6) |
| Leave out any one person | between 11.6 and 13.0 | between 4.9 and 5.7 |
| Lower the cut-off to 250 lux | 4.0 (**−2.0** to 9.9) | 5.7 (2.4 to 9.2) |
| Compare only back-to-back days (54 people) | not tested | 2.7 (**−1.3** to 6.9) |

Three different statistical models, fitted to the larger group of 87 people, gave a very similar brightness gap: between 12.6 and 13.1 points.

**The last two rows deserve attention:**

- **At 250 lux the gap is no longer clear.** This matches finding 3. Days off have more very bright light but less medium light, and a lower cut-off lumps the two together.
- **With back-to-back days, the excess difference shrinks and its range includes zero.** Days off often fall side by side, like a Saturday and Sunday, and neighbouring days tend to share the same weather. Some of the original pattern could come from that. In the same 54 people, though, the drop itself was too uncertain to be sure of (1.4 points lower, with a range from 4.5 lower to 1.6 higher).

![A chart of estimates under each alternative choice. Nearly all sit to the right of zero.](images/08_robustness_checks.png)

*How to read this: each row is one alternative choice, with E in blue and D in yellow. Results to the right of the vertical line are above zero. The bars that cross it are the two exceptions discussed above, plus D in the separate panel on the right, which looks at the typical light level instead of time in very bright light. The "coverage 95%" rows match the main result because every day used already met that stricter rule.*

---

## What this project cannot tell you

- **It cannot say what causes what.** People were observed living their lives. Nobody was assigned a workday or a day off.
- **The sensor sat on the wrist, not at the eye.** Sleeves, pockets and arm position all matter. On 20 days, people reported two hours or more outdoors but the sensor recorded very bright light for less than 5% of the window.
- **Late risers' days off are under-represented.** Days when someone woke after 10:00 were left out, and that removed 74 days off but only 32 workdays. Lazy mornings are mostly missing, and light before 10:00 or after 16:00 was not part of the main measure.
- **The people are not a cross-section of the public.** They were volunteers in one city, and about 80% of the main group were 35 or younger.
- **There is no data from October to January.** Recordings fell between late February and September. The darkest months could look quite different.
- **Brighter days have more room to vary.** Days off are both brighter and more variable. This analysis does not separate the two, so some of the extra variation may simply come with the extra light.
- **The records are short.** The main analysis typically had four workdays and two days off per person.
- **The second round of checks was exploratory.** Those findings are leads to test again with new people.

**Which days were lost, and why?** Most days lost to incomplete recordings were at the very start of someone's week, because the recording began after 10:00 that day. That is a quirk of how the study ran. The remaining fifth have no clear explanation, and most of those were workdays.

![Bar charts showing that most first days of recording failed the completeness rule, while very few middle days did.](images/09_where_days_were_lost.png)

*How to read this: taller bars mean more days thrown out for incomplete recordings. First days dominate, and middle days were rarely lost. Some bars rest on very few days (see the small "n=" labels).*

---

## What could come next

The numbers show *that* days off differ, but not *why*. So the notebook also designs a follow-up interview study that would ask people directly. To plan it, the 87 people with at least one of each kind of day were sorted into three groups:

| Pattern | People |
|---|---:|
| Clearly brighter days off | 57 |
| Little difference | 18 |
| Clearly brighter workdays | 12 |

The interviews would explore whether someone's light comes down to choice, opportunity, or things outside their control, such as caring duties or a windowless workplace. Other useful steps would be recording for several weeks, covering winter, and measuring light nearer the eye.

**A practical takeaway for anyone running a light study:** record several days off as well as workdays. One day off is a poor guide even to the next one.

---

## A guide to the notebook

Everything is in [`workday_vs_freeday_light.ipynb`](workday_vs_freeday_light.ipynb). It has 20 code cells in two halves, and the saved results are visible without running anything.

**First half: the main study**

| Cell | What it does |
|---|---|
| 1 | Writes down and locks the rules |
| 2 | Downloads the data and checks it is what was expected |
| 3 | Cleans the light readings |
| 4 | Matches each day to its diary entry and picks usable days |
| 5 | Calculates each day's bright-light measures |
| 6 | Runs the comparison on phase 1 only |
| 7 | Locks the method, runs phase 2, and estimates uncertainty |
| 8 | Repeats the brightness gap with a different statistical method, and looks at outdoor time |
| 9 | Looks at recent light and sleepiness |
| 10 | Tries six ways to break the result |
| 11 | Designs the interview follow-up |
| 12 | Gathers the figures and a short research note |

**Second half: the audit**

| Cell | What it does |
|---|---|
| R0 | Confirms the original numbers can be reproduced, and logs 18 issues to look into |
| R1 | Fixes labels, rounding and wording |
| R2 | Investigates which days were lost, and whether it matters |
| R3 | Separates the effect of day type from the effect of days being close together |
| R4 | Tests the statistical models harder |
| R5 | Looks at every brightness level, not just 1,000 lux |
| R6 | Adds the pupil test |
| R7 | Looks at the timing of light and sleepiness, in both directions |

**If the two halves disagree, trust the second.** For example, the short research note in cell 12 says the pupil data could not be retrieved and calls the effect "specific to very bright light". Cell R6 later obtained the pupil data, and cell R5 gives a fuller picture of the brightness levels. The issue log also lists a few tidying jobs, marked R10 and R11, that have not been done yet.

---

## How to run it yourself

You do not need to run anything to read the results. If you would like to:

**In Google Colab (easiest).** Upload the notebook to [Colab](https://colab.research.google.com/) and choose *Runtime > Run all*. It will ask to connect to your Google Drive, and it saves its results there in a folder called `light_exposome`.

**On your own computer.** You need Python 3 and Jupyter:

```bash
pip install jupyterlab numpy pandas scipy statsmodels matplotlib pyarrow pyreadr requests
jupyter lab workday_vs_freeday_light.ipynb
```

Results are saved in a `light_exposome` folder beside the notebook. To save them somewhere else, set the `LIGHT_PROJECT_BASE` environment variable to a folder of your choice.

Good to know:

- Run the cells in order, from top to bottom.
- Cell 2 downloads about 120 MB of data. It always fetches the same fixed version, so results should not drift over time.
- No graphics card is needed. A full run took about six minutes on an ordinary two-core machine.
- A clean rerun outside Colab (Python 3.13, pandas 3.0) gave the same results as those saved in the notebook. The pupil cell (R6) was the one part not retested, because the download site was blocked on that machine.
- **The pupil files may need downloading by hand.** If cell R6 cannot fetch them, download `PIPR_AUC_diff.RData`, `spectrawear_long.RData` and `brightertime_sleep_variables.RData` from [the Manchester data page](https://doi.org/10.48420/28911977), put them in the folder the cell prints, and run it again.
- A comment in cell R0 mentions `sleep_v2.ipynb`. That was an earlier working name for this same notebook.

**What is in this repository**

```text
workday-vs-freeday-light/
├── README.md                         this page
├── workday_vs_freeday_light.ipynb    the full analysis, with saved results
└── images/                           figures from the notebook, used on this page
```

---

## Data, licences and credit

All credit for designing the original study and collecting the data belongs to the University of Manchester team and their volunteers.

| Source | Used for | Licence |
|---|---|---|
| [UK Wearable Light Dataset, version 2.0.0](https://github.com/altugdidikoglu/UK_Wearable_Light_Dataset) (Didikoglu, 2026) | Light, diaries and sleepiness | CC0 1.0 (public domain) |
| [Relationships between light exposure and aspects of cognitive function in everyday life](https://doi.org/10.48420/28911977) (Didikoglu, Lucas and Brown, 2025) | Pupil test | CC BY 4.0 |

The original studies:

- Didikoglu A. et al. (2023). *Associations between light exposure and sleep timing and sleepiness while awake in a sample of UK adults in everyday life.* PNAS, 120(42), e2301608120. [doi.org/10.1073/pnas.2301608120](https://doi.org/10.1073/pnas.2301608120)
- Didikoglu A. et al. (2025). *Relationships between light exposure and aspects of cognitive function in everyday life.* Communications Psychology. [doi.org/10.1038/s44271-025-00373-9](https://doi.org/10.1038/s44271-025-00373-9)

The recommended daytime light level:

- Brown T. M. et al. (2022). *Recommendations for daytime, evening, and nighttime indoor light exposure to best support physiology, sleep, and wakefulness in healthy adults.* PLOS Biology, 20(3), e3001571. [doi.org/10.1371/journal.pbio.3001571](https://doi.org/10.1371/journal.pbio.3001571)

This is an independent analysis. The original authors have not reviewed or endorsed it. It is for research and education, and it is not medical advice.

**Author of this analysis:** Atrim Das · [GitHub](https://github.com/Das397) · [ORCID](https://orcid.org/0009-0000-6441-3769)

---

## Glossary

| Term | Plain meaning |
|---|---|
| **95% range (or confidence interval)** | How far an estimate might move with a different group of similar people. If it includes zero, "no difference" has not been ruled out. |
| **Bootstrap** | Redrawing the group of people thousands of times to see how steady a result is. |
| **D (brightness gap)** | How much brighter a person's days off are than their workdays. |
| **E (excess difference)** | How much more a workday and a day off differ than two days of the same kind. |
| **Exploratory** | An analysis chosen after seeing earlier results. Useful for ideas, weaker as evidence. |
| **Free day** | A day off. The figures use this term. |
| **KSS** | Karolinska Sleepiness Scale. Here, a 1 to 10 rating where 10 is extremely sleepy. |
| **Lux (lx)** | A unit for how much light lands on a surface. |
| **mEDI (melanopic EDI)** | Light in lux, adjusted to reflect how strongly it affects the body clock. |
| **Percentage point (pp)** | The plain difference between two percentages. From 12% to 24% is 12 percentage points. |
| **Phase 1 and phase 2** | The two rounds of the original study, with different volunteers. |
| **PIPR** | Post-illumination pupil response: how the pupil behaves after a flash of light. A lab measure of light sensitivity. |
| **Primary sample (2+2)** | The 65 people with at least two usable workdays and two usable days off. |
