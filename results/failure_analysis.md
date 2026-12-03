# Failure Analysis: When Do Search Methods Miss the Right Paper?

A comparison of three ways to search scientific papers (keyword search, meaning-based search, and a mix of both) on the SciFact benchmark, focusing on the cases where they fail.

## Summary

- **Task:** given a scientific claim, find the research paper that supports or contradicts it. Example claim: *"Silencing of Bcl2 is important for the maintenance and progression of tumors."* Tested on 300 claims from SciFact, part of the BEIR benchmark.
- **What counts as a failure:** the correct paper does not appear in the top 10 results.
- **Failure counts:** keyword search (BM25) fails on 43 of 300 claims, meaning-based search (dense retrieval) on 62, and the hybrid on 44.
- **Main finding:** BM25 and dense retrieval mostly fail on *different* claims. Only 33 claims defeat both, so each method rescues cases the other cannot.
- **Why they fail:** reading 12 sampled failures revealed six patterns, including different wording, spelling variants and rare technical names (Section 3).

## 1. Key terms

| Term | Meaning in plain language |
|---|---|
| **Claim (query)** | A one-sentence scientific statement used as the search input. |
| **BM25** | Classic keyword search. It ranks papers by how many of the claim's words they contain, giving extra weight to rare words. Think of "Ctrl+F" across a whole library. |
| **Dense retrieval** | Meaning-based search. It converts the claim and each paper into numbers that capture meaning, then finds the closest matches. It can link texts that use different words for the same idea. |
| **Hybrid** | A weighted combination of the BM25 and dense scores. |
| **Rank** | The position of the correct paper in the results. Rank 1 is the top result. |
| **Failure** | The correct paper is not in the top 10 results. |

```mermaid
flowchart LR
    Q["Scientific claim"] --> B["BM25<br/>matches keywords"]
    Q --> D["Dense retrieval<br/>matches meaning"]
    Q --> H["Hybrid<br/>combines both"]
    B --> R["Each method ranks<br/>all papers"]
    D --> R
    H --> R
    R --> C{"Is the correct paper<br/>in the top 10?"}
    C -->|Yes| S["Success"]
    C -->|No| F["Failure"]
```

## 2. Overall results

How many of the 300 claims each method failed on:

```
BM25     ██████████████████████ 43  (14%)
Dense    ███████████████████████████████ 62  (21%)
Hybrid   ██████████████████████ 44  (15%)
```

How the two basic methods overlap:

| | Dense succeeds | Dense fails |
|---|---|---|
| **BM25 succeeds** | 228 | 29 |
| **BM25 fails** | 10 | 33 |

```mermaid
pie showData title What happened to the 300 claims
    "Both succeed" : 228
    "Only dense fails (BM25 rescues)" : 29
    "Only BM25 fails (dense rescues)" : 10
    "Both fail" : 33
```

**How to read this:**
- 29 claims were missed by dense retrieval but found by BM25. 10 were missed by BM25 but found by dense retrieval.
- 33 claims were missed by both. These are the hardest cases.
- The hybrid still fails on 44 claims, about the same as BM25 alone (43). Mixing the scores does not recover the hardest cases. If it helps, it does so mostly by ordering results better.

## 3. Six types of failure

To understand the failures, I read 12 examples (4 from each group: both fail, only BM25 fails, only dense fails) and sorted them by hand.

| Type | Plain meaning | Who struggles | Queries |
|---|---|---|---|
| 1. Different wording | Claim and paper describe the same idea with different words | BM25 | 1, 1191 |
| 2. Spelling and naming variants | The same name is written in different ways, or the claim has a typo | BM25 | 1088, 1221 |
| 3. Rare exact names | Gene or protein names such as CTCF, H2A.Z, MDA5 | Dense | 1024, 1041, 1179, 1180 |
| 4. Negation | The claim says something is *not* the case | Both | 1110 |
| 5. Right topic, wrong paper | Results are on the same subject, but not the paper with the evidence | Both | 1049, 1199 |
| 6. Detail not in the abstract | The correct paper is a general review that never states the specific detail | Both | 1175 |

### Type 1: Different wording (BM25 fails)
The claim and the paper use different words for the same idea, so keyword matching finds nothing in common.
- **Query 1:** *"0-dimensional biomaterials show inductive properties."* The correct paper is about nanotechnologies for manipulating stem cells. BM25 did not find it; dense retrieval ranked it 5th.
- **Query 1191:** *"The amount of publicly available DNA data doubles every 10 years."* The correct paper describes the EMBL nucleotide sequence database. BM25 did not find it; dense retrieval ranked it 2nd.

### Type 2: Spelling and naming variants (BM25 fails)
Keyword search needs the same word pieces on both sides.
- **Query 1088:** the claim writes "Bcl2", the paper writes "BCL-2". BM25 ranked the paper 59th; dense retrieval ranked it 1st.
- **Query 1221:** the claim contains a typo ("matasteses" instead of "metastases"). BM25 ranked the paper 79th; dense retrieval ranked it 8th.

### Type 3: Rare exact names (dense retrieval fails)
Names like CTCF, H2A.Z and MDA5 are very specific labels. BM25 treats them as strong clues. Dense retrieval tends to treat them as "something about genes" and returns papers on related but different topics.
- **Query 1024 (CTCF):** BM25 ranked the correct paper 1st; dense retrieval ranked it 41st.
- **Queries 1179 and 1180 (MDA5):** BM25 ranked the correct paper 10th and 5th. Dense retrieval did not find it for 1179 and ranked it 23rd for 1180, returning papers on other RNA topics instead.
- **Query 1041 (H2A.Z):** a near miss. BM25 ranked the paper 4th, dense retrieval 11th, just outside the top 10.

### Type 4: Negation (both fail)
**Query 1110:** *"Suboptimal nutrition is not predictive of chronic disease."* Neither method found the correct paper (a large global risk-assessment study). BM25 returned a paper on cancer screening, and dense retrieval one on lipid metabolism. The word "not" may be part of the problem, but this is a single example, so it is a hypothesis rather than a conclusion.

### Type 5: Right topic, wrong paper (both fail)
Both methods return papers on the right subject, but not the specific paper that contains the evidence.
- **Query 1049:** the claim is about ribosomopathies. Both methods ranked a paper titled "Growth control and ribosomopathies" first, which is on topic but not the correct one. Dense retrieval placed the correct paper 21st; BM25 did not find it.
- **Query 1199:** the claim is about colchicine. Both methods ranked a paper on statins first, and neither found the correct paper.

### Type 6: Detail not in the abstract (both fail)
**Query 1175:** *"The PPR MDA5 has two N-terminal CARD domains."* The correct paper is a general review of RIG-I-like receptors, and its abstract does not state this detail. BM25 ranked it 73rd; dense retrieval did not find it. The same review is the correct answer for queries 1179 and 1180, and dense retrieval misses it all three times.

## 4. All 12 examples

✅ = correct paper in the top 10, ❌ = not in the top 10.

| Query | Claim | BM25 rank | Dense rank | Type |
|---|---|---|---|---|
| 1049 | Ribosomopathies have a low degree of cell and tissue specific pathology | not found ❌ | 21 ❌ | Right topic, wrong paper |
| 1110 | Suboptimal nutrition is not predictive of chronic disease | not found ❌ | not found ❌ | Negation |
| 1175 | The PPR MDA5 has two N-terminal CARD domains | 73 ❌ | not found ❌ | Detail not in abstract |
| 1199 | The benefits of colchicine were achieved with effective widespread use of secondary prevention strategies such as high-dose statins | not found ❌ | not found ❌ | Right topic, wrong paper |
| 1 | 0-dimensional biomaterials show inductive properties | not found ❌ | 5 ✅ | Different wording |
| 1088 | Silencing of Bcl2 is important for the maintenance and progression of tumors | 59 ❌ | 1 ✅ | Spelling and naming |
| 1191 | The amount of publicly available DNA data doubles every 10 years | not found ❌ | 2 ✅ | Different wording |
| 1221 | The genomic aberrations found in matasteses [sic] are very similar to those found in the primary tumor | 79 ❌ | 8 ✅ | Spelling and naming |
| 1024 | Recurrent mutations occur frequently within CTCF anchor sites adjacent to oncogenes | 1 ✅ | 41 ❌ | Rare exact names |
| 1041 | Replacement of histone H2A with H2A.Z slows gene activation in yeasts by stabilizing +1 nucleosomes | 4 ✅ | 11 ❌ | Rare exact names |
| 1179 | The PRR MDA5 has a central DExD/H RNA helices domain | 10 ✅ | not found ❌ | Rare exact names |
| 1180 | The PRR MDA5 is a sensor of RNA virus infection | 5 ✅ | 23 ❌ | Rare exact names |

## 5. Key takeaways

1. **The two methods complement each other.** Of the 72 claims that at least one method missed, only 33 were missed by both.
2. **Exact technical terms matter on scientific claims.** BM25 fails less often than dense retrieval here (43 vs 62), and it rescues 29 claims that dense retrieval misses, mostly those built around specific gene and protein names.
3. **Meaning-based search helps when wording differs.** Dense retrieval rescues 10 claims that BM25 misses, where the claim and the paper use different words or spellings.
4. **The hardest cases are hard for a reason.** Some papers are only a loose match to the claim (general reviews, negated claims), and the same review defeated dense retrieval on three separate claims.

## 6. Limitations

- The six failure types come from 12 examples, not from all 72 failing claims, so the groups are illustrations rather than measured proportions.
- I assigned the types by hand, so another reader might sort some cases differently. Query 1088, for example, involves both spelling and meaning.
- Results are from one benchmark and one set of settings.
- The top-10 cutoff makes some failures near misses (query 1041 has the correct paper at rank 11).

## 7. Future work

- **Biomedical-aware tokenizer:** keep gene names such as "BCL-2" and "H2A.Z" intact and treat "Bcl2" and "BCL-2" as the same term.
- **Cross-encoder reranker:** a second, slower model that re-reads the top results together with the claim and reorders them. It can fix poor ordering, but it cannot recover a paper that was never retrieved.
- **Spelling correction** for typos in claims.
- **Label all 72 failing claims** to measure how common each failure type really is.
