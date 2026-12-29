# Task 2: N-Gram Text Generator and Evaluation

## 1. Project Objective
This project implements a beginner-friendly **bigram (2-gram) text generator** using only Python's standard library. It trains on a dataset of ferry announcements, learns word-pair frequencies, generates 10 new announcements, checks whether any are exact copies of the training data, and prepares an evaluation table for human review.

## 2. What an N-Gram Model Is
An **n-gram** is a sequence of $n$ consecutive words in a text. A **bigram (2-gram)** model looks at pairs of adjacent words and counts how often each word follows another. By sampling the next word based on these observed frequencies, the model can generate new sentences one word at a time.

## 3. Dataset Description
- **File:** `data/announcements_train.txt`
- **Contents:** Real-style river ferry announcements covering boarding instructions, delays, safety reminders, and lost-and-found notices.
- **Statistics:**
  - Total nonempty lines: **3,174**
  - Total word tokens: **41,317**
  - Unique words: **776**

## 4. How to Run the Notebook in Google Colab
1. Open [Google Colab](https://colab.research.google.com/).
2. Upload `Task_2_NGram_Text_Generator.ipynb` (or open it directly from your GitHub repository).
3. Run the cells from top to bottom (`Runtime` -> `Run all`).
4. When prompted in Step 1 (if `data/announcements_train.txt` is not already in the Colab environment), upload `data/announcements_train.txt` from your computer.
5. No API keys, paid services, or external packages are required.

## 5. How Word-Pair Prediction Works
Each announcement is wrapped with `<START>` and `<END>` tokens and split into words. Using `collections.defaultdict(Counter)`, the notebook counts how many times each word `next_word` immediately follows `current_word`.

## 6. How the 10 Announcements Are Generated
Starting from `<START>`, the `generate_announcement()` function repeatedly samples the next word using `random.choices` weighted by the observed bigram frequencies. A fixed random seed (`random.Random(42)`) ensures reproducibility, and a `max_words=40` limit prevents infinite loops.

## 7. How Human Evaluation Is Performed
All 10 generated announcements are displayed in a table alongside an **Exact copy of training line (Yes/No)** check and a **Human judgment** column. The human reviewer manually classifies each announcement as:
- **Makes sense**
- **Almost**
- **Nonsense**

## 8. Why Generated Announcements May Be Factually Incorrect
A bigram model only predicts which words are statistically likely to follow one another—it has no access to a live ferry schedule, database, or real-world facts. As a result, it can combine a real vessel name, jetty number, and departure time into a realistic-sounding but completely false announcement, which could mislead passengers if treated as official information.
