# ai201-project3-takemeter

## Label Definitions

| Label | Description |
|---|---|
| `opinion` | Expresses a feeling, thought, or take with no supporting evidence |
| `analysis` | Arguments or breakdowns with specific, contextual supporting evidence |
| `artist_news` | New releases, tours, events, and other artist-related news |
| `recommendation` | "What should I listen to if ___" style posts and responses|

---

## Training Log (Fine-Tuned Model)

**Hyperparameters adjusted from baseline run:**
- `num_train_epochs` increased to 10 — with only 139 training examples, 3 passes were not enough to be able to separate categories that may seem to overlap like `analysis` vs. `opinion`
- `weight_decay=0.1` — increased slightly to reduce overfitting over longer training
- `logging_steps=5` — more frequent logging for loss visibility

| Epoch | Training Loss | Validation Loss | Val Accuracy |
|---|---|---|---|
| 1 | 1.3968 | 1.3853 | 0.1667 |
| 2 | 1.3767 | 1.3470 | 0.5000 |
| 3 | 1.3181 | 1.2713 | 0.5000 |
| 4 | 1.2439 | 1.1629 | 0.4333 |
| 5 | 1.0646 | 1.0658 | 0.4333 |
| 6 | 0.9666 | 0.9490 | 0.6333 |
| 7 | 0.9293 | 0.8558 | 0.7000 |
| 8 | 0.7656 | 0.8321 | 0.6667 |
| 9 | 0.6341 | 0.7719 | 0.8000 |
| 10 | 0.5277 | 0.7627 | 0.7667 |

Best validation accuracy was reached at **epoch 9 (80.0%)**. The slight drop at epoch 10 means the model probably began to overfit in the final run through.

---

## Accuracy Summary

| Model | Accuracy |
|---|---|
| Baseline (`gpt-4o` zero-shot) | 86.67% |
| Fine-tuned (`distilbert-base-uncased`) | 60.00% |
| Change | **−26.67%** |

---

## Per-Class Metrics

### Baseline Model

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| `analysis` | 1.00 | 0.75 | 0.86 | 4 |
| `opinion` | 0.76 | 1.00 | 0.87 | 13 |
| `recommendation` | 1.00 | 0.67 | 0.80 | 6 |
| `artist_news` | 1.00 | 0.86 | 0.92 | 7 |
| **macro avg** | **0.94** | **0.82** | **0.86** | 30 |
| **weighted avg** | **0.90** | **0.87** | **0.87** | 30 |

### Fine-Tuned Model

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| `analysis` | 0.00 | 0.00 | 0.00 | 4 |
| `opinion` | 0.60 | 0.92 | 0.73 | 13 |
| `recommendation` | 0.33 | 0.33 | 0.33 | 6 |
| `artist_news` | 1.00 | 0.57 | 0.73 | 7 |
| **macro avg** | **0.48** | **0.46** | **0.45** | 30 |

The most striking result is `analysis` scoring 0.00 across all metrics — every `analysis` post in the test set was predicted as `opinion`. `artist_news` ended up with perfect precision, but still missed 3 out of 7 true news posts, predicting them as `recommendation` instead. `recommendation` improved  from the previous run (0.00 F1 → 0.33 F1) but is still not reliable enough for a real-world implementation scenario.

---

## Confusion Matrix (Fine-Tuned Model)

|  | → `analysis` | → `opinion` | → `recommendation` | → `artist_news` |
|---|---|---|---|---|
| **`analysis`** | 0 | **4** | 0 | 0 |
| **`opinion`** | 0 | 12 | **1** | 0 |
| **`recommendation`** | 0 | **4** | 2 | 0 |
| **`artist_news`** | 0 | 0 | **3** | 4 |

Bold values are misclassifications. 

- `analysis` → `opinion`: 4/4 (100% confusion rate)
- `recommendation` → `opinion`: 4/6 (most recommendations mislabeled as opinions)
- `artist_news` → `recommendation`: 3/7 (nearly half of news posts labeled as recommendations)
- `analysis` was never predicted by the model 
---

## Error Pattern Analysis

### Pattern 1: `analysis` became `opinion` (4 errors)

Every `analysis` post was predicted as `opinion`. This is the most common failure across both training runs. This may be because many `analysis` posts start with something like "I've thought about this a lot..." or "I've been listening to..." before presenting any argument. Analysis posts that start off analytically (stating a claim with evidence in the first sentence) likely would have been classified better. Also, many analysis posts in my dataset are one or two sentences, so not long enough to establish a full argument that the model can distinguish from a short opinion.

### Pattern 2: `recommendation` Confused with `opinion` (4 errors)

Four of six recommendation posts were predicted as `opinion`. The common theme is that nearly all recommendation posts in the dataset use personal opinion as supporting evidence, like "I love X, so you should check out Y." The model latches onto that tone and ignores the intent. 

### Pattern 3: `artist_news` Confused with `recommendation` (3 errors)

Three news posts were predicted as `recommendation`. This is a new failure that did not appear in the previous run. Several `artist_news` posts in the dataset that were in the training data include questions like "what's your favorite track?" These hybrid posts seem to teach the model an inconsistent picture of what artist news looks like.

---

## Specific Wrong Predictions

### Wrong Prediction 1 — `analysis` predicted as `opinion`

**Post:** A detailed breakdown of why neo-soul and traditional pop are dominated by British artists — citing Adele, Sam Smith, Olivia Dean, Raye, Lola Young, Laufey — and questioning why a genre derived from American music lacks American visibility, pointing to Jon Batiste, Leon Thomas, and Norah Jones as rare exceptions.

**True label:** `analysis` | **Predicted:** `opinion`

**Why it failed:** The post opens with a question before the argument. The model likely read the opening and the first-person framing as opinion-typical features. The actual evidence appears later, after the model probably already committed to a prediction. I also flagged this post as "difficult to label; comes off as opinion at first but gives genuine evidence."

---

### Wrong Prediction 2 — `recommendation` predicted as `opinion`

**Post:** A long, detailed response to someone looking for bands similar to Superheaven, covering Spotlights, Soul Blind, and Failure with specific album references, production comparisons, vocal quality assessments, and even a live show report — concluding with "there is nothing quite like Superheaven, but there is still good music out there."

**True label:** `recommendation` | **Predicted:** `opinion`

**Why it failed:** The recommendation is embedded inside what seems like a long opinion. The model had no way to prioritize the intent over the dominant tone.

---

### Wrong Prediction 3 — `artist_news` predicted as `recommendation`

**Post:** A discussion post marking the one-year anniversary of Loyle Carner's album listing the full tracklist, noting the album debuted at number two on the UK Albums Chart with 17,245 sales, and ending with discussion questions — "Where does this rank in Loyle's discography? Favorite track(s)?"

**True label:** `artist_news` | **Predicted:** `recommendation`

**Why it failed:** The model most likely identified this as a recommendation due to the list of songs that may have been read as recommendations rather than the actual songs on the album. Also, as previously noted, ending news style posts with questions for the audience is not something that the model associates with news posts. 

**AI Usage**
*Instance 1:* I gave Gemini my current hyperparameters and asked it to help me understand what each one does and how I could improve them
*Instance 2:* I gave Claude all of my results and asked it to format my readme including all of the results information and examples I had.