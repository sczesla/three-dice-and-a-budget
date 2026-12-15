# Three dice and a budget: from mixture models to data-driven decisions

A company wants to know which of its three customer groups frequents a new store most. The groups cannot be
observed directly, only their purchases, and every purchase record costs money. Using three dice as a stand-in
for the customer groups, this notebook builds a **mixture model**, estimates the hidden customer mix with
**Expectation Maximization** and **Bayesian inference**, and finally turns the estimate into a **decision** on
how many records the analyst should buy before she commits to an answer.

![Posterior of the customer mix after 0, 10, 100, 500 and 1000 observations](figures/posterior_simplex.png)

## Read it

* **Rendered:** [view on nbviewer](https://nbviewer.org/github/sczesla/three-dice-and-a-budget/blob/main/dice_mixture_model.ipynb)
* **Run it in the browser:** [open in Colab](https://colab.research.google.com/github/sczesla/three-dice-and-a-budget/blob/main/dice_mixture_model.ipynb)

## What you will find

* A mixture model with known component profiles and unknown weights, and its likelihood
* Expectation Maximization, derived step by step and tested on simulated data
* An exact Bayesian posterior on a grid over the probability simplex, and how it sharpens with more data
* A decision problem with a data budget: preposterior analysis, fixed-sample vs. threshold strategies,
  and why the incentives decide how sure is sure enough

## Run it locally

```bash
pip install -r requirements.txt jupyter
jupyter notebook dice_mixture_model.ipynb
```

The whole notebook runs in about a minute; only NumPy and Matplotlib are needed.
Tested with Python 3.10, NumPy 2.2 and Matplotlib 3.9.

## License

* **Code:** [MIT License](LICENSE-CODE)
* **Text and figures:** [CC BY 4.0](LICENSE-TEXT.md). Please credit the author when reusing the explanations, the dice example or the figures.
