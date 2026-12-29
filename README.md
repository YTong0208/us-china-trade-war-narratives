# Online Narratives about China during the US–China Trade War

How did online narratives surrounding China evolve during the US–China trade war?
This project combines topic modeling, sentiment analysis and reply-network analysis on Twitter/X data.

## Data

- English-language posts, compared across two phases:
  - **Phase 1:** January–February 2025
  - **Phase 2:** April–May 2025
- Size: `13,124` posts
- Raw data are **not included** in this repository, to protect users' privacy. See [`data/README.md`](data/README.md).

## Methods

1. **Cleaning:** column selection, language filter, removal of retweets
2. **Topic modeling:** BERTopic, with manually labelled topics used as narratives
3. **Reply network:** directed graph (NetworkX, Gephi); influential hubs identified by degree centrality
4. **User tiers:** engagement score = likes + retweets + replies + quotes
5. **Hub sentiment:** tone of replies received by the main hubs vs. other accounts (Twitter-RoBERTa)
6. **Accounts by narrative:** which hubs and user tiers carry which topics

AI assistant accounts are kept in the dataset and filtered out only where relevant.

## Key findings

- `Framing pivoted sharply after the March 2025 tariff escalation: security and tech-threat narratives fell from 18.23% combined in Phase 1 to 1.87% in Phase 2, while economic leverage narratives ("China holds the cards" / US dependency) surged from 1.28% to 8.63%, alongside a rise in General / Other commentary (75.23% to 81.41%).`
- `Reply networks remained fragmented with near-total hub turnover: only two accounts (a BRICS/geopolitics news account and a major news/commentary aggregator) stayed in the top 10 by replies received across both phases, with moderate correlation between replies received and total engagement (Spearman ρ = 0.349 in Phase 1; 0.358 in Phase 2). Macro-narrative choice showed no statistically significant association with engagement tier (χ² = 20.25, dof = 15, p = 0.163).`
- `- Overall tone remained predominantly negative across both phases, shifting only negligibly toward neutral (mean score −0.423 in Phase 1 to −0.401 in Phase 2; Cliff’s δ = 0.064). Regarding reply tone, in Phase 1 replies to top-10 hubs (n=394, mean = −0.564) were significantly more negative than replies to other accounts (n=3,004, mean = −0.494; Cliff’s δ = −0.115, p = 0.000197), whereas in Phase 2 this gap disappeared and slightly reversed without reaching statistical significance (top-10 hubs: n=226, mean = −0.490 vs. others: n=2,476, mean = −0.532; Cliff’s δ = 0.063, p = 0.117).`

## Repository structure

```
├── data/README.md
├── notebooks/
│   ├── 01_cleaning.ipynb
│   ├── 02_topic_modeling.ipynb
│   ├── 03_reply_network.ipynb
│   └── 04_tiers_and_sentiment.ipynb
├── outputs/figures/
├── requirements.txt
└── .gitignore
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook
```

Place the dataset in `data/` and run the notebooks in numerical order.

## Limitations

- English posts only
- Two short time windows, so results may not generalize to the whole trade war
- Replies show interaction, not necessarily agreement

## Author

** Ye Tong** – MSc Data Analytics for Business and Society, Ca' Foscari University of Venice
`yetong0208@icloud.com`