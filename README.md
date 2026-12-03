# SWYNEX Exploratory Data Analysis
### US Colleges: What drives tuition, and does it pay off?

Task 2 of the SWYNEX Technologies internship. I explored the cleaned dataset from Task 1 ([SWYNEX-Data-Cleaning-Preparation](https://github.com/malakmushtaqofficial/SWYNEX-Data-Cleaning-Preparation)) using Python, Pandas and Matplotlib.

## Dataset
`data/us_colleges_cleaned.csv`: 2,973 US colleges, 17 columns (tuition, room & board, college type, degree length, state). **795** of them also have graduate-pay data (early/mid-career pay, STEM share, "makes the world better" share).

## Questions
1. How much does college cost, and how do public, private and for-profit colleges differ?
2. Where is it cheaper or costlier (state, 2-year vs 4-year)?
3. Does a more expensive college lead to higher graduate pay?
4. What looks unusual in the data?

## Key statistics
| Column | Mean | Median | Min | Max |
|---|---|---|---|---|
| In-state tuition | $16,491 | $10,099 | $480 | $59,985 |
| Out-of-state tuition | $20,533 | $17,486 | $480 | $59,985 |
| Room & board (1,879 colleges) | $10,095 | $10,000 | $30 | $21,300 |
| Early-career pay (795) | $51,074 | $49,700 | $32,500 | $88,800 |
| Mid-career pay (795) | $92,334 | $89,600 | $60,100 | $158,200 |

Tuition is right-skewed (skew 1.04): the mean is far above the median. The histogram has two humps (a cheap public group and an expensive private group), and the IQR rule finds **0 outliers**.

![Tuition distribution](images/01_tuition_distribution.png)

## 8 insights

**1. Private colleges cost about 5.7x more than public ones.** Median in-state tuition: public $5,134, for-profit $15,045, private $29,500. The middle 50% of public colleges ($3,480 to $7,897) does not overlap with the middle 50% of private ones ($18,292 to $38,820).

![Tuition by type](images/02_tuition_by_type.png)

**2. Only public colleges charge out-of-state students more.** 100% of for-profit and 99.9% of private colleges charge everyone the same. Public colleges' typical out-of-state price ($11,145) is about 2.2x the in-state price, an average premium of $7,578 per year.

![In-state vs out-of-state](images/03_in_vs_out_of_state.png)

**3. A private 2-year college costs more than a public 4-year college.** Public: $4,110 (2-year) vs $8,938 (4-year). Private: $15,974 vs $30,198. For-profit: $13,800 vs $16,882. A private 2-year ($15,974) is almost twice a public 4-year ($8,938).

![2-year vs 4-year](images/04_two_vs_four_year.png)

**4. Location changes the price, but comparing states needs care.** Ranking by all colleges mostly reflects each state's mix of community and private colleges, so I compared **public 4-year colleges only** (42 states with at least 5 such colleges). Medians range from $6,178 (New Mexico) and $6,300 (Utah) to $13,702 (Pennsylvania) and $14,212 (New Hampshire), about 2x to 2.3x. Puerto Rico is lowest at $2,266.

![States](images/05_states_public_4year.png)

**5. At public colleges, housing costs more than tuition.** Room & board is 54% of the total in-state cost at public colleges, 34% at for-profit and 25% at private (colleges that report housing). Among public colleges with housing, median room & board is $9,264 vs $7,770 tuition.

![Housing share](images/06_housing_share.png)

**6. Higher tuition goes with higher graduate pay.** Correlation between tuition and mid-career pay is 0.63. Each extra $10,000 of tuition goes with about $7,700 more pay. This is correlation, not proof of cause.

![Tuition vs pay](images/07_tuition_vs_pay.png)

**7. STEM share explains pay as well as tuition does.** Correlation of STEM share with mid-career pay is also 0.63. Median pay rises from $82,400 (0 to 10% STEM graduates) to $112,650 (31%+). Part of Insight 6 is a major-mix effect.

![STEM vs pay](images/08_stem_vs_pay.png)

**8. Meaningful work pays less, and pay growth is uniform.** The share of graduates who say their work makes the world better has a correlation of -0.31 with pay. Mid-career pay is about 1.8x early-career pay at almost every college (range 1.66x to 2.01x).

![Meaning and growth](images/09_meaning_and_growth.png)

![Correlations](images/10_correlation_heatmap.png)

## Anomalies and limits
- **Likely data error:** Lassen Community College reports room & board of **$30**; the next lowest values are $536 and $950. I kept the row and flagged it, since it cannot be verified.
- **Salary data is not a random sample:** it has no for-profit colleges and 99.5% of its rows are 4-year colleges, so pay insights apply to 4-year public and private colleges.
- **Top-paid colleges are technical or elite research colleges** (Harvey Mudd $158,200, MIT $155,200, Caltech $151,600, Stanford $145,200).
- **Correlation is not causation.** Tuition and pay are both linked to student background and major mix.
- Pay figures come from Payscale self-reported data (via TidyTuesday), and tuition from the US Department of Education.

## Repository structure
```
SWYNEX-Exploratory-Data-Analysis/
├── data/
│   └── us_colleges_cleaned.csv
├── notebook/
│   └── data_eda.ipynb
├── images/
│   ├── 01 to 10 chart PNGs
│   ├── linkedin_1_summary.png
│   └── linkedin_2_insights.png
└── README.md
```

## How to run
```bash
pip install pandas numpy matplotlib jupyter
cd notebook
jupyter notebook data_eda.ipynb
```

## Tools
Python, Pandas, NumPy, Matplotlib, Jupyter Notebook
