# Large-Scale Multilingual Business Entity Resolution

End-to-end, memory-bounded entity resolution pipeline linking business records across multiple sources (US, India, and France) using multilingual Unicode normalization, 7-channel inverted-index blocking, and a 2-round LightGBM ranking model with target-exclusivity post-processing.

## Pipeline Structure

```text
large-scale-entity-resolution/
├── README.md
├── requirements.txt
├── .gitignore
└── notebooks/
    ├── 01_eda_normalization.ipynb      # EDA, French/accent normalization, canonical keys
    ├── 02_blocking.ipynb               # 7-channel inverted-index blocking (streaming Parquet)
    └── 03_model_and_ranking.ipynb      # 29 features, 2-round LightGBM, target exclusivity
```

1. **EDA & Multilingual Normalization (`01_eda_normalization.ipynb`)**
   * Audits missing values, match cardinality (5.58% singletons, max 11 matches), and confirms zero cross-country leakage across 7.64M true pairs.
   * Normalizes business names and addresses across US, India, and France (`.fr`, French legal forms like `sarl`/`sas`/`sasu`, `rue` → `st`, `blvd`/`boulevard`, `cedex`).
   * Uses `unidecode` to generate accent-folded/transliterated `canon_name` and `canon_addr`, plus an order-invariant `compact_name` key.

2. **7-Channel Candidate Generation (`02_blocking.ipynb`)**
   * Memory-bounded inverted-index blocking across 7 channels: `exact_name`, `rare_single`, `token_pair`, `canon_name`, `compact_name`, `address_digit`, and `num_street`.
   * Streams candidates in chunks of 50,000 queries directly to partitioned Parquet files.
   * **Train results:** **88.51%** full-set recall (`6,760,732 / 7,638,365` true links) and **72.52%** full-set query coverage across 2.21M queries and 10.32M candidates.

3. **Feature Engineering, Ranking & Post-Processing (`03_model_and_ranking.ipynb`)**
   * Compacts raw blocking outputs into `int32`/`int8` representations with a 400-candidate-per-query cap.
   * Builds **29 pairwise features**: 7-bit channel provenance flags, Jaro-Winkler / Levenshtein / token Jaccard / RapidFuzz `token_sort_ratio` & `token_set_ratio`, canonical Jaro-Winkler, digit/address similarity, house-number mismatch, first-token conflict, and cross-field interactions.
   * Trains a **2-round LightGBM** classifier: Round 1 on sampled hard/easy negatives (4.6M positives, 46.0M negatives) followed by Round 2 hard-negative mining (20.7M false positives mined streaming).
   * Applies calibrated threshold selection (**0.9734** global threshold) and global **target-exclusivity** (winner-take-all per candidate entity, dropping 72,365 conflicting matches on test).

## Results

| Metric | Value |
|---|---|
| Blocking Recall (Train, 7-channel) | **88.51%** |
| Blocking Query Coverage (Train) | **72.52%** |
| Dev Macro F0.5 (331,023 queries) | **0.6188** |
| Holdout Macro F0.5 (331,023 queries) | **0.6186** |
| Official Test Score | **0.582983** |

## Setup

```bash
pip install -r requirements.txt
```

Run the notebooks sequentially (`01` → `02` → `03`). Raw TSV datasets and generated Parquet/TSV artifacts are excluded via `.gitignore`.

## Design Notes

| EDA & Blocking (v1) | Feature Engineering & LightGBM | v2 Upgrades (French + 7-Channel) |
|---|---|---|
| ![Image 1](assets/image1.jpeg) | ![Image 2](assets/image2.jpeg) | ![Image 3](assets/image3.jpeg) |

## Authors
* **Abdullah Zaidi** — ZHCET, Aligarh Muslim University
* **Mohd Arslaan Azam** — ZHCET, Aligarh Muslim University