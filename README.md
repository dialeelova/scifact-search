# SciFact Search

A search engine built from scratch in Python. It finds the scientific paper that supports or contradicts a claim, and it is tested against human-labelled answers.

**Key result:** BM25 written from scratch (nDCG@10 = 0.695) beats a TF-IDF baseline (0.650) and a small neural model (0.645). Combining BM25 with the neural model gives the best score (**0.729**), because the two make different mistakes.

## Results

Tested on 300 claims from [BEIR SciFact](https://github.com/beir-cellar/beir), searching 5,183 paper abstracts. Higher is better.

| Method | nDCG@10 | MRR | Recall@100 | Speed (ms/query) |
|---|---|---|---|---|
| TF-IDF (baseline) | 0.650 | 0.605 | 0.935 | 2.5 |
| BM25 (from scratch) | 0.695 | 0.657 | 0.931 | 2.1 |
| Dense (MiniLM neural model) | 0.645 | 0.605 | 0.925 | 14.0 |
| Hybrid (rank fusion) | 0.717 | 0.685 | 0.955 | 15.8 |
| Hybrid (score mix, 50/50) | **0.729** | **0.698** | **0.955** | 15.9 |

**What the metrics mean**
- **nDCG@10:** how high the correct papers appear in the top 10 results (1.0 is perfect).
- **MRR:** how early the first correct paper appears (1.0 means always first).
- **Recall@100:** the share of correct papers found anywhere in the top 100.

The 50/50 mix was a fixed choice and was not tuned. Raw numbers: [`results/metrics.json`](results/metrics.json).

## How it works

```mermaid
flowchart LR
  A[Claim] --> B[BM25: matches words]
  A --> C[MiniLM: matches meaning]
  B --> D[Combine both rankings]
  C --> D
  D --> E[Top 10 papers]
```

1. **Tokenizer:** lowercases text, removes common words, and reduces words to their stem ("running" -> "run").
2. **Inverted index:** maps each word to the papers that contain it, like the index at the back of a book. It is saved to disk and builds in about 1 second.
3. **BM25:** scores papers higher when they contain rare query words, and it does not favour long papers.
4. **Dense retriever:** a small neural model (all-MiniLM-L6-v2) turns text into numbers, so papers with similar meaning match even with different words.
5. **Hybrid:** merges the BM25 and dense results, either by rank (Reciprocal Rank Fusion) or by a 50/50 score mix.

## Findings

- **BM25 beats the neural model** on this dataset. Scientific claims are full of exact names (genes, proteins, drugs), and exact word matching handles those well.
- **Mixing both works best.** BM25 returns nothing useful for 43 of 300 claims and the neural model for 62, but only 33 fail on both, so each method covers the other's gaps.
- **Tuning did not help.** BM25's two settings (k1 and b) were tuned on 100 claims and tested on the other 200. The tuned values did not beat the defaults, so the defaults were kept.
- **The implementation is correct.** It returns the same top result as the `rank_bm25` library on 48 of 50 claims.

## Where it fails (real examples)

| Claim | What happened |
|---|---|
| "0-dimensional biomaterials show inductive properties." | BM25 missed it: the correct paper says "nanotechnologies" and never uses these words. The neural model ranked it 5th. |
| "Recurrent mutations occur frequently within CTCF anchor sites adjacent to oncogenes." | BM25 ranked the correct paper 1st thanks to the exact term "CTCF". The neural model ranked it 41st. |
| "Suboptimal nutrition is not predictive of chronic disease." | Both failed: neither understands negation. |

Full analysis with more examples: [`results/failure_analysis.md`](results/failure_analysis.md).

## Run it

```bash
git clone https://github.com/dialeelova/scifact-search.git
cd scifact-search
python -m venv .venv
.venv\Scripts\activate        # Mac/Linux: source .venv/bin/activate
pip install -r requirements.txt
python scripts/download_data.py
python src/compare_all.py     # prints the results table
python -m pytest -q           # runs the 6 tests
```

The first run takes about 5 minutes because the neural model must read all documents once. The result is saved, so later runs are fast. A fresh clone was tested and reproduces the table above.

## Project structure

```
src/tokenizer.py     text cleaning and stemming
src/index.py         inverted index with save/load
src/bm25.py          BM25 ranking
src/baseline.py      TF-IDF baseline
src/dense.py         MiniLM dense retriever
src/hybrid.py        rank fusion and score mix
src/evaluate.py      nDCG@10, MRR, Recall@100, P@10
src/compare_all.py   runs every method, writes results/
src/tune.py          k1/b tuning on held-out claims
src/check.py         cross-check against rank_bm25
src/failures.py      failure analysis
tests/               unit tests
```

## What this project shows

- Building a core data system (an inverted index) without a search library
- Honest evaluation: baselines, held-out tuning, a correctness check, and a failure analysis
- Comparing classical and neural methods and explaining why a hybrid wins
- Reproducible work: tests, pinned dataset, and a verified clean install

## Limits and next steps

- Only one dataset, so results may differ elsewhere.
- Failure categories come from 12 hand-read examples, not all failing claims.
- Next: a tokenizer for gene names (`Bcl2` vs `BCL-2`), a cross-encoder reranker, and tuning the hybrid weight.
