# Which method reads a movie review best?

**A course project that puts classic machine learning and neural networks to the same test: is this movie review positive or negative?**

Every method learns from the same 2,500 reviews of the [IMDB data set](https://ai.stanford.edu/~amaas/data/sentiment/) and is tested on 2,500 others.

## Results

The share of test reviews each method got right, as saved in the notebooks:

| Method | Word counts | TF-IDF | Sentence vectors (sBERT) |
| --- | --- | --- | --- |
| Neural network | 86.6% | | |
| Naive Bayes | 83.2% | 85.9% | |
| Logistic regression | 83.9% | 85.0% | 80.8% |
| Random forest | 81.7% | 79.9% | 77.3% |
| Gradient boosting | 80.5% | 80.5% | 76.7% |
| AdaBoost | 77.8% | 77.8% | 73.6% |
| Decision tree | 69.4% | 68.5% | 63.2% |

A convolutional network that reads the words in order reached 80.8%. With this little data, two of the simplest methods came close to the best one.

## Notebooks

| Notebook | What it does |
| --- | --- |
| [`ml_models.ipynb`](ml_models.ipynb) | Logistic regression, forests, boosting and a decision tree |
| [`naive_bayes.ipynb`](naive_bayes.ipynb) | Naive Bayes |
| [`dl_models.ipynb`](dl_models.ipynb) | A neural network, a convolutional network and a Bayesian network |
| [`pca.ipynb`](pca.ipynb) | Pictures of how the two classes spread out |

## Run it

The versions in `requirements.txt` were tested with Python 3.8 on Ubuntu 20.04.

```bash
git clone https://github.com/ozgurural/MA-540-TEAM3.git
cd MA-540-TEAM3
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Then open a notebook with this environment. The first run downloads the reviews.

## Why not news articles?

The project began with [fake and real news](https://github.com/ozgurural/MA-540-TEAM3-DATA). The team dropped that data because it was strongly biased, and moved to movie reviews.

Made by team 3 of the course MA 540, spring 2022. License: [Apache 2.0](LICENSE).
