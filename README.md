# Amazon People Analytics | The Real Break Pilot

**Operational Strategy & People Analytics Externship · Extern · October 2026**

[**Final slides (PDF)**](slides/Real-Break-Pilot.pdf) · [**View Python code**](notebooks/feedback.ipynb) · [**Run in Colab**](https://colab.research.google.com/github/Steve0a/Amazon-People-Analytics/blob/main/notebooks/feedback.ipynb) · [View my verified Extern project](https://extern.com/portfolios/steve-oduro-amoyaw?utm_source=portfolio&utm_medium=referral&utm_campaign=3c768b04-ab6b-4508-97fc-5960e335602f&utm_content=copy_editor&portfolio_code=3c768b04-ab6b-4508-97fc-5960e335602f#work-amazon-operational-strategy-people-analytics-externship)

[![Real Break proposal for Amazon fulfillment centers](slides/slide-1.png)](slides/Real-Break-Pilot.pdf)

## The business question

How much of a 30-minute break is left after walking to the break area? I wanted to understand whether giving fulfillment center associates more time to rest could help them maintain their pace late in a shift.

## What I found

**Scheduling and physical workload came up in 79 of 132 sources (60%).** It was the most common theme in my sample.

| Evidence | Why it mattered |
| --- | --- |
| 81 negative mentions versus 34 positive mentions about scheduling and workload on Glassdoor | I looked more closely at what made long shifts difficult. |
| All 8 worker videos discussed hours or workload | The videos helped explain how walking time and pressure to meet targets could cut into rest. |
| Full-time associates wrote 11 of the 15 negative reviews | I chose this group for the first pilot. |

## How I analyzed the feedback

![My Extern process from role mapping through data collection, text analysis, prioritization and pilot design](images/process.svg)

I cleaned **124 Glassdoor reviews and 8 YouTube video transcripts** in Python, tagged themes with keywords and compared sentiment across groups. I ranked groups by impact, severity and size, then mapped where full-time associates lost recovery time during a shift.

[Explore the Colab notebook](notebooks/feedback.ipynb) to see how I cleaned reviews, scored sentiment with TextBlob and compared keywords. It runs on fictional examples to protect employee privacy.

[View the segment scores](segment-priorities.csv) · [See the proposed pilot and measures](pilot.md)

## My recommendation

Test **Real Break** for two weeks in one night-shift pick and pack zone. Start the break clock when associates reach the rest area, move rest stations closer, stagger breaks and allow a 10-minute grace period before normal productivity targets resume.

Compare the change in packages per hour over the final three hours with a similar zone using its usual breaks. Ask associates to rate their rest daily on a 1–5 scale.

*This was an externship proposal. Public feedback is self-selected, and the analysis cannot establish whether changing breaks would reduce turnover. No pilot results are claimed.*

## Final presentation

Select a slide to enlarge it or [open the full five-slide deck](slides/Real-Break-Pilot.pdf).

| 02 · Scheduling and workload | 03 · Why full-time associates? |
| --- | --- |
| [![Workload evidence from reviews and videos](slides/slide-2.png)](slides/slide-2.png) | [![Priority scores for five groups](slides/slide-3.png)](slides/slide-3.png) |
| **04 · Real Break design** | **05 · Timeline and success measures** |
| [![Break timing, coverage and rate adjustments](slides/slide-4.png)](slides/slide-4.png) | [![Pilot timeline and proposed measures](slides/slide-5.png)](slides/slide-5.png) |
