# 🎌 Anime Feature Extraction & Analysis

> A Python-based data wrangling and feature engineering project that parses raw anime metadata, extracts structured features from unstructured text, and performs insightful exploratory analysis on top-ranked anime.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Project Structure](#project-structure)
- [Feature Engineering](#feature-engineering)
- [Analysis & Insights](#analysis--insights)
- [Technologies Used](#technologies-used)
- [Getting Started](#getting-started)
- [Results](#results)

---

## 🌟 Overview

This project demonstrates a core data science skill: **transforming messy, unstructured text data into clean, analysis-ready features**. The raw dataset contains anime titles with embedded metadata (episode counts, airing timestamps) packed into a single string field. Through custom parsing functions, this project extracts discrete, typed columns that unlock meaningful analysis.

Key goals:
- Parse episode counts and broadcast timestamps directly from title strings
- Calculate how long each anime aired (in months)
- Identify top-performing anime by score and episode count
- Demonstrate practical **regex-free string parsing** and **pandas feature engineering**

---

## 📦 Dataset

**File:** `anime.csv`

| Column  | Type    | Description                                                     |
|---------|---------|-----------------------------------------------------------------|
| `Rank`  | int     | Ranking position of the anime (1 = highest rated)              |
| `Title` | string  | Raw title string containing embedded episode count & timestamp  |
| `Score` | float   | Community rating score (scale: ~8.7 – 9.1)                     |

**Dataset Stats:**
- 📊 **50 records** — Top 50 ranked anime
- ⭐ **Score range:** 8.71 – 9.10
- 📈 **Mean score:** 8.88

**Sample raw `Title` entry:**
```
Fullmetal Alchemist: BrotherhoodTV (64 eps)Apr 2009 - Jul 20103,218,472 members
```

The `Title` field encodes:
- Episode count inside parentheses → `(64 eps)`
- Airing period after the closing parenthesis → `Apr 2009 - Jul 2010`

---

## 🗂 Project Structure

```
📁 anime-feature-extraction/
│
├── 📓 Feature_Extraction.ipynb   # Main Jupyter notebook
├── 📄 anime.csv                  # Raw dataset
└── 📄 README.md                  # Project documentation
```

---

## ⚙️ Feature Engineering

Three new features are extracted from the raw `Title` column:

### 1. 🎬 `Episodes` — Episode Count Extraction

A custom parser scans the title string for content enclosed in parentheses and strips the `" eps"` suffix to yield a clean integer.

```python
def episode_extract(txt):
    check = False
    data = ""
    for i in txt:
        if i == "(":
            check = True
            continue
        if i == ")":
            check = False
            break
        if check:
            data += i
    return data

df["Episodes"] = df['Title'].apply(episode_extract)
df["Episodes"] = df["Episodes"].str.replace(" eps", "")
df["Episodes"] = df["Episodes"].astype(int)
```

**Before:** `"Steins;GateTV (24 eps)Apr 2011 - Sep 2011..."`  
**After:** `Episodes = 24`

---

### 2. 🗓️ `TimeStamp` — Airing Period Extraction

A second parser picks up the 19-character date range immediately following the closing parenthesis of the episode count.

```python
def timestamp_extract(txt):
    check = False
    ts = ""
    for i in range(len(txt)):
        if txt[i] == ")":
            check = True
            continue
        if check:
            for j in range(i, i + 19):
                ts += txt[j]
            check = False
            break
    return ts

df["TimeStamp"] = df["Title"].apply(timestamp_extract)
```

**Before:** `"...TV (24 eps)Apr 2011 - Sep 2011..."`  
**After:** `TimeStamp = "Apr 2011 - Sep 2011"`

---

### 3. 📅 `TotalMonths` — Broadcast Duration

The timestamp string is split and parsed into `datetime` objects to compute the total number of months the anime aired.

```python
def total_months(ts):
    start, end = ts.split(" - ")
    start = pd.to_datetime(start)
    end = pd.to_datetime(end)
    months = (end.year - start.year) * 12 + (end.month - start.month)
    return months

df["TotalMonths"] = df["TimeStamp"].apply(total_months)
```

**Before:** `"Apr 2009 - Jul 2010"`  
**After:** `TotalMonths = 15`

---

## 📊 Analysis & Insights

After feature extraction, several analytical queries are performed on the enriched dataset:

### 🏆 Highest Scored Anime
```python
df[df['Score'] == df['Score'].max()]
```
Finds the single anime with the peak community score.

### 🥇 Top 5 Anime by Score
```python
df.nlargest(5, 'Score')['Title']
```

### 📺 Anime with Most Episodes
```python
# Using built-in pandas
df.nlargest(1, 'Episodes')

# Manual implementation (for demonstration)
max_ep = 0
for i in df['Episodes']:
    if i > max_ep:
        max_ep = i
df[df['Episodes'] == max_ep]
```

### ⏳ Longest Running Anime
```python
df[df['TotalMonths'] == df['TotalMonths'].max()]
```

---

## 🛠️ Technologies Used

| Tool / Library | Purpose |
|---|---|
| ![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white) | Core language |
| ![Pandas](https://img.shields.io/badge/Pandas-Data%20Manipulation-150458?logo=pandas) | DataFrame operations, `apply()`, type casting |
| ![NumPy](https://img.shields.io/badge/NumPy-Numerical-013243?logo=numpy) | Supporting numerical operations |
| ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter) | Interactive development environment |

---

## 🚀 Getting Started

### Prerequisites

Make sure you have Python 3.x installed along with the required libraries.

```bash
pip install pandas numpy jupyter
```

### Running the Project

1. **Clone or download** the repository
2. Place `anime.csv` in the same directory as the notebook
3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook Feature_Extraction.ipynb
   ```
4. Run all cells from top to bottom (`Kernel → Restart & Run All`)

---

## 📈 Results

After running the notebook, the original 3-column DataFrame is enriched to **6 columns**:

| Column        | Type    | Source     |
|---------------|---------|------------|
| `Rank`        | int     | Original   |
| `Title`       | string  | Original   |
| `Score`       | float   | Original   |
| `Episodes`    | int     | Extracted  |
| `TimeStamp`   | string  | Extracted  |
| `TotalMonths` | int     | Calculated |

**Key findings from the top 50 anime:**
- 🥇 Highest scoring anime: **Fullmetal Alchemist: Brotherhood** (Score: 9.10)
- 📺 Broadest episode range across the dataset spans from short 10-episode runs to 60+ episode series
- 📅 Airing durations vary from a single season to multi-year runs


---

> ⭐ If you found this project useful, feel free to star it and share!