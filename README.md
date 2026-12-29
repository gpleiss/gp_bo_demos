# Gaussian Process and Bayesian Optimization Demos

Run them on Colab (each notebook has an "Open in Colab" badge), or locally with `pip install botorch ipympl` (and `pyro-ppl` for the model-selection demo).

## Interactive demos:
- [discrete_greedy_vs_ucb_demo.ipynb](discrete_greedy_vs_ucb_demo.ipynb) - greedy vs. upper confidence bound (UCB) on a toy discrete problem: choosing among three cookie recipes, with a Beta–Bernoulli surrogate
- [gp_demo.ipynb](gp_demo.ipynb) - an interactive 1D demo of Gaussian process regression
- [kernel_demo.ipynb](kernel_demo.ipynb) - an interactive demo for playing around with different kernels (and kernel hyperparameters)
- [1d_bo_ei_kg_demo.ipynb](1d_bo_ei_kg_demo.ipynb) - an interactive 1D Bayesian optimization loop with expected improvement (EI) or knowledge gradient (KG)
- [1d_bo_ucb_demo.ipynb](1d_bo_ucb_demo.ipynb) - an interactive 1D Bayesian optimization loop with the upper confidence bound (UCB) policy
- [1d_bo_ts_demo.ipynb](1d_bo_ts_demo.ipynb) - an interactive 1D Bayesian optimization loop with Thompson sampling

## Other demos:
- [gp_model_selection.ipynb](gp_model_selection.ipynb) - a comparison of fully Bayesian inference versus MLE estimation of GP hyperparameters
- [ax_demo.ipynb](ax_demo.ipynb) - a simple demo of using Ax to propose experiments and log results
