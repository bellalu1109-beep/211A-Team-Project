---
layout: default
title: "When Do Annotators Disagree About Emotion?"
---

# When Do Annotators Disagree About Emotion?

**Team:** Jingyi Lu, Xintian Li, Kexin Mao, and Xinxue Gao

We study how comment length and emotion category are associated with disagreement among annotators labeling Reddit comments in GoEmotions. Longer comments show higher disagreement across three measures, and comments with negative consensus labels show more disagreement than those with positive consensus labels.

[Research question](#research-question-and-motivation) · [Data](#data) · [Methods](#methods) · [Findings](#findings) · [Interpretation and limitations](#interpretation-and-limitations) · [Reproducibility](#reproducibility)

## Research question and motivation

**Research question:** How are comment length and emotion category associated with disagreement among human annotators labeling emotions in Reddit comments?

Researchers use emotion labels to study how people communicate online. A single consensus label can obscure differences in how readers interpret the same comment. We examine when annotators choose different emotion labels, when they read a comment in opposite emotional directions, and when the dataset records additional annotation.

## Data

We use **GoEmotions** (Demszky et al., 2020), a dataset of 58,011 English Reddit comments (2005–2019) labeled by crowd raters for 27 emotions plus neutral. Raters could select multiple emotions per comment.

The dataset comes in two versions:

- **Raw**: one row per rater per comment (211,225 annotations). This keeps each rater's individual choices, so we use it to measure disagreement.
- **Simplified**: one row per comment, keeping only emotions selected by at least two raters. We use these consensus labels only to assign each comment an emotion category.

**Annotation process.** Each comment was first labeled by three raters. If no two of them agreed on any emotion, two more raters were added. Escalation therefore marks disagreement among the first three raters, not necessarily final disagreement, so we treat it as a proxy for initial annotation difficulty and analyze 3-rater and 5-rater comments separately rather than pooling them.

**Sample.** We keep comments with 3 raters (37,335) or 5 raters (17,910), for 55,245 comments. We exclude 2,766 comments (4.8%) with 1, 2, or 4 raters, which the documentation does not explain.

**Data-quality checks.**

- No duplicate rater–comment rows and no missing text.
- 3,411 annotations (1.6%) were marked "very unclear," matching the rate reported in the original paper. Only 2 comments were marked unclear by every rater.
- Comment length ranges from 1 to 33 words, because the authors filtered out long comments.
- 400 three-rater comments have no consensus label yet were not escalated to five raters, which does not match the documented procedure. We keep them but flag this as an unexplained inconsistency.

**Limitations and ethics.** The authors filtered out offensive content and balanced comments across subreddits, so results describe this sample rather than Reddit as a whole. All raters were based in India, while most comments come from U.S.-centric communities, which may affect how sarcasm and slang were read. The raw data includes Reddit usernames; our derived tables keep only comment IDs and text.

## Methods

The unit of analysis is one comment. We group comments by word count and by consensus emotion category, then calculate the share of comments that meet each definition below.

| Measure | What counts | Sample used to calculate the rate |
|---|---|---|
| Strict disagreement | At least two raters chose different sets of emotion labels. | Comments with exactly three raters |
| Direction conflict | One rater selected at least one positive label and no negative labels, while another selected at least one negative label and no positive labels. | Comments with exactly three raters |
| Escalation | The comment received five ratings because the first three raters agreed on no emotion. We treat this as a proxy for initial annotation difficulty. | Comments with exactly three or five raters |

In the sensitivity checks, we exclude the entire comment if any rater marked it very unclear and recalculate the rate within each length group. The exploratory text analysis compares average TF-IDF weights by escalation status within one length group. The analysis notebooks are linked under [Reproducibility](#reproducibility).

## Findings

### Finding 1: Disagreement by emotion category

We assign each comment a category from its consensus labels using the authors' sentiment mapping: positive, negative, ambiguous, or neutral. Comments whose consensus includes both positive and negative emotions are labeled *mixed*; comments with no consensus label are labeled *no consensus*.

| Category | Comments | Escalated to 5 raters | Strict disagreement (3 raters) | Direction conflict (3 raters) |
|---|---|---|---|---|
| Positive | 20,180 | 26.6% | 81.7% | 5.8% |
| Neutral | 15,357 | 23.6% | 72.2% | 0.0% |
| Negative | 10,808 | 39.4% | 90.1% | 10.2% |
| Ambiguous | 4,995 | 34.6% | 86.1% | 3.7% |
| Mixed | 1,006 | 42.8% | 97.7% | 16.0% |
| No consensus | 2,899 | 86.2% | 99.8% | 20.0% |

![Disagreement by consensus emotion category](emotion_category_disagreement.png)

*Direction conflict is 0 for neutral comments by construction: at least two of three raters chose only neutral.*

**Negative comments are the hardest to agree on.** On all three measures, negative comments show more disagreement than positive ones: 39.4% were escalated to five raters (vs. 26.6% for positive), and 10.2% of three-rater negative comments had one rater read them as positive and another as negative (vs. 5.8%).

**Caveats.** The categories come from consensus labels, which depend on agreement themselves, so the mixed and no-consensus rows are high partly by definition; the main comparison is among the four other categories. Negative comments averaged 13.3 words, compared with 12.5 for positive comments. This comparison did not adjust for comment length.

### Finding 2: Disagreement by comment length

We compare comments of different lengths using the team's four word-count groups: 1–7, 8–12, 13–18, and 19+ words. For this comparison, we use only the 37,335 comments labeled by exactly three raters. We do not pool in five-rater comments, because those comments were selected for additional annotation after initial disagreement.

| Comment length | Comments | Strict disagreement | Direction conflict |
|---|---:|---:|---:|
| 1–7 words | 10,364 | 71.1% | 2.8% |
| 8–12 words | 9,202 | 81.3% | 5.0% |
| 13–18 words | 9,513 | 85.9% | 5.7% |
| 19+ words | 8,256 | 87.4% | 6.4% |

![Strict disagreement and direction conflict by comment length](length_strict_disagreement.png)

**Longer comments are associated with more annotator disagreement.** Strict disagreement rises from 71.1% in the shortest group to 87.4% in the longest group, a difference of 16.3 percentage points. Direction conflict also rises, from 2.8% to 6.4%, a difference of 3.6 percentage points. These measures capture different outcomes: raters can choose different emotion labels without disagreeing about whether a comment is positive or negative.

**Caveats.** These are descriptive comparisons, not evidence that length causes disagreement. Longer comments may also differ in topic, emotion category, or linguistic complexity. Because the dataset excludes long comments, our longest group contains comments of 19–33 words; the pattern may not extend to longer Reddit comments.

### Finding 3: Escalation by comment length

To examine whether the relationship between comment length and annotation difficulty holds under a different measure, we use escalation to five raters as an alternative indicator. Unlike the previous analysis, we include both three-rater and five-rater comments, for a total of 55,245 comments. Overall, 17,910 comments (32.4%) were escalated.

| Comment length | Comments | Escalated comments | Escalation rate |
|---|---:|---:|---:|
| 1–7 words | 14,532 | 4,168 | 28.7% |
| 8–12 words | 13,461 | 4,259 | 31.6% |
| 13–18 words | 14,543 | 5,030 | 34.6% |
| 19+ words | 12,709 | 4,453 | 35.0% |

![Escalation rate by comment length](escalation_by_length.png)

**Longer comments are more likely to require additional annotation.** The escalation rate increases from 28.7% in the shortest group to 35.0% in the longest group, a difference of 6.3 percentage points. However, the increase levels off after 13 words (34.6% vs. 35.0%), so the association with length appears weaker among longer comments.

**Robustness across measures.** This pattern is consistent with our findings for strict disagreement and direction conflict. Although the three measures capture different aspects of annotation difficulty, all show a positive relationship with comment length. Because all three come from the same annotation process, we read this as consistency across measures rather than independent validation.

#### Sensitivity check: Excluding unclear comments

To examine whether the relationship between comment length and escalation is driven by comments explicitly marked as unclear, we repeat the analysis after excluding comments with at least one unclear annotation. This removes 2,584 comments (4.7%) and leaves 52,661 comments.

| Comment length | Full sample | Excluding unclear |
|---|---:|---:|
| 1–7 words | 28.7% | 26.3% |
| 8–12 words | 31.6% | 30.3% |
| 13–18 words | 34.6% | 33.0% |
| 19+ words | 35.0% | 33.4% |

![Escalation rates with and without unclear comments](escalation_sensitivity.png)

**The relationship between comment length and escalation remains consistent after excluding unclear comments.** Although escalation rates decrease across all four length groups, longer comments remain more likely to receive additional annotation. The gap between the shortest and longest groups increases slightly, from 6.36 to 7.09 percentage points.

**Caveats.** Five-rater comments have more opportunities to receive an unclear annotation. This sensitivity check suggests that the observed length pattern is not solely driven by explicitly unclear comments, but it does not establish causality or provide independent validation.

#### Exploratory text analysis

To explore whether annotation difficulty is also associated with word choice, we compare escalated and non-escalated comments within the same length group (13–18 words). This group contains 14,543 comments, including 5,030 escalated and 9,513 non-escalated comments.

We use term frequency–inverse document frequency (TF-IDF) to represent each comment, remove English stop words, and retain terms appearing in at least 30 comments, with a maximum vocabulary size of 1,000. This produces 519 word features. We then compare average TF-IDF weights between the two groups.

![Distinctive words by escalation status](escalation_tfidf.png)

**Word choice may also be associated with annotation difficulty.** Words such as "bad," "weird," "think," and "like" receive higher average TF-IDF weights in escalated comments, while words such as "thanks," "love," "great," and "thank" receive higher weights in non-escalated comments. This partly reflects that positive comments are less often escalated (Finding 1).

One possible explanation is that direct expressions of gratitude or positive emotion are easier to interpret, while evaluative or context-dependent language may allow for multiple emotional interpretations.

**Caveats.** TF-IDF captures lexical patterns rather than contextual meaning. Restricting the analysis to one length group reduces differences in comment length but does not fully control for other factors, such as topic, emotion category, or sarcasm. These findings are exploratory and do not establish that particular words cause disagreement.

### Finding 4: Positive–negative conflict and sensitivity to unclear ratings

**Checkpoint 2 baseline.** Jingyi Lu’s Checkpoint 2 analysis examined positive–negative conflict among 37,335 comments with exactly three raters. The conflict rate increased across the four length groups, from **2.85%** for comments of 1–7 words to **6.38%** for comments of 19–33 words.

**Sensitivity check.** Xinxue Gao repeated the analysis after excluding 845 comments that at least one of their three raters marked as very unclear. Among the 36,490 remaining comments, the conflict rate still rose across all four length groups, from **2.95%** in the shortest group to **6.44%** in the longest. Excluding unclear ratings changed the rate in each group by less than 0.11 percentage points.

![Positive–negative conflict by comment length before and after excluding comments with unclear ratings](assets/direction_conflict_by_length.png)

**Example.** In one comment, the writer expressed concern about someone’s difficulty reading and hoped they would learn. Two raters selected sadness. The third selected caring and optimism. The comment counted as a positive–negative conflict. The example illustrates how readers can focus on different parts of a message that expresses more than one emotion.

## Interpretation and limitations

- **Strongest claim supported:** In this sample, all three measures increased across the comment-length groups. The length pattern remained after excluding unclear comments in both the escalation and direction-conflict analyses.
- **Second claim supported:** Comments with negative consensus labels show more disagreement than those with positive labels on all three measures. This comparison did not adjust for comment length. Exploratory TF-IDF results suggest that evaluative or context-dependent words are more common in escalated comments, while direct expressions of gratitude are more common in non-escalated ones.
- **Claim not supported:** These comparisons cannot establish that length causes disagreement. Longer comments may also differ in topic, emotion category, or linguistic complexity.
- **Important limitations:** Escalation depends on the annotation procedure. The two direct disagreement measures use only three-rater comments, which exclude the most contested comments (those escalated to five raters), so these rates likely understate disagreement. The dataset’s length range and annotation setting limit how broadly the results apply.
- **Social-science implications:** Consensus emotion labels can hide differences in what readers take from the same text. Distinguishing differences in specific labels from opposing emotional interpretations helps researchers describe what kind of disagreement they observe.

## Reproducibility

- **Repository:** [211A Team Project](https://github.com/bellalu1109-beep/211A-Team-Project)
- **Environment:** Run `uv sync --frozen` from the repository folder. The data-preparation notebook also requires DuckDB.
- **Run order:** Use the committed `data/comments_master.csv`, or start with the first notebook to rebuild it. The three downstream notebooks can be run once the table is available.
  1. [Data preparation, emotion categories, and Checkpoint 2 direction conflict](https://github.com/bellalu1109-beep/211A-Team-Project/blob/main/notebooks/direction_conflict.ipynb)
  2. [Comment length and strict disagreement](https://github.com/bellalu1109-beep/211A-Team-Project/blob/main/notebooks/length_strict_disagreement.ipynb)
  3. [Escalation and exploratory text analysis](https://github.com/bellalu1109-beep/211A-Team-Project/blob/main/notebooks/escalation_analysis.ipynb)
  4. [Direction conflict sensitivity check and case review](https://github.com/bellalu1109-beep/211A-Team-Project/blob/main/notebooks/direction_conflict_validation.ipynb)
- **Data access:** The data-preparation notebook links to the raw and simplified files used to build the shared table. [GoEmotions data documentation](https://github.com/google-research/google-research/tree/master/goemotions)

## AI use

Team members used AI assistants to help write and debug code, explain errors, and edit the wording of the website and README. The team ran all analyses, checked results against the source data, and wrote the interpretation.

## References

Demszky, D., Movshovitz-Attias, D., Ko, J., Cowen, A., Nemade, G., & Ravi, S. (2020). [GoEmotions: A Dataset of Fine-Grained Emotions](https://aclanthology.org/2020.acl-main.372/). *Proceedings of the 58th Annual Meeting of the Association for Computational Linguistics*, 4040–4054.
