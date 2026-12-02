# Quantitative Finance Notes

Personal study notes and Python implementations in quantitative finance, developed as part of my MSc Computational Finance studies at King's College London.

This repository combines mathematical foundations, financial modelling, and numerical methods through Jupyter Notebooks, with a focus on understanding the intuition behind financial models and applying them in Python.

## Topics

### [02. Pricing Options](02-Pricing-Options.ipynb)

- No-arbitrage, market completeness, and derivative replication
- One-period binomial option pricing and hedge ratios
- Real-world and risk-neutral probabilities
- Multi-period binomial trees and backward induction
- Stock price and option value tree visualisation using Python

### [03. Covariance and Portfolio Selection](03-Covariance-and-Portfolio-Selection.ipynb)

- Covariance matrices and multivariate normal distributions
- Cholesky decomposition and correlated random variables
- Markowitz portfolio theory and mean-variance optimisation
- Portfolio optimisation using Python
- Efficient frontier visualisation

### [04. Geometric Brownian Motion and Merton Problem](04-Discrete-Time-GBM-and-Merton.ipynb)

- Discrete-time Geometric Brownian Motion (GBM)
- Stock price simulation and visualisation using Python
- Utility functions and risk preferences
- Optimal consumption and investment decisions
- Infinite-horizon Merton problem

### [05. Wiener Processes and Stochastic Differential Equations](05-Wiener-Processes-and-SDEs.ipynb)

- Wiener process properties and simulation of Gaussian increments
- Brownian bridge construction and midpoint refinement
- Unit testing of stochastic simulations
- Brownian scaling and self-similarity
- Stochastic differential equations and the Euler–Maruyama method
- Continuous-time GBM and stock price simulation

### [06. Multidimensional SDEs and Itô's Lemma](06-Ito-Lemma-and-SDEs.ipynb)

- Multidimensional Wiener processes and correlated Brownian motion
- Vector SDEs and multidimensional Euler–Maruyama simulation
- Multidimensional GBM and covariance of stock returns
- Quadratic variation and the intuition behind Itô's correction
- Scalar and multidimensional Itô's lemma
- Exact GBM solution and Brownian motion on a circle

### [07. Black–Scholes and Delta Hedging](07-Black-Scholes-and-Delta-Hedging.ipynb)

- No-arbitrage pricing and self-financing replication strategies
- Continuous-time option pricing under the Black–Scholes model
- European call and put option pricing
- Option Greeks, particularly Delta and Gamma
- Delta hedging and dynamic portfolio rebalancing
- Derivation of the Black–Scholes partial differential equation using Itô's lemma
- Discrete-time hedging simulations and replication errors

### [08. Finite Difference Method](08-Finite-Difference-Method.ipynb)

- Numerical approximation of derivatives using finite differences
- Forward, backward, and central difference schemes
- Truncation error, convergence, and numerical stability
- Explicit Euler, Implicit Euler, and Crank–Nicolson methods
- Finite-difference discretisation of the Black–Scholes PDE
- Boundary and terminal conditions for option pricing
- Numerical option pricing using matrix methods and Python

### [09. Risk-Neutral Pricing and Monte Carlo](09-Monte-Carlo.ipynb)

- Martingales, conditional expectations, and zero-drift processes
- Feynman–Kac theorem and its connection to pricing PDEs
- Physical versus risk-neutral probability measures
- Risk-neutral valuation and the Black–Scholes pricing formula
- Monte Carlo simulation of stock prices under risk-neutral GBM
- Pricing European, digital, Asian, and barrier options
- Monte Carlo estimators, standard errors, and confidence intervals
- Sampling error, convergence, and time-discretisation effects
- Delta estimation using central differences and common random numbers

## Tools

Python · NumPy · SciPy · Matplotlib · Jupyter Notebook

## About

This repository is continuously updated as I progress through quantitative finance topics.

My focus is on developing a solid understanding of mathematical concepts, connecting theoretical models with financial applications, and implementing numerical methods in Python.