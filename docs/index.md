---
layout: default
title: "When Do Annotators Disagree About Emotion?"
---

# When Do Annotators Disagree About Emotion?

**Team:** Jingyi Lu, Xintian Li, Kexin Mao, Xinxue Gao

We study how comment length and emotion labels relate to differences in human judgments in GoEmotions. Our preliminary analysis finds that positive–negative conflict increases across four length groups, from 2.8% to 6.4%, among comments with exactly three distinct raters. These results describe an association, not a causal effect.

## Research question and motivation

**Research question:** What features of a Reddit comment, particularly length and emotion category, are associated with disagreement among human emotion annotators?

Emotion labels are human judgments used to study online communication. Small differences in label choices may have different implications from opposing positive and negative interpretations. We distinguish full-label disagreement, additional annotation, and positive–negative conflict to understand these differences.

## Data

- **Source:** GoEmotions, introduced by Demszky et al. (2020). Our notebook reads the three publicly available [raw annotation files](https://github.com/google-research/google-research/tree/master/goemotions). The dataset is also available on [Hugging Face](https://huggingface.co/datasets/google-research-datasets/go_emotions).
- **Unit of analysis:** One comment, grouped by comment ID. Each raw row represents one rater's annotation of one comment.
- **Coverage:** The public raw files contain 211,225 annotation rows and 58,011 unique comment IDs. The dataset contains English Reddit comments and 27 emotion labels plus neutral. Our preliminary conflict analysis uses 37,335 comments with exactly three distinct rater IDs.
- **Access and ethics:** The data are publicly accessible, but comments can contain sensitive content and may be searchable. We report aggregate results and avoid publishing usernames or identifiable excerpts. The dataset was filtered and balanced during construction and does not represent all Reddit comments or populations.

For this preliminary analysis, rater counts are calculated from the original annotation records. Comments with unclear annotations remain in the denominator; we separately report comments with at least one such annotation. This is a description of the current notebook, not an exclusion of unclear rows.

## Methods

**Current method: descriptive comparison of positive–negative conflict rates across comment-length groups.**

1. Read and combine the three raw CSV files.
2. Group records by comment ID and count distinct rater IDs. Retain comments with exactly three distinct raters.
3. Count words by splitting the trimmed comment text on whitespace. Group lengths into 1–7, 8–12, 13–18, and 19+ words.
4. Use the authors' emotion-to-sentiment mapping to identify positive and negative labels in each annotation. A positive-side annotation has at least one positive label and no negative labels; a negative-side annotation has at least one negative label and no positive labels. Ambiguous and neutral labels do not disqualify either side in the current implementation. An annotation containing both positive and negative labels qualifies as neither side.
5. Mark a comment as a conflict if it has at least one annotation on each side. Divide conflict comments by all included comments in each length group.

**Notebook:** `notebooks/direction_conflict.ipynb` in the project repository.

**Planned comparisons:** Full-label disagreement means that raters do not all select identical label sets. Additional annotation compares comments with five versus three raters. Full-label disagreement and conflict will be assessed separately within each rater-count group. Five-rater status reflects the dataset's annotation process and is not a randomized treatment.

**Pending validation:** Check duplicate comment–rater pairs, manually review conflict cases, and repeat the length comparison after excluding comments with any unclear annotation. Sample selection will use original rater counts.

## Findings

### Finding 1: Positive–negative conflict increases across length groups

The following results are saved in the preliminary notebook.

| Comment length | Comments | Conflict comments | Conflict rate | Comments with an unclear annotation |
| --- | ---: | ---: | ---: | ---: |
| 1–7 words | 10,364 | 295 | 2.8% | 372 |
| 8–12 words | 9,202 | 460 | 5.0% | 169 |
| 13–18 words | 9,513 | 538 | 5.7% | 163 |
| 19+ words | 8,256 | 527 | 6.4% | 141 |

All groups contain comments with exactly three distinct raters. Using rounded percentages, the longest group has a conflict rate about 3.6 percentage points higher than the shortest group. The unclear column counts comments, not individual annotation rows; these comments are included in the totals.

### Finding 2: Comparison with other disagreement measures — pending

The team will compare the length pattern with full-label disagreement and additional-annotation rates. Results and matching analysis details will be added after the relevant notebooks have been checked.

## Interpretation and limitations

- **Strongest claim supported:** In the current three-rater sample, the measured conflict rate increases across the four comment-length groups.
- **Claim not supported:** These results do not show that length causes disagreement, that any rater is wrong, or that the labels reveal the writer's true emotional state.
- **Important limitations:** The measure misses disagreements within the same sentiment direction. It also excludes mixed positive–negative annotations from either side. Unclear annotations remain in the current denominator. Three-rater comments are a selected subset because the original annotation process added raters following particular disagreement conditions. The observed pattern may also reflect topic, emotion composition, or other factors.
- **Social-science implications:** Label-set differences and opposing sentiment judgments capture different aspects of measurement reliability. Distinguishing them helps researchers describe what an emotion label does and does not establish.

**Current validation concern:** We have identified disagreement patterns, but have not yet established whether individual conflicts reflect sarcasm, ambiguity, or annotation mistakes. The impact of unclear annotations also remains to be checked.

**Next actions and owners:** Xinxue will review conflict cases and check sensitivity to unclear annotations; Xintian will extend the full-label disagreement analysis; Kexin will analyze additional annotation; Jingyi will check data quality. All members will provide their methods and findings for the website and review one another's work.

## Reproducibility

- **Repository:** [211A-Team-Project](https://github.com/bellalu1109-beep/211A-Team-Project)
- **Environment:** The repository template specifies `uv sync --frozen`. The conflict notebook imports `pandas` and `duckdb`; confirm they are included in the project environment.
- **Run order:** Open `notebooks/direction_conflict.ipynb` and run its cells from top to bottom. The first data cell downloads the three raw CSV files. The main SQL query produces the four-row results table above. Later cells sample conflict examples; that sample uses unseeded random selection and may change on rerun.
- **Data access:** The notebook includes the public Google-hosted CSV URLs. An internet connection is needed to download them. No private data are required.

The results table above was checked against the notebook's saved output. A clean end-to-end rerun and environment verification remain to be documented before the final report.

## References

- Demszky, D., Movshovitz-Attias, D., Ko, J., Cowen, A., Nemade, G., & Ravi, S. (2020). [GoEmotions: A Dataset of Fine-Grained Emotions](https://aclanthology.org/2020.acl-main.372/). Proceedings of ACL, 4040–4054.
- [GoEmotions data, documentation, and sentiment mapping](https://github.com/google-research/google-research/tree/master/goemotions).
- [GoEmotions on Hugging Face](https://huggingface.co/datasets/google-research-datasets/go_emotions).
- Analysis software: [pandas](https://pandas.pydata.org/) and [DuckDB](https://duckdb.org/).
