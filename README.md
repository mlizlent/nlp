# NLP Exercises

A collection of Jupyter Notebook exercises covering fundamental natural-language-processing concepts.

## Exercises

| Exercise | Topic |
|---|---|
| `ex00` | Environment and notebook setup |
| `ex01`–`ex05` | Core Python and NLP foundations |
| `ex06` | Text preprocessing, tokenization, stopwords, and stemming |
| `ex07` | Bag-of-Words representation with `CountVectorizer` |

## Setup

From the repository root:

```bash
python3 -m venv ex00
source ex00/bin/activate
pip install -r ex00/requirements.txt
jupyter notebook
```

## Exercise 7

Exercise 7 loads labeled tweets from `ex07/data/tweets_train.txt`, preprocesses the text, creates a 500-feature word-count matrix, and adds numeric sentiment labels:

- `1`: positive
- `0`: neutral
- `-1`: negative
