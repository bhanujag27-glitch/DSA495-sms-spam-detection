# Detecting Spam Text Messages with Python
DSA 495 Topic Brief

## Team Members
- Bhanuja Ganni

## One-Sentence Task
Given the text of an SMS message, we will classify it as **spam** or **not spam**.

## Illustrative Input and Desired Output
**Example input:** "Congratulations! You have won a free prize. Text WIN to 80000 now to claim it." (This is a made-up message written to look like typical spam in the dataset.)

**Desired output:** `spam`

## Background and Starting Point
Most people get spam texts that try to get them to click a link, call a number, or pay for something. I wanted to see how well a Python model can tell these apart from normal texts. I started with the SMS Spam Collection, a public dataset where every message is already labeled as spam or not spam. Spam detection is also a classic text classification problem, so it is a good way to practice cleaning text, turning it into numbers, and testing a classifier.

## Intended Output and Success
The project will produce a Python workflow in Google Colab that cleans the messages, trains a classifier, and labels new messages as spam or not spam. It will also include a short report on how well the model works and what kinds of messages it gets wrong. A phone company, a messaging app, or a regular phone user could use a tool like this to filter out unwanted texts.

**Success statement:** The model catches most spam messages while rarely marking real messages as spam.

## Preferred Data

### Corpus
Each item in the corpus is one English SMS text message. Each message has two fields: a label (spam or not spam; the data file uses the word `ham` for not spam) and the message text. The corpus has 5,572 messages: 747 spam and 4,825 not spam.

### Source and Access
- **Dataset or corpus name:** SMS Spam Collection
- **Original source organization or creator:** Tiago A. Almeida and José María Gómez Hidalgo
- **Original collection process:** The creators put the dataset together around 2011–2012 for spam research. They combined messages from free research sources: 425 spam messages taken from Grumbletext, a UK forum where people posted spam texts they received; 3,375 normal messages chosen at random from the NUS SMS Corpus at the National University of Singapore; and 1,002 normal and 322 spam messages from the SMS Spam Corpus v.0.1 Big. The UCI Machine Learning Repository hosts and shares the dataset but did not collect it.
- **Direct link:** https://archive.ics.uci.edu/dataset/228/sms+spam+collection
- **Access method:** Free download (one zip file). I load it in Google Colab with pandas.
- **Access, licensing, privacy, or redistribution considerations:** The dataset uses a Creative Commons Attribution 4.0 (CC BY 4.0) license, so it can be used and shared as long as the source is credited. The messages were written by real people, but they are not linked to names or phone numbers. I will not copy any message that looks personal into this repository.
- **Backup corpus:** Enron-Spam email dataset on Hugging Face (`SetFit/enron_spam`), which has emails labeled as spam or not spam.

### Examples
1. **Spam:** "PRIVATE! Your 2004 Account Statement for..." (shortened; the phone number in the message is left out)
2. **Spam:** "Ur TONEXS subscription has been renewed and yo..." (shortened)
3. **Not spam:** "K.then any other special?"

The spam messages often use urgent words, offers, or subscriptions, while normal messages are short, casual texts between people.

### Fit with the Task
Every message already has a spam or not spam label, so I can train a model on part of the data and test it on the rest. The text is short, so it is easy to clean and quick to train on. Some information is missing: there are no dates, senders, or links to the original conversation, so the model can only use the words in each message. The data is also from around 2012, so newer kinds of spam (like fake delivery or bank texts) may not show up much.

## Feasibility and Immediate Next Steps
**Minimum viable project:** Clean the text, turn it into numbers with TF-IDF, train a Naive Bayes or logistic regression model, and report how well it does on a test set.

**Data-access check:** I downloaded the data and loaded it in Google Colab. I counted 5,572 messages: 747 spam and 4,825 not spam.

**Largest current risk:** The data is unbalanced, with only about 13% spam. A model could look very accurate just by calling everything "not spam," while still missing a lot of spam.

**Backup plan:** Judge the model with precision, recall, and F1 instead of only accuracy, and try class weights to balance the data. If the dataset causes bigger problems, switch to the Enron-Spam backup.

**Next two actions:**
- Explore the data (message lengths, common words, spam vs. not spam counts) and push the notebook to this repo — Bhanuja Ganni — October 28, 2026
- Build and test the first model (TF-IDF + Naive Bayes) — Bhanuja Ganni — November 4, 2026

## Possible Text-Analysis Method and Evaluation (Optional)
I plan to start with TF-IDF and a Naive Bayes or logistic regression model as a baseline. As a stretch goal, I may fine-tune a small Hugging Face model, like DistilBERT, and compare it to the baseline. I will judge the models with precision, recall, F1, and a confusion matrix on a held-out test set, and I will look at examples the models get wrong.

## Questions for the Instructor
1. This dataset is well known and has been used in many projects. Is it okay to use, or should I add something new, like testing the model on a small set of newer spam texts?
2. Is a simple baseline plus one Hugging Face model enough for the final project, or should I compare more methods?

## AI-Use Statement
I used Claude (an AI assistant made by Anthropic) to help prepare this brief. Before using it, I read the assignment and rubric and was already thinking about project ideas. Claude explained the assignment steps and suggested a list of topics, and I picked spam detection because it matched ideas I was already considering. I used Claude to draft the README sections, including the risks and backup plan, and I reviewed and edited them. I ran the code in Google Colab myself to load the data, and the counts and examples come from my own run.
