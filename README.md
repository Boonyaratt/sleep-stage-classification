# Sleep-stage classification across folds

Does good performance on the most common sleep stage hide errors on the rarer stages?

Super AI Engineer · [Explore the notebook](notebooks/main.ipynb)

## Performance by sleep stage

**OOF macro-F1 0.3385** and **accuracy 0.5091** (cell 22). N2 has the most support and the highest F1. N3 recall was only 0.06, which helps explain why macro-F1 sits below accuracy.

![Stage-specific F1 from the pooled held-out predictions. The class average gives N3 the same weight as the much more common N2.](figures/stage-f1.png)

Stage-specific F1 from the pooled held-out predictions. The class average gives N3 the same weight as the much more common N2.

## How it works

I used the Sleep Stage Classification challenge to predict a stage for each signal segment. Training files pair wearable measurements with stage labels, and the test file index links predictions to submission IDs.

GroupKFold keeps each grouping unit in one validation fold. LightGBM weights the sleep classes during training. Pooling held-out predictions produces both accuracy and a macro-F1 that gives each stage equal weight.

```mermaid
flowchart TD
    n0["Labeled signals"]
    n1["Feature table"]
    n2["Group folds"]
    n3["Class-weighted LightGBM"]
    n4["Held-out predictions"]
    n5["Per-stage evaluation"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n4 --> n5
```

## Challenge brief

The challenge pairs 16 Hz wearable signals with one stage label per 30-second segment. Training recordings are continuous, while test files are already segmented by subject and interval. Submission IDs identify those segments.

The competition ranks submissions by weighted F1, which weights each stage by its support. The notebook also reports macro-F1, where each stage counts equally. Its per-stage report shows why those two summaries can diverge when the classifier misses a less frequent stage.

- [Kaggle challenge brief](https://www.kaggle.com/competitions/super-ai-engineer-ss-6-sleep-stage-classification) · [Kaggle data files](https://www.kaggle.com/competitions/super-ai-engineer-ss-6-sleep-stage-classification/data)

## Run the project

Download the separate Sleep Stage Classification challenge and extract its signals and labels. Run feature construction, grouping and all fold fits before the per-stage classification report.

[Main notebook](notebooks/main.ipynb)

Archived source: `Sleep_stage_classification_final.ipynb`. Cell numbers refer to the saved notebook order.
