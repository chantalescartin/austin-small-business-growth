# Finding Austin Small Businesses Ready to Grow

**Where should a small-business program look for owners ready for their next stage of growth? And how can it show what changed after they joined?**

Individual project · Data Analysis, M.S. in Marketing, Texas McCombs · Fall 2026

---

## TL;DR

- **Question:** The Small Business Impact Program (SBIP) at Texas McCombs coaches Central Texas owners of established businesses with under $1M in annual revenue. Where should it recruit, and how should it measure progress?
- **Recommendation:** Recruit across industries, starting each audience in its strongest ZIP:
  - law firms in 78701 and interior designers in 78703
  - real estate brokerages in 78746 and physician practices in 78705
  - restaurants and salons in 78704, and insurance agencies in 78759

  Reach them through each industry's association. Then track one metric per owner, agreed at enrollment, with a six-month check-in.
- **Evidence:** 5 data sources: 250,879 directory listings, 43,154 sales-tax permit outlets and the 2023 Census count of 260,251 nonemployer establishments.
- **Methods:** multi-source analysis, a ZIP concentration index, a cohort comparison of restaurant expansions, maps and a measurement plan (details below).

## Methods and tools

- **Combining 5 sources that count different things:** Census establishments, directory listings, permitted outlets and employer sites. Each keeps its own denominator instead of being mixed with the others.
- **Ranking industries and ZIPs:** 645 six-digit NAICS activities. The top activity in each sector, then the top 3 ZIPs for each.
- **Concentration index (location quotient):** an industry's share of listings in a ZIP divided by its share across Austin. This separates big ZIPs from specialized ones.
- **Source bias check:** how the industry mix changes between the full directory, its verified-only subset and the permit register.
- **Cohort comparison:** restaurant operators with one vs. two or more earlier outlets, tracked for a move into a new ZIP over 12 months.
- **Maps:** bubble maps of ZIP centers over the city boundary.
- **Measurement design:** baseline, completion and six-month follow-up for each owner, plus rules for cohort reporting.
- **Data validation:** checks for duplicates, missing values and published totals at every step.

Tools: Python (pandas, NumPy, matplotlib) in Google Colab. ChatGPT helped compare industry views and edit the memo (see the LLM statement at the end of the notebook).

## The problem

SBIP offers education and mentorship to owners of established, non-venture businesses with under $1 million in annual revenue. The program needed two answers:

- where to find owners ready for their next step
- how to document what changed after they participated

The catch: no dataset shows "ready to grow." Each source sees a different slice of businesses, so the answer depends on combining them carefully.

## How I approached it

| Step | What I did | What I learned |
|---|---|---|
| 1. Region | Ranked industries in the 2023 Census Nonemployer Statistics for 5 counties | Professional services lead the region (17.9%). Construction leads in Bastrop and Caldwell. Travis County holds 58.6% of the total |
| 2. Austin ZIPs | Ranked 645 activities and 102 ZIPs in a Data Axle search of businesses with annual sales under $1M | Five ZIPs hold 29.1% of all listings. 78701 leads |
| 3. Concentration | Compared each industry's share in a ZIP with its share across Austin | Physician offices in 78705 are 5.3× their usual share. Law offices in 78701 are 3.6× |
| 4. Source check | Compared the full directory, its verified-only subset and the permit register | Health care is 16% of all listings but 43% of verified ones. Basing recruitment targets on one source would skew them |
| 5. Growth signal | Tracked restaurant operators opening in a new ZIP within a year | 11 cases. Operators with several outlets expanded about 6× as often as single-outlet owners |
| 6. Measurement | Designed a baseline and six-month follow-up for each owner | Report growth observed after participation, not growth caused by the program |

![Five ZIPs account for 29.1% of Austin directory listings](charts/03_listings_by_zip.png)

## Results

Where to start in Austin:

| Audience | First ZIP | Why there | Partner to approach |
|---|---|---|---|
| Solo and small law firms | 78701 | 3,225 listings, vs. 1,020 in the next ZIP | Austin Bar Association, Solo/Small Firm Section |
| Interior design firms | 78703 | First in both sources: 130 directory listings, 103 permitted outlets | ASID Austin Design Community |
| Independent real estate brokerages | 78746 | 1,132 listings, followed closely by 78759 (1,088) | Austin Board of REALTORS® / Unlock MLS |
| Independent physician practices | 78705 | 1,546 listings, 5.3× the usual share | Travis County Medical Society |
| Restaurants and beauty salons | 78704 | 566 restaurant and 318 salon listings in one ZIP | Texas Restaurant Association, Greater Austin Chapter |

Two more places to start: insurance agencies in 78759 (554 listings), and the Economic Growth Business Incubator (EGBI) for referrals across industries.

![Industry share in each ZIP relative to its share across Austin](charts/05_industry_concentration.png)

**The source changes who you see.** Health care is 15.9% of all directory listings but 42.6% of verified-only listings. Retail is 34.6% of permitted outlets. A recruitment target set from one source would favor some industries over others.

![Industry mix by source](charts/04_source_mix.png)

**Restaurant case.** In the Texas Comptroller permit data, 11 restaurant operators opened in a new Austin ZIP within a year. They split into two groups:

- 6 of 1,110 with one earlier outlet (0.54%)
- 5 of 152 with two or more (3.29%)

Multi-outlet operators expand about six times as often. Yet single-outlet owners supply about half the cases, so the program should test a different message for each group.

![Restaurant operators entering a new ZIP](charts/08_restaurant_case.png)

## Measuring progress

| When | What to record | What the program can report |
|---|---|---|
| Before the first session | Growth goal, one metric, baseline for the previous 90 days | Each firm's starting point |
| At completion | Decision made and action taken | How many firms took a concrete step |
| Six months later | Same metric, same source, same window length | Change per firm, plus how many firms reported back |

Example: a restaurant with 2 recurring catering clients at entry and 6 at follow-up reports 4 more clients. Results are described as growth observed after participation. Saying the program *caused* that growth would need a comparison group.

## Limits

- **Listings are not firms:** a listed lawyer or physician may work for someone else. Ownership, eligibility and revenue must be confirmed with each owner.
- **Sales bands are estimates:** Data Axle's sales ranges approximate the under-$1M audience but don't verify revenue.
- **Permits miss most services:** the sales-tax register has 41 law offices vs. 12,782 directory listings. It shows where businesses are, not how many there are.
- **Small numbers:** the restaurant comparison rests on 11 cases. It is a basis for testing messages, not for setting targets.
- **Different dates and populations:** the Census data is from 2023; the directory and permits from September 2026.

## What's in this repo

- `austin_small_business_analysis.ipynb`: the full analysis and memo, with every chart and table
- `data/`: the public inputs: Census Nonemployer Statistics, Texas Comptroller permits (taxpayer numbers replaced with group numbers), and City of Austin ZIP centers and city boundary
- `data/README.md`: sources, and how to recreate the licensed inputs
- `charts/`: the figures

The Data Axle and SimplyAnalytics exports come from subscription databases, so they are not shared here. The notebook keeps the results of the original run. To re-run it, add your own exports to `data/licensed/` (see `data/README.md`). Then open the notebook in Jupyter or Google Colab from the repo folder:

```bash
pip install -r requirements.txt
```

## About this project

Individual project for Data Analysis, M.S. in Marketing, Texas McCombs, Fall 2026. It is written as a memo for the Small Business Impact Program at the Brumley Institute for Graduate Entrepreneurship.

This is coursework, not an official Brumley or McCombs publication. Partner organizations are named as outreach ideas based on their public descriptions, not as endorsements.

**Chantal Escartin** · [chantalescartin.com](https://chantalescartin.com) · [LinkedIn](https://www.linkedin.com/in/chantal-escartin/)

_Repo set up with help from Claude Code._
