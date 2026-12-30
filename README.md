# Nearest Neighbor Feature Selection

Finds which features in a dataset actually help classify it, using a nearest neighbor classifier and two
search algorithms written from scratch in Python.

Using every feature is not always better. On both datasets here, accuracy goes from about 70% with all
features to about 97% with the best two.

## Results

| Dataset | Rows | Features | Accuracy with all features | Best features | Accuracy with best features |
| --- | --- | --- | --- | --- | --- |
| Small | 500 | 16 | 70.2% | 2 and 12 | **96.6%** |
| Large | 3,000 | 64 | 70.0% | 1 and 9 | **96.9%** |

Always guessing the larger class would score 83.0% on the small dataset and 81.4% on the large one, so
using all the features does worse than guessing. The extra features add noise that hides the useful ones.

The small dataset gives the same answer with both algorithms. The large result is from forward selection.

## How it works

1. **Nearest neighbor classifier:** labels each row with the class of its closest row, using Euclidean
   distance over the selected features.
2. **Leave-one-out testing:** predicts every row using all the other rows, so no row is tested against
   itself.
3. **Forward selection:** starts with no features and keeps adding the one that helps accuracy most.
4. **Backward elimination:** starts with every feature and keeps removing the one that matters least.

Both searches are greedy. They are much faster than trying every combination, but they are not guaranteed
to find the best possible set.

## Run it

You need Python 3.9 or newer.

```sh
pip install numpy
python main.py
```

Enter a dataset file name, then choose 1 for forward selection or 2 for backward elimination.

```
Type in the name of the file to test: CS170_Small_DataSet__1.txt
1) Forward Selection
2) Backward Elimination
```

The small dataset takes about a minute. The large one takes far longer, because the distance calculations
use plain Python loops.

## Files

| File | Contents |
| --- | --- |
| `main.py` | Loads the data and runs the chosen search |
| `nearestNeighbor.py` | Classifier and leave-one-out accuracy |
| `Algorithms.py` | Forward selection and backward elimination |
| `CS170_*.txt` | Datasets, with the class label in the first column |

## About

Built by SM Asim Kamal for CS 170 (Introduction to Artificial Intelligence) at UC Riverside. NumPy is used
only to load the data files.
