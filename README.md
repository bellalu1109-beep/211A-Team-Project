# Final project: When Do Annotators Disagree About Emotion?

COMPSS 211A team project. The full write-up, with figures and interpretation, is on our project website:

**https://bellalu1109-beep.github.io/211A-Team-Project/**

## Project overview

- **Research question:** How are comment length and emotion category associated with disagreement among human annotators labeling emotions in Reddit comments?
- **Team members:** Jingyi (Bella) Lu, Xintian (Ashely) Li, Kexin (Maxine) Mao, Xinxue (Alyssa) Gao
- **Unit of analysis:** One Reddit comment. We use the 55,245 GoEmotions comments labeled by exactly three or five raters.
- **Data source:** GoEmotions (Demszky et al., 2020), Google Research.
- **Main result:** Longer comments show more disagreement on all three measures (strict disagreement 71.1% → 87.4%; direction conflict 2.8% → 6.4%; escalation 28.7% → 35.0%), and comments with negative consensus labels show more disagreement than positive ones (escalation 39.4% vs. 26.6%; direction conflict 10.2% vs. 5.8%).
- **Important limitation:** The results are descriptive, not causal. The dataset authors filtered and balanced the sample, and the two direct disagreement measures use only three-rater comments, which exclude the most contested cases.

## Set up the environment

1. Clone the repository with GitHub Desktop and open the folder in VS Code.
2. In a terminal in the repository folder, run:

   ```bash
   uv sync --frozen
   ```

3. Select the `.venv` environment as the notebook kernel in VS Code.

## What goes where

```text
.
├── README.md        project summary, run order, and contributions
├── docs/            project website (docs/index.md) and its figures
├── notebooks/       data preparation and analysis notebooks
├── data/            shared derived tables produced by the notebooks
├── pyproject.toml   Python and package requirements
└── uv.lock          exact package versions used by the team
```

## Run order

The first notebook downloads the GoEmotions files and builds the shared table `data/comments_master.csv`. The other three notebooks read that table, so they can be run once it exists. Restart the kernel and run each notebook from top to bottom.

1. `notebooks/direction_conflict.ipynb`: downloads the raw and simplified data, builds `data/comments_master.csv` and `data/disagreement_by_emotion_category.csv`, runs data-quality checks, and computes direction conflict by length and disagreement by emotion category.
2. `notebooks/length_strict_disagreement.ipynb`: strict disagreement and direction conflict by comment length.
3. `notebooks/escalation_analysis.ipynb`: escalation by comment length, the sensitivity check excluding unclear comments, and the exploratory TF-IDF analysis.
4. `notebooks/direction_conflict_validation.ipynb`: direction-conflict sensitivity check and case review.

## Data and privacy

- **Source and access method:** The raw annotation files (`goemotions_1.csv` to `goemotions_3.csv`) and the simplified files (`train.tsv`, `dev.tsv`, `test.tsv`) are read directly from the URLs in `notebooks/direction_conflict.ipynb`. See the [GoEmotions documentation](https://github.com/google-research/google-research/tree/master/goemotions).
- **Coverage:** 58,011 English Reddit comments from 2005–2019 and 211,225 individual annotations. We keep comments with exactly three raters (37,335) or five raters (17,910) and exclude 2,766 comments (4.8%) with 1, 2, or 4 raters.
- **What is committed:** Only derived tables (`data/comments_master.csv`, `data/disagreement_by_emotion_category.csv`) and figures. The raw files are not stored in the repository.
- **Privacy:** The raw data includes Reddit usernames. Our derived tables keep only comment IDs, comment text, and computed measures, not usernames.
- **How to reconstruct the data:** Run `notebooks/direction_conflict.ipynb`, which downloads the source files and rebuilds both tables.

## Results and interpretation

- **Main finding:** Disagreement rises with comment length on all three measures, and negative consensus comments show more disagreement than positive ones.
- **Evidence:** Tables and figures in Findings 1–4 on the website, produced by the notebooks above.
- **Validation:** The length pattern holds under three measures and after excluding comments marked "very unclear." We also read sampled conflict cases.
- **Strongest claim supported:** In this sample, longer comments and comments with negative consensus labels are associated with more annotator disagreement.
- **Claim not supported:** These comparisons do not show that length or emotion category causes disagreement. Longer comments may also differ in topic, emotion category, or linguistic complexity.
- **Limitations:** Escalation depends on the dataset's annotation procedure and is a proxy for initial annotation difficulty, not final disagreement. Comments are 1–33 words, all raters were based in India while most comments come from U.S.-centric communities, and 400 three-rater comments lack a consensus label but were not escalated, which does not match the documented procedure.

## Team contributions

- **Jingyi (Bella) Lu:** Data preparation and emotion categories. Built the shared per-comment table, ran data-quality checks, assigned consensus emotion categories, compared disagreement across categories, and ran the Checkpoint 2 direction-conflict analysis.
- **Xintian (Ashely) Li:** Comment length and strict disagreement. Compared disagreement across length groups and checked the results against the direction-conflict analysis.
- **Kexin (Maxine) Mao:** Escalation and robustness. Analyzed escalation by comment length, ran the sensitivity check excluding unclear comments, and ran the exploratory TF-IDF analysis.
- **Xinxue (Alyssa) Gao:** Direction conflict validation and website. Ran the direction-conflict sensitivity check, reviewed example comments, and integrated the figures and text into the project website.

## Reference

Demszky, D., Movshovitz-Attias, D., Ko, J., Cowen, A., Nemade, G., & Ravi, S. (2020). [GoEmotions: A Dataset of Fine-Grained Emotions](https://aclanthology.org/2020.acl-main.372/). *Proceedings of the 58th Annual Meeting of the Association for Computational Linguistics*, 4040–4054.

## AI use

Team members used AI assistants to help write and debug code, explain errors, and edit the wording of the website and README. The team ran all analyses, checked results against the source data, and wrote the interpretation.
