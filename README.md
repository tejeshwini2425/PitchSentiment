# PitchSentiment 🏏

> NLP pipeline for sentiment scoring, excitement analysis, and event classification of IPL 2024 ball-by-ball commentary.

---

## Overview

PitchSentiment processes 17,092 balls of real IPL 2024 commentary text across 71 matches to answer a question traditional cricket analytics can't: **how exciting was each moment, in the words of the commentator?**

By combining VADER sentiment analysis with domain-specific event scoring, the pipeline produces a per-ball **excitement score** that reflects both the cricket event (boundary, wicket, dot ball) and the *tone* of the language used to describe it — capturing nuances like a commentator's awe at a stunning shot vs. a routine boundary.

---

## Dataset

**IPL 2024 Ball-By-Ball Commentary Dataset** by Amit Kumar Bhowmick  
Source: [Kaggle](https://www.kaggle.com/datasets/amitkumarbhowmick/ipl-2024-ball-by-ball-commentary-dataset)  
17,092 rows · 30 columns · 71 matches · Full IPL 2024 season

> Download the dataset from Kaggle and place it in an `archive/` folder in the project root before running the notebook.

---

## Deliverables

### 1. Excitement Scorer
A combined scoring formula blending two signals:

```
excitement_score = (0.7 × event_score) + (0.3 × VADER_compound)
```

**Event score** assigns objective excitement based on structured match data:

| Event | Score |
|---|---|
| Wicket | +1.0 |
| Six | +0.9 |
| Four | +0.6 |
| Dot ball | -0.1 |
| Wide / No-ball | -0.2 |
| Single / Other | 0.0 |

**VADER compound score** captures commentary tone — the same delivery can be described with vastly different levels of language intensity, and VADER picks up on that nuance (punctuation, capitalization, intensifiers).

The 70/30 weighting reflects a deliberate design decision: VADER is a general-purpose English sentiment tool that doesn't understand cricket jargon ("inswinger," "yorker," "midwicket"), so structured event data is the more reliable primary signal.

---

### 2. Excitement Curve

A ball-by-ball line chart showing how excitement rises and falls across an innings — visually capturing collapses, partnerships, boundary flurries, and quiet consolidation phases.

![Excitement Curve: RCB vs CSK](output/excitement_curve_match1.png)

*Single match prototype: RCB vs CSK (IPL 2024 Season Opener)*

![Excitement Curves: Sample Grid](output/excitement_curves_sample_grid.png)

*Six-match sample grid showing varied match shapes across the season*

---

### 3. Event Classifier

A rule-based NLP classifier that predicts the event type (wicket, six, four, dot ball, wide, appeal) from **commentary text alone** — without using structured columns like `isWicket` or `isBoundary`.

**Why this matters:** In real-world scenarios you often have raw scraped text without clean structured labels. This classifier proves the commentary text itself carries enough signal to recover event type.

**Iteration history:**

| Version | Accuracy | Key change |
|---|---|---|
| V1 | 52.2% | Basic keyword substring matching |
| V2 | 58.2% | Word-boundary regex (`\b`) — fixed "midwicket" false positives |
| V3 | 55.8% | Over-broad dot ball keywords hurt precision (rolled back) |
| V4 | 60.2% | Surgical unambiguous phrases only — best precision/recall balance |

The V2→V3→V4 story demonstrates a core NLP tradeoff: **precision vs. recall**. Adding more keywords improves recall (catching more real events) but can hurt precision (generating false positives). V3 over-reached; V4 found the right balance.

A ceiling of ~65% is realistic for a rule-based lexicon approach on natural-language cricket commentary — the irreducible error floor comes from commentary that describes *how* a delivery was bowled without explicitly signalling the outcome.

---

### 4. Word Cloud

High-excitement commentary only (excitement_score > 0.5) — visualising the vocabulary of exciting cricket moments rather than all 17,092 balls.

![Word Cloud](output/wordcloud_match1.png)

*RCB vs CSK season opener. Dominant words: "pull," "short," "length," "outside," "six," "catch" — reflecting the aggressive T20 commentary style of high-excitement moments.*

---

## Technical Stack

| Tool | Purpose |
|---|---|
| `pandas` | Data loading, cleaning, aggregation |
| `vaderSentiment` | Lexicon-based sentiment scoring |
| `re` (regex) | Word-boundary pattern matching for event classifier |
| `matplotlib` | Excitement curves and chart grid |
| `wordcloud` | High-excitement vocabulary visualisation |
| `openpyxl` | Reading `.xlsx` dataset |

---

## Key Findings

- **Median excitement score across IPL 2024: 0.0** — half of all deliveries are routine, as expected in T20 cricket. The distribution is right-skewed, pulled up by boundary/wicket events.
- **Most exciting match: RCB vs Punjab Kings** (avg excitement: 0.199) — 23 sixes, 42 fours, 17 wickets.
- **SRH appeared 3 times in the top 10** most exciting matches, consistent with their record-breaking aggressive batting in IPL 2024.
- **VADER limitation on cricket jargon:** Domain-specific terms ("inswinger," "yorker," "extra cover") score neutral in VADER's general-English dictionary, motivating the 70/30 hybrid weighting over a pure sentiment approach.

---

## Project Structure

```
PitchSentiment/
│
├── archive/                          ← raw data (download from Kaggle, not tracked by Git)
│   └── IPL24_All_Matches_Dataset.xlsx
│
├── output/
│   ├── excitement_curve_match1.png
│   ├── excitement_curves_sample_grid.png
│   ├── wordcloud_match1.png
│   └── ipl2024_match_excitement_summary.csv
│
├── cricket_sentiment_ai.ipynb        ← main notebook
├── .gitignore
└── README.md
```

---

## Setup & Usage

```bash
# 1. Clone the repo
git clone https://github.com/tejeshwini2425/PitchSentiment.git
cd PitchSentiment

# 2. Install dependencies
pip install pandas vaderSentiment wordcloud matplotlib openpyxl

# 3. Download the dataset from Kaggle and place it at:
#    archive/IPL24_All_Matches_Dataset.xlsx

# 4. Run the notebook
jupyter notebook cricket_sentiment_ai.ipynb
```

---

## Part of a Larger Portfolio

This is Phase 3 of an ongoing IPL Data Science portfolio:

| Phase | Project | Skills |
|---|---|---|
| 1 | [IPL Decoded EDA](https://github.com/tejeshwini2425/IPL-Decoded) | pandas, matplotlib, seaborn |
| 2 | [IPL Win Predictor](https://github.com/tejeshwini2425/IPL-Win-Predictor) | scikit-learn, Random Forest, feature engineering |
| 3 | **PitchSentiment** ← you are here | NLP, VADER, regex, word clouds |

---

*Built by [Tejeshwini](https://github.com/tejeshwini2425) · IPL 2024 data via Kaggle*
