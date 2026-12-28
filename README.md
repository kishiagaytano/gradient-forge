<div align="center">

# Gradient Forge: From Zero Coding to a Data Report

Workshop notebooks for learning data analysis in Python, with no coding experience needed.
Participants investigate real speed dating data together, then take on a Valentine's gift challenge by themselves.

[![Open the workshop in Colab](https://img.shields.io/badge/Workshop-open_in_Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/kishiagaytano/gradient-forge/blob/main/%5BPARTICIPANT%20NB%5D%20Speed%20Dating.ipynb)
[![Open the challenge in Colab](https://img.shields.io/badge/Challenge-open_in_Colab-BE185D?style=flat-square&logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/kishiagaytano/gradient-forge/blob/main/%5BCHALLENGE%5D%20Valentine%27s%20Gift.ipynb)
![Python](https://img.shields.io/badge/Python-3-3776AB?style=flat-square&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Level: beginner](https://img.shields.io/badge/Level-beginner-16A34A?style=flat-square)

*ACM Gradient FORGE: Shaping the First Metal · ACM FEU Tech · February 2026*

**Workshop lead and speaker:** Kishia Gaytano

</div>

---

## Overview

| | |
|---|---|
| **The event** | Gradient FORGE, a 4-hour Python workshop by ACM FEU Tech, held in February 2026 for 50 participants. |
| **The goal** | Go from zero coding to a finished data-investigation report in one session. |
| **The question** | What influences attraction and a "yes" in speed dating? |
| **The format** | A guided notebook to complete with the instructor, then an independent challenge. |
| **The tools** | Python, pandas, NumPy, Matplotlib and seaborn, in Google Colab or Jupyter. |

Diagram colours:
![Data](https://img.shields.io/badge/Data-475569?style=flat-square)
![Guided workshop](https://img.shields.io/badge/Guided_workshop-2563EB?style=flat-square)
![Independent challenge](https://img.shields.io/badge/Independent_challenge-BE185D?style=flat-square)
![Result](https://img.shields.io/badge/Result-16A34A?style=flat-square)

---

## Demo

These are the three charts that participants build in the guided notebook.

![Three workshop charts: attractiveness against fun, charm score by decision, and average ratings by age group](docs/demo/workshop-charts.png)

Made by completing the notebook's steps on the data in this repository. Chart styling will vary with your own code.

---

## How the workshop flows

```mermaid
flowchart TB
    D1[("Speed dating data<br/>8,378 rows")] --> W

    subgraph W["Guided workshop"]
        direction LR
        A["Profile"] --> B["Clean"]
        B --> C["Create<br/>features"]
        C --> E["Visualise"]
        E --> F["Explain"]
    end

    W --> S["Skills to reuse"]
    S --> CH["Independent challenge<br/>choose your own questions"]
    D2[("Valentine's gift data<br/>218 products")] --> CH
    CH --> R["Data-investigation report<br/>2 to 3 charts and findings"]

    classDef data fill:#475569,stroke:#1E293B,color:#FFFFFF
    classDef work fill:#2563EB,stroke:#1E40AF,color:#FFFFFF
    classDef chal fill:#BE185D,stroke:#831843,color:#FFFFFF
    classDef out fill:#16A34A,stroke:#166534,color:#FFFFFF

    class D1,D2 data
    class A,B,C,E,F work
    class CH chal
    class S,R out
    style W fill:none,stroke:#2563EB,stroke-width:2px,stroke-dasharray:6 4
```

---

## The two notebooks

### 1 · Guided workshop: Speed Dating

Cells marked `YOUR CODE HERE` are for participants to fill in. The comments explain what each step does and why.

| Part | What participants learn |
|---|---|
| **Introduction** | What each column means |
| **Data profiling** | Preview rows, check the structure, read summary statistics |
| **Data cleaning** | Remove duplicates, fill missing numbers with the median and missing categories with the mode |
| **Feature engineering** | Drop a column, create a **charm score** (attractiveness + fun), group ages |
| **Visualisation and insights** | Build a scatterplot, a boxplot and a heatmap, then write key findings |

### 2 · Independent challenge: Valentine's Gifts

Participants choose two or three questions about Amazon's Valentine's bestsellers and answer them with data.

| Criterion | Points |
|---|:-:|
| Data exploration and cleaning | 30 |
| Analysis quality | 30 |
| Visualisations | 20 |
| Insights and communication | 20 |
| **Total** | **100** |
| Bonus, such as a popularity score or a heatmap | up to +10 |

---

## Getting started

<details open>
<summary><b>Option A · Google Colab</b> (nothing to install)</summary>

1. Open the [workshop](https://colab.research.google.com/github/kishiagaytano/gradient-forge/blob/main/%5BPARTICIPANT%20NB%5D%20Speed%20Dating.ipynb) or the [challenge](https://colab.research.google.com/github/kishiagaytano/gradient-forge/blob/main/%5BCHALLENGE%5D%20Valentine%27s%20Gift.ipynb).
2. Choose **File → Save a copy in Drive** to keep your work.
3. Add a code cell at the top and run this to load the data:

```python
!wget -q https://raw.githubusercontent.com/kishiagaytano/gradient-forge/main/speed_dating.csv
!wget -q https://raw.githubusercontent.com/kishiagaytano/gradient-forge/main/valentines_gift.csv
```

4. Run the cells from top to bottom, filling in each `YOUR CODE HERE`.
</details>

<details>
<summary><b>Option B · Your own computer</b></summary>

You need Python 3 and Git.

```bash
git clone https://github.com/kishiagaytano/gradient-forge.git
cd gradient-forge
pip install pandas numpy matplotlib seaborn notebook
jupyter notebook
```

Open either notebook. The data is already in the same folder.
</details>

---

## The data

| File | Size | Contents | Source |
|---|---|---|---|
| `speed_dating.csv` | 8,378 rows, 15 columns | One rating of one date per row, from 21 Columbia University sessions held from 2002 to 2004 | [Speed Dating on Kaggle](https://www.kaggle.com/datasets/mexwell/speed-dating) |
| `valentines_gift.csv` | 218 rows, 11 columns | Amazon's top Valentine's gifts in 2024: ratings, reviews and prices | [2024 Amazon Best Sellers on Kaggle](https://www.kaggle.com/datasets/kanchana1990/2024-amazon-best-sellers-top-valentine-gifts), ODC-By licence |

Neither file is tidy, so there is something real to clean:

| File | What to look for |
|---|---|
| Speed dating | 236 duplicate rows, about half of the incomes missing, unexpected codes in `met` |
| Valentine's gifts | An empty `price` column (use `price/value`), 49 missing prices, 172 missing descriptions |

---

## Limits

| Limit | What it means |
|---|---|
| **One person's decision** | `dec` records whether the rater said yes. It does not show a mutual match. |
| **Whose age and gender** | `age`, `gender`, `income`, `goal` and `career` describe the person giving the ratings, not their date. |
| **A link is not a cause** | The charts show ratings and decisions moving together, not why. |
| **Uneven age groups** | After cleaning, only 26 rows are aged 18 to 19, against 3,818 aged 26 to 30. |
| **A specific group and time** | The speed dating data comes from mostly young adults at one university over 20 years ago. |
| **No answer key** | This repository has the participant notebooks only. |

---

## Project structure

```text
gradient-forge/
├── [PARTICIPANT NB] Speed Dating.ipynb     guided workshop
├── [CHALLENGE] Valentine's Gift.ipynb      independent challenge
├── speed_dating.csv                        workshop data
├── valentines_gift.csv                     challenge data
├── docs/demo/                              example charts
└── README.md
```

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| `FileNotFoundError: speed_dating.csv` | In Colab, run the data cell from **Getting started** first. |
| `NameError: name 'plt' is not defined` | Fill in and run the import cell at the start of Part V. |
| An error mentions `match_decision` | Run the attractiveness and fun chart first. It creates that column. |
| Results look wrong after changing a cell | Restart the session and run every cell from the top. |

---

<div align="center">

**Built with** [Python](https://www.python.org/) · [pandas](https://pandas.pydata.org/) · [Matplotlib](https://matplotlib.org/) · [seaborn](https://seaborn.pydata.org/) · [Google Colab](https://colab.research.google.com/)

No licence has been declared for the notebooks. The datasets belong to their original sources.

</div>
