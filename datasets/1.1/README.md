# Wordle Datasets

The datasets in this directory accompany Section 1.1, *Getting Started with Wordle*, of *Computational and Mathematical Elements of Machine Learning in Python* (CAMEL).

## legal_words.txt

This file contains 14,818 five-letter words, listed alphabetically, with one word per line.

The word list is derived from the [Wordle word list maintained by Tab Atkins Jr.](https://github.com/tabatkins/wordle-list), which was originally extracted from the Wordle game.

The original list was modified by removing a number of words deemed inappropriate for use in an educational setting and sorting the remaining words alphabetically. Although an effort was made to remove offensive vocabulary, the resulting list may still contain words that some readers find objectionable.

This modified dataset is retained to ensure reproducibility of the computational examples and results presented in Section 1.1.

The source repository is distributed under the [MIT License](https://github.com/tabatkins/wordle-list/blob/main/LICENSE). The underlying word list may be subject to additional third-party rights.

## answers.txt

This file contains 2,309 possible Wordle answers, listed alphabetically, with one word per line.

The word list corresponds to the historical New York Times Wordle answer list archived in the [fredoverflow/wordle repository](https://github.com/fredoverflow/wordle/blob/master/wordle-nyt-answers-alphabetical.txt).

The contents have been verified against the archived list. The only modification is the addition of a newline at the end of the file.

This dataset is used in the accompanying Wordle programming exercises and is retained to ensure reproducibility of the computational results.
