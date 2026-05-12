# Pokémon TCG Market Price Analysis

**What Drives the Value of Pokémon Trading Cards?**

**Author:** Matt Ong
**Course:** ICS 604 – Applied Data Science, Spring 2026

---

## Project Overview

This project investigates what card attributes most strongly correlate with secondary market prices in the Pokémon Trading Card Game (TCG). Using non-parametric statistical methods—permutation tests, bootstrap confidence intervals, and Total Variation Distance—we analyze over 13,000 cards spanning 1999–2023 to answer three research questions:

1. **Which card attributes (rarity, type, set era, HP) are the strongest predictors of market price?**
2. **How have average card prices changed over time across different set eras, and do certain eras show greater price volatility?**
3. **Is there a statistically significant price premium for Base Set (1999) cards compared to cards of equivalent rarity from later sets?**

## Repository Contents

```
├── README.md                              # This file
├── requirements.txt                       # Python dependencies
├── pokemon_tcg_analysis.ipynb             # Main analysis notebook (all code + outputs)
├── pokemon_tcg_final_report.pdf           # Written report
├── pokemon_prices.csv                     # TCGplayer market prices (~14,000 cards)
├── pokemontcgdatamaster_19992023.csv      # Card attributes dataset (17,172 cards)
└── fig_*.png                              # Generated figures (reproduced by notebook)
```

## Datasets

| Dataset | Records | Source |
|---------|---------|--------|
| **Pokemon TCG API Prices** (`pokemon_prices.csv`) | ~14,000 | Fetched from [Pokemon TCG API](https://pokemontcg.io/) – TCGplayer market price snapshots |
| **TCG Data Master** (`pokemontcgdatamaster_19992023.csv`) | 17,172 | [Kaggle – Adam PQ](https://www.kaggle.com/datasets/adampq/pokemon-tcg-all-cards-1999-2023) – detailed card attributes |

Both datasets are included in this repository. No external downloads or API calls are needed to reproduce the results.

## Environment Setup

**Prerequisites:** Python 3.10+ and pip.

```bash
# 1. Clone the repository
git clone https://github.com/legacysti/UH604_Final_PokemonTCG_analysis.git
cd UH604_Final_PokemonTCG_analysis

# 2. (Recommended) Create a virtual environment
python -m venv venv
source venv/bin/activate        # macOS/Linux
# venv\Scripts\activate         # Windows

# 3. Install dependencies
pip install -r requirements.txt
```

The `requirements.txt` includes:

- `pandas >= 2.0`
- `numpy >= 1.24`
- `matplotlib >= 3.7`
- `seaborn >= 0.12`

No GPU or special hardware is required. All analyses run on standard hardware in under 5 minutes.

## Running the Analysis

```bash
# Launch the notebook
jupyter notebook pokemon_tcg_analysis.ipynb
```

Run all cells sequentially from top to bottom (**Cell → Run All** or **Kernel → Restart & Run All**). The notebook is self-contained: it loads the data, performs all preprocessing, runs the statistical tests, and generates every figure and table referenced in the written report.

All cells have been pre-executed, so outputs (figures, tables, printed results) are already visible in the `.ipynb` file without needing to re-run. However, re-running will reproduce identical results thanks to `np.random.seed(42)` used before every randomized procedure.

## Notebook Structure

The notebook is organized into the following sections:

| Section | Description |
|---------|-------------|
| **1. Introduction and Motivation** | Problem statement, research questions, methods overview |
| **2. Dataset Description** | Data sources, key variables, anticipated challenges |
| **3. Data Loading and Preprocessing** | Load CSVs, merge datasets, clean and prepare features |
| **4. Exploratory Data Analysis** | Price distributions, box plots by rarity/era/type, HP scatter |
| **5. RQ1: Attribute Predictors of Price** | Permutation tests (TVD) for rarity, type, era; correlation test for HP |
| **6. RQ2: Price Trends Over Time** | Median price by year, bootstrap CIs by era, volatility analysis |
| **7. RQ3: Base Set Premium** | Rarity-matched permutation test comparing Base Set to later sets |

## Interpreting the Outputs

### Key Results

- **RQ1:** Rarity is the strongest price predictor (TVD = 0.3177, p = 0.0000), followed by set era (TVD = 0.2706), HP (r = 0.309), and elemental type (TVD = 0.0810). All significant at α = 0.05.
- **RQ2:** E-Card era has the highest median price ($14.57). Modern eras (Sword & Shield, Sun & Moon) show the highest price volatility despite having the lowest medians.
- **RQ3:** Base Set cards carry a statistically significant premium of approximately 3.1× over equivalent-rarity cards from later sets (observed difference in mean log-price = 0.4843, p = 0.0000).

### Generated Figures

The notebook saves 12 figures to the working directory as `.png` files. These correspond directly to Figures 1–12 in the written report:

| File | Report Figure | Content |
|------|---------------|---------|
| `fig_price_distribution.png` | Figure 1 | Raw and log-transformed price distributions |
| `fig_perm_rarity.png` | Figure 2 | Permutation test: rarity tier vs. price |
| `fig_perm_era.png` | Figure 3 | Permutation test: set era vs. price |
| `fig_hp_vs_price.png` | Figures 4–5 | HP vs. price scatter with trend line |
| `fig_perm_type.png` | Figure 6 | Permutation test: elemental type vs. price |
| `fig_price_by_rarity.png` | Figure 7 | Box plot of price by rarity tier |
| `fig_price_by_type.png` | Figure 8 | Box plot of price by Pokémon type |
| `fig_price_by_era.png` | Figure 9 | Box plot of price by era |
| `fig_bootstrap_era.png` | Figure 10 | Bootstrap CIs and volatility by era |
| `fig_price_by_year.png` | Figure 11 | Median price trend by release year |
| `fig_perm_baseset.png` | Figure 12 | Permutation test: Base Set premium |

## Use of AI Tools

Claude (Anthropic) assisted with notebook structure, Python code for statistical tests, initial report drafts, and PDF formatting. All interpretations and conclusions reflect the author's own understanding.

## References

1. PriceCharting. Pokémon Cards Price Guide. https://www.pricecharting.com/category/pokemon-cards
2. Choksi, P. (2024). Pokémon Cards. https://www.kaggle.com/datasets/priyamchoksi/pokemon-cards
3. Kim, D. (2024). PriceCharting Historic Data. https://www.kaggle.com/datasets/davidkim2003/pokemon-pricecharting-historic-data
4. Adam PQ. (2023). TCG All Cards 1999–2023. https://www.kaggle.com/datasets/adampq/pokemon-tcg-all-cards-1999-2023
