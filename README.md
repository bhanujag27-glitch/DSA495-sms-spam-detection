# Can a Simple Model Catch Spam Texts?

**DSA 495 Final Project · Bhanuja Ganni · NC State University**

Given the text of an SMS message, this project classifies it as **spam** or **not spam**, compares a constant baseline with two TF-IDF models, and examines the mistakes the best model makes.

## Team

- Bhanuja Ganni (individual project): chose the topic and dataset, ran the analysis in Google Colab, checked the results, and presented the poster.

**Start here:** open `DSA495_spam_detection.ipynb`. It is the single entry point and runs the whole workflow from raw text to final results.

## Repository contents

| File or folder | Description |
|---|---|
| `DSA495_spam_detection.ipynb` | Main notebook: loads the data, removes duplicates, splits, trains and evaluates the three models, and runs the error analysis. Outputs are visible. |
| `outputs/` | Files saved by the notebook: `environment.txt` (exact package versions), `data_summary.csv`, `results.csv`, `cv_results.csv`, `errors.csv`, `message_length.png`, `confusion_matrices.png`, `top_words.png` |
| `poster/` | Final poster as an editable PowerPoint file and a high-resolution PNG |
| `requirements.txt` | Python packages needed to rerun the notebook |
| `README.md` | This document |

## Data

- **Dataset:** SMS Spam Collection, created by Tiago A. Almeida and José María Gómez Hidalgo (~2011–2012)
- **Source:** UCI Machine Learning Repository, https://archive.ics.uci.edu/dataset/228/sms+spam+collection
- **License:** Creative Commons Attribution 4.0 (CC BY 4.0)
- **Size:** 5,572 English SMS messages labeled `ham` (renamed "not spam") or `spam`
- **Access:** The notebook downloads the data directly from UCI, so no data file is stored in this repository.
- **Privacy:** Messages are not linked to names or phone numbers. The poster and README quote only short, non-personal examples.

## Environment

- Developed and run in **Google Colab** (standard CPU runtime, Python 3).
- Packages: pandas, numpy, scikit-learn, matplotlib (see `requirements.txt`).
- The notebook writes the **exact versions used** to `outputs/environment.txt` each time it runs.
- No GPU, API key, or account is needed. The only network access is the data download from UCI.

## How to rerun

1. Open `DSA495_spam_detection.ipynb` in Google Colab (**File → Upload notebook**, or open it from GitHub).
2. Click **Runtime → Run all**. A regular CPU runtime is enough; no GPU or access token is needed. It finishes in about a minute.
3. Figures and tables are saved to `outputs/`.

To run locally instead: `pip install -r requirements.txt`, then open the notebook in Jupyter and run all cells. The random seed is fixed (`SEED = 495`), so the split and results are reproducible.

## Workflow

1. **Load** the data from UCI and rename `ham` to "not spam."
2. **Clean** the text: lowercase it and collapse extra whitespace. Numbers and punctuation stay in the text, because prices, short codes, and "!!!" are useful spam signals.
3. **Remove exact duplicates before splitting** (415 removed, 5,159 remain). Otherwise a copy of a message could appear in both training and test data and inflate the test score. The notebook then **checks** that no message text appears in both sets.
4. **Split** 80/20 with stratification so both sets keep the same spam share (4,127 train / 1,032 test).
5. **Tokenize and represent:** scikit-learn's `TfidfVectorizer` splits each message into word tokens (runs of two or more letters or digits), builds single words and two-word phrases, keeps terms that appear in at least 2 messages, and weights them with TF-IDF (sublinear term frequency). The vectorizer is fit on the training set only, inside each model pipeline.
6. **Compare three models:**
   - Baseline: always predict "not spam"
   - TF-IDF + Multinomial Naive Bayes
   - TF-IDF + logistic regression with balanced class weights
7. **Evaluate** once on the held-out test set with accuracy, spam precision, spam recall, spam F1, macro F1, and confusion matrices. As a robustness check, the two TF-IDF models are also compared with **5-fold stratified cross-validation on the training set** (spam F1 mean, spread, min, max in `outputs/cv_results.csv`).
8. **Inspect errors** from the best model, and the words with the largest logistic-regression weights.

## Results

Only 12.4% of messages are spam, so accuracy alone is misleading.

| Model | Accuracy | Spam precision | Spam recall | Spam F1 | Macro F1 |
|---|---:|---:|---:|---:|---:|
| Baseline (always not spam) | 0.876 | 0.000 | 0.000 | 0.000 | 0.467 |
| TF-IDF + Naive Bayes | 0.968 | 1.000 | 0.742 | 0.852 | 0.917 |
| TF-IDF + Logistic regression | **0.986** | 0.952 | **0.938** | **0.945** | **0.969** |

- The baseline reaches 87.6% accuracy while catching no spam at all.
- **Logistic regression** performed best: it caught 120 of 128 spam messages and wrongly flagged 6 of 904 real messages.
- **Naive Bayes** never flagged a real message, but it missed 33 spam messages.

**Cross-validation check (5 stratified folds of the training set, spam F1):**

| Model | Mean | Std | Min | Max |
|---|---:|---:|---:|---:|
| TF-IDF + Naive Bayes | 0.796 | 0.039 | 0.736 | 0.849 |
| TF-IDF + Logistic regression | 0.933 | 0.014 | 0.917 | 0.957 |

Logistic regression's lowest fold (0.917) is higher than Naive Bayes's best fold (0.849), and its scores vary less, so its advantage is not the result of one lucky test split. The test-set F1 (0.945) falls within its cross-validation range.

The words that pushed messages toward spam were calls to action and contact details (*call, txt, free, reply, mobile, stop, www*). Personal words (*my, me, ok*) pushed toward not spam.

## Error analysis

Logistic regression made 14 errors out of 1,032 test messages.

- **Missed spam (8):** Several are messages *complaining about* spam, such as "Bought one ringtone and now getting texts costing 3 pound offering more tones etc." These came from a forum where people reported spam, so their labels are debatable. Others are written to sound personal ("LIFE has never been this much fun and great until you came in…").
- **Real messages flagged as spam (6):** These use spam-like wording, such as "Reply Toll Free with Yes or No" or "Send ur birthdate… Reply must." Some look promotional, so the boundary between the classes is blurry.
- **Data artifact:** The tokens "lt" and "gt" appear among the strongest not-spam words. They come from `&lt;#&gt;`, a placeholder the dataset uses where numbers were removed, so part of what the model learned reflects how the data was prepared rather than language.

## Limitations

- The messages are from around 2012 and mostly from the UK and Singapore, so modern scams (fake delivery, bank, or crypto texts) may look different.
- The final scores come from one held-out test set; the cross-validation check shows how much spam F1 varies across folds, but the dataset is still small (128 spam messages in the test set).
- Some labels are questionable, so scores measure agreement with the dataset's labels, not ground truth.
- In real use, a false positive can hide an important message, so uncertain messages are better sent to a "maybe spam" folder than deleted.

## AI-use statement

I chose this project and dataset in my October topic brief. I used Claude (an AI assistant) to help write the analysis notebook, draft and lay out the poster, and draft this README. I ran the full notebook myself in Google Colab, checked that every number, figure, and quoted message matches my own outputs, and asked Claude to explain the results so I could interpret them correctly.
