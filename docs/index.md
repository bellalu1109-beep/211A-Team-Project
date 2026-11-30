---
layout: default
title: "When Do Annotators Disagree About Emotion?"
---

# When Do Annotators Disagree About Emotion?

**Team:** Jingyi Lu, Xintian Li, Kexin Mao, and Xinxue Gao

We studied how comment length and consensus emotion category relate to disagreement in GoEmotions, a dataset of English Reddit comments. Longer comments showed more disagreement across three measures, and negative comments showed more disagreement than positive comments. The length pattern persisted when we excluded comments marked very unclear in two sensitivity checks.

[Research question](#research-question-and-motivation) · [Data](#data) · [Methods](#methods) · [Findings](#findings) · [Interpretation and limitations](#interpretation-and-limitations) · [Reproducibility](#reproducibility)

## Research question and motivation

**Research question:** How are comment length and emotion category associated with disagreement among people labeling emotion in Reddit comments?

Researchers use emotion labels to study how people communicate online. A consensus label can hide differences in how readers interpret the same comment. Two readers might choose different positive emotions, such as joy and gratitude, or they might interpret the same comment in opposite emotional directions. These two kinds of disagreement have different implications for how researchers use emotion labels.

## Data

- **Source:** GoEmotions contains English Reddit comments posted between 2005 and 2019. Annotators could select multiple labels from 27 emotions plus neutral. The raw release contains 211,225 individual annotations for 58,011 comments. We use individual annotations to measure disagreement and labels in the simplified release to assign consensus emotion categories. [GoEmotions dataset](https://huggingface.co/datasets/google-research-datasets/go_emotions)
- **Unit of analysis:** One Reddit comment. Each raw row represents one annotator’s judgment, and each row in `data/comments_master.csv` represents one comment.
- **Coverage:** We retain 55,245 comments with exactly three annotators (37,335) or five annotators (17,910). We exclude 2,766 comments with one, two, or four annotators. Comments in our analytic sample contain 1–33 words.
- **Access and ethics:** The dataset is publicly available. The raw release includes Reddit usernames, and verbatim comments can be searchable. On this page, we report aggregate results and paraphrase the example.

We found no duplicate annotator–comment records or missing comment text. Annotators marked 3,411 individual ratings (1.6%) as very unclear. All annotators marked only two comments unclear. We also found 400 comments with exactly three annotators and no consensus label, despite the documented procedure for assigning additional annotators. We retain these comments.

## Methods

The documented annotation process began with three annotators. If no two agreed on any emotion label, two additional annotators were assigned. We use the number of recorded annotations to identify which comments received additional ratings.

| Measure | What counts | Comments included |
|---|---|---|
| **Strict disagreement** | At least two annotators chose different sets of labels. | Exactly three annotators |
| **Escalation** | The comment received five annotations. | Exactly three or five annotators |
| **Positive–negative conflict** | One annotator selected at least one positive label and no negative labels, while another selected at least one negative label and no positive labels. | Exactly three annotators |

We focus on three-annotator comments for the two direct measures because five-annotator comments were selected for additional annotation. We compare four length groups (1–7, 8–12, 13–18, and 19–33 words). For the sensitivity checks, we exclude a whole comment when any of its annotators marked it very unclear, then recalculate the rates within each length group. The notebooks and run order are listed under [Reproducibility](#reproducibility).

## Findings

### Finding 1: Negative comments show more disagreement than positive comments

We group comments by their consensus labels using the dataset authors’ sentiment mapping. Comments with both positive and negative consensus labels are classified as mixed. Comments without a consensus label are shown separately.

| Consensus category | Comments | Escalation | Strict disagreement (three annotators) | Positive–negative conflict (three annotators) |
|---|---:|---:|---:|---:|
| Positive | 20,180 | 26.6% | 81.7% | 5.8% |
| Neutral | 15,357 | 23.6% | 72.2% | 0.0% |
| Negative | 10,808 | 39.4% | 90.1% | 10.2% |
| Ambiguous | 4,995 | 34.6% | 86.1% | 3.7% |
| Mixed | 1,006 | 42.8% | 97.7% | 16.0% |
| No consensus | 2,899 | 86.2% | 99.8% | 20.0% |

![Disagreement by consensus emotion category](emotion_category_disagreement.png)

Negative comments showed more disagreement than positive comments on all three measures. Among comments with three or five annotators, **39.4%** of negative comments received five ratings, compared with **26.6%** of positive comments. Among three-annotator comments, **10.2%** of negative comments showed positive–negative conflict, compared with **5.8%** of positive comments.

Consensus categories depend on the same ratings used to measure disagreement. This helps explain the high rates in the mixed and no-consensus groups. Negative comments averaged 13.3 words, compared with 12.5 for positive comments. The category comparison is unadjusted for length.

### Finding 2: Strict disagreement is more common in longer comments

| Comment length | Comments with three annotators | Strict disagreement |
|---|---:|---:|
| 1–7 words | 10,364 | 71.1% |
| 8–12 words | 9,202 | 81.3% |
| 13–18 words | 9,513 | 85.9% |
| 19–33 words | 8,256 | 87.4% |

![Strict disagreement and positive–negative conflict by comment length](length_strict_disagreement.png)

Among the **37,335 comments with exactly three annotators**, the share with different label sets rose from **71.1%** in the shortest group to **87.4%** in the longest. The figure also shows positive–negative conflict, which is much less frequent. Finding 4 returns to that measure and checks whether its length pattern holds after excluding unclear comments.

### Finding 3: Longer comments more often receive additional annotation

Across the full analytic sample, **17,910 of 55,245 comments (32.4%)** received five annotations. The escalation rate rose from **28.7%** in the shortest group to **35.0%** in the longest. The two longest groups had similar rates.

| Comment length | All comments | Five-annotator comments | Escalation rate | Rate after excluding unclear comments |
|---|---:|---:|---:|---:|
| 1–7 words | 14,532 | 4,168 | 28.7% | 26.3% |
| 8–12 words | 13,461 | 4,259 | 31.6% | 30.3% |
| 13–18 words | 14,543 | 5,030 | 34.6% | 33.0% |
| 19–33 words | 12,709 | 4,453 | 35.0% | 33.4% |

![Percentage of comments receiving five annotations by comment length](escalation_by_length.png)

After excluding 2,584 comments with at least one unclear rating, escalation rates fell in every group and still increased with length. Five-annotator comments had more opportunities to receive an unclear rating, so the filter can affect the two groups differently.

#### Exploratory text analysis

Within the 13–18-word group, we compared 5,030 escalated comments with 9,513 three-annotator comments. We used term frequency–inverse document frequency (TF-IDF), removed English stop words, and kept terms appearing in at least 30 comments, with a maximum vocabulary of 1,000 terms. We compared average weights for the resulting 519 word features.

![Words with higher average TF-IDF weights by escalation status](escalation_tfidf.png)

Words such as *bad*, *weird*, *think*, and *like* had higher average weights among escalated comments, while *thanks*, *love*, *great*, and *thank* had higher weights among three-annotator comments. Differences in topic, emotion category, or context could contribute to these exploratory patterns.

### Finding 4: Positive–negative conflict rises with length even after excluding unclear comments

Jingyi Lu’s Phase 2 analysis found that positive–negative conflict rose from **2.85%** for comments of 1–7 words to **6.38%** for comments of 19–33 words. Xinxue Gao repeated the comparison after excluding **845 comments** with at least one unclear rating. The rate still increased across all four length groups, from **2.95% to 6.44%**. Within each group, the rate changed by less than 0.11 percentage points.

![Positive–negative conflict by comment length before and after excluding unclear ratings](assets/direction_conflict_by_length.png)

In one comment, the writer expressed concern about someone’s difficulty reading and hoped they would learn. Two annotators selected sadness. The third selected caring and optimism. This counted as a positive–negative conflict and illustrates how readers can focus on different parts of a comment that conveys more than one emotion.

## Interpretation and limitations

- **Strongest claim supported:** In this sample, all three measures were higher in longer comment groups. The length pattern held after excluding unclear comments in both the escalation and positive–negative conflict analyses.
- **Claim not supported:** The comparisons cannot establish a causal effect of length. Longer and shorter comments may also differ in topic, emotion category, or linguistic complexity.
- **Important limitations:** Escalation depends on the annotation procedure, and the direct disagreement measures describe the selected three-annotator subset. GoEmotions contains curated English Reddit comments, and its annotators were based in India. The sample and annotation setting may shape how slang and sarcasm were read and limit generalization to other audiences and platforms.
- **Social-science implications:** Researchers who use consensus emotion labels can miss meaningful variation in readers’ judgments. The much lower rate of positive–negative conflict shows why it matters to distinguish differences in specific labels from opposing interpretations of emotional direction.

## Reproducibility

- **Repository:** [211A Team Project](https://github.com/bellalu1109-beep/211A-Team-Project)
- **Environment:** Run `uv sync --frozen` from the repository folder. The data-preparation notebook also imports DuckDB.
- **Run order:** Start with the data-preparation notebook if rebuilding the shared table. The three downstream notebooks use the shared table and can be run independently once it is available.
  1. [Data preparation, emotion categories, and Phase 2 direction conflict](https://github.com/bellalu1109-beep/211A-Team-Project/blob/main/notebooks/direction_conflict.ipynb)
  2. [Comment length and strict disagreement](https://github.com/bellalu1109-beep/211A-Team-Project/blob/main/notebooks/length_strict_disagreement.ipynb)
  3. [Escalation and exploratory text analysis](https://github.com/bellalu1109-beep/211A-Team-Project/blob/main/notebooks/escalation_analysis.ipynb)
  4. [Positive–negative conflict sensitivity check and case review](https://github.com/bellalu1109-beep/211A-Team-Project/blob/main/notebooks/direction_conflict_validation.ipynb)
- **Data access:** The shared table is available at `data/comments_master.csv`. The data-preparation notebook links to the three raw annotation files and the simplified release used to reconstruct the table. [GoEmotions data documentation](https://github.com/google-research/google-research/tree/master/goemotions)

## References

Demszky, D., Movshovitz-Attias, D., Ko, J., Cowen, A., Nemade, G., & Ravi, S. (2020). [GoEmotions: A Dataset of Fine-Grained Emotions](https://aclanthology.org/2020.acl-main.372/). *Proceedings of the 58th Annual Meeting of the Association for Computational Linguistics*, 4040–4054.
