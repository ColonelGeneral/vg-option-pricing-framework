# Variance Gamma Option Pricing Framework

A complete implementation of **Variance Gamma (VG) option pricing** using real equity index option data.  
The project covers **FFT-based pricing**, **Monte Carlo simulation with gamma time change**, and **calibration of VG parameters to market implied volatility smiles**, with direct comparison against **Black–Scholes**.

---

## Overview

Classical Black–Scholes assumes log-normal returns and fails to capture skewness and excess kurtosis observed in equity index options.  
This project implements the **Variance Gamma Lévy process**, a pure-jump model that better explains volatility smiles and heavy tails.

The framework prices European options using:
- Characteristic-function–based FFT (Carr–Madan)
- Monte Carlo simulation with gamma subordinator
- Calibration to market option prices / implied volatilities

---

## Objectives

- Implement European option pricing under the Variance Gamma model
- Price options using:
  - FFT (Carr–Madan)
  - Monte Carlo simulation
- Calibrate VG parameters to implied volatility smiles
- Compare VG pricing performance with Black–Scholes
- Evaluate fit quality across strikes and maturities

---

## Dataset

- Underlying: **SPY options** (used as a liquid proxy for SPX index dynamics)
- Period: 2020–2022
- Source: Publicly available historical option data
- Preprocessing:
  - Streaming CSV processing for large files
  - Call options only
  - Mid-price = (bid + ask) / 2
  - Moneyness filtering (0.7 ≤ K/S ≤ 1.3)

### Final reduced dataset fields

- `date` – quote date  
- `exdate` – option expiry date  
- `strike_price` – option strike  
- `spot` – underlying price  
- `tau` – time to maturity (years)  
- `mid` – market option mid-price  
- `market_iv` – market implied volatility  

---

## Models

### Black–Scholes
- Used as a benchmark
- Prices computed using market implied volatility

### Variance Gamma Model
The log-price follows a Variance Gamma Lévy process:

Parameters:
- `sigma` – volatility
- `nu` – variance of gamma subordinator
- `theta` – drift of the VG process

The model captures skewness and excess kurtosis absent in Gaussian models.

---

## Pricing Methods

### FFT Pricing (Carr–Madan)
- Uses the VG characteristic function
- Efficient pricing across a range of strikes
- Well-suited for calibration to volatility smiles

### Monte Carlo Simulation
- Simulates gamma time change explicitly
- Used to validate FFT prices
- Serves as a consistency check

---

## Calibration

- Performed **per maturity**
- Objective: minimize squared error between:
  - Market option prices
  - VG model prices
- Optimization via constrained numerical minimization

---

## Results

- Constructed implied volatility smiles from market data
- Compared pricing performance of:
  - Market prices
  - Black–Scholes
  - Variance Gamma
- Key observations:
  - VG captures smile curvature and skew
  - VG outperforms Black–Scholes for OTM options
  - FFT and Monte Carlo prices are consistent



### Dataset

- Please ask personally for the dataset both the original and the compressed files used for the actual optimisation task are way too big to be uploaded to github 


