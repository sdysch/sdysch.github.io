---
layout: post
title: "More data is not always better"
categories: [datascience, machinelearning, python]
---

You have probably heard the phrase "more data is always better". I prefer the phrase "more data is _sometimes_ better", but it really depends on the limitations of the problem you are trying to solve.
More data usually costs more money and time.
Before trying to get more data, ask yourself "what is the extra data supposed to fix?" And then see if there is a way you can indicate if more data would actually help.

In this post I hope to illustrate reasons where more data is _not_ always better.
The examples here all use small synthetic datasets, chosen to isolate one effect at a time.
Real data is messier, so treat the numbers as illustrations rather than benchmarks.

The code for every example is on GitHub: [sdysch/more-data-is-not-always-better](https://github.com/sdysch/more-data-is-not-always-better).

## Models have an accuracy limit

I trained three models on a noisy "two moons" toy dataset and tested on unseen data points.

```python
models = [
    LogisticRegression(random_state=1),
    RandomForestClassifier(min_samples_leaf=20, random_state=1, n_jobs=n_jobs),
    HistGradientBoostingClassifier(random_state=1),
]
```

![Accuracy against training set size for three models]({{ '/images/20261228/accuracy_ceiling.png' | relative_url }})

[Full code](https://github.com/sdysch/more-data-is-not-always-better/blob/main/notebooks/accuracy_ceiling.py)

This is the bias-variance tradeoff in one picture:

- **Logistic regression has high bias.** It sits at ~87% accuracy regardless of how much data it gets.
- **Random forest has more variance.** Extra data helps a lot at first, but then plateaus at ~97%.
- **Gradient boosting starts higher** (~94%) but ends up at the same place as random forest.

No model will reach 100%, and past a few thousand rows here, there is little gain.

## Is your problem data-limited?

To answer this, plot a learning curve.
I generated a toy dataset of two classes that are separated by a sine wave boundary, randomly flipping 15% of the labels.

![The two classes and true boundary, with and without label noise]({{ '/images/20261228/data_limitation_data.png' | relative_url }}){: width="400" }

Because 15% of the labels are wrong, the best accuracy is 85%.

![Train and validation accuracy for logistic regression and random forest]({{ '/images/20261228/data_limitation.png' | relative_url }})

[Full code](https://github.com/sdysch/more-data-is-not-always-better/blob/main/notebooks/data_limitation.py)

Both models stop improving at around 1000 rows:

- **Logistic regression** scores ~78% with a tiny train-validation gap.
- **The random forest** reaches ~83%, close to the ceiling.

If validation performance is still climbing, there is potentially value in collecting more data.

## How representative is the additional data?
### A slightly different dataset

For this example, imagine that you have 100 rows from the population you care about (A), and lots from a similar one (B). The target follows a linear relationship + noise.
However, the slopes are different; 2.0 in A and 1.5 in B.

```python
def make_data(n, slope, seed):
    rng = np.random.default_rng(seed)
    x = rng.normal(0, 1, (n, 1))
    y = slope * x[:, 0] + rng.normal(0, 1, n)
    return x, y

X_a, y_a = make_data(n_a, slope=2.0, seed=2 * run + 1)
X_b, y_b = make_data(n_b, slope=1.5, seed=2 * run + 2)
model = LinearRegression().fit(np.vstack([X_a, X_b]), np.concatenate([y_a, y_b]))
```

![Test error on dataset A as rows from dataset B are added]({{ '/images/20261228/mixed_samples.png' | relative_url }})

[Full code](https://github.com/sdysch/more-data-is-not-always-better/blob/main/notebooks/mixed_samples.py)

The error on A gets worse with 10000 rows of B, drowning out the signal in A. The model learns the wrong relationship.

### Additional data may follow a different relationship

For this example, the newer data follows a slightly different relationship (concept drift).
I generated 500 newer samples, plus 10000 of "history".

```python
def old_trend(X, n_samples):
    return 2. * X + rng.normal(0, 2, n_samples)

def new_trend(X, n_samples):
    return 5 + old_trend(X, n_samples)
```

![Test error on the new trend as old data is added]({{ '/images/20261228/concept_drift.png' | relative_url }})

[Full code](https://github.com/sdysch/more-data-is-not-always-better/blob/main/notebooks/concept_drift.py)

With the new data alone, the mean squared error is about 4. Adding 10000 old rows increases it to ~27.
Historical data is only useful if it is still representative.

## Adding noise

For this example, say you have 1000 rows of well-labelled classes and then add data from a source where 40% of the positive samples are mis-labelled.

```python
y_new[(y_new == 1) & (rng.random(n_noisy) < missed)] = 0
```

![Test accuracy as mislabelled rows are added to clean data]({{ '/images/20261228/noisy_labels.png' | relative_url }})

[Full code](https://github.com/sdysch/more-data-is-not-always-better/blob/main/notebooks/noisy_labels.py)

A small amount makes little difference. However, with 100000 noisy rows, accuracy falls from ~90% to ~84%.

As a slight aside, this is the idea behind [active learning](https://en.wikipedia.org/wiki/Active_learning_(machine_learning)); focus labelling efforts on the data that matters the most, not everything.

## The cost of more data

More data rarely comes for free:

- **Cleaning:** more sources bring more formats and messier samples.
- **Storage and compute:** storage solutions may no longer be appropriate. If runtimes increase from minutes to days, you can test far fewer ideas.
- **Labelling:** human annotation is slow and expensive.

## TL;DR
Ask "what is stopping the model from being better?" Sometimes the answer is more data. Often it's *better* data, a better model or a better question.
