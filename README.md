
# Volatility Surface Builder

## Creator / Dev: tubakhxn

---

## What is this project about?
This project is a professional Python tool for building and visualizing the volatility surface of stock options. It fetches live option chain data, calculates implied volatility using the Black-Scholes model, and visualizes both the volatility smile and the 3D volatility surface. The tool is designed for finance professionals, students, and anyone interested in options analytics.

---

A professional Python tool to fetch option chain data, compute implied volatility (IV), and visualize the volatility smile and surface for any stock (e.g., AAPL, SPY).

## Features
- Fetches live option chain data using `yfinance`
- Extracts strike prices, expiration dates, and last prices
- Calculates implied volatility using the Black-Scholes model and a robust numerical solver
- Plots:
  - Volatility smile (IV vs. strike)
  - 3D volatility surface (strike vs. maturity vs. IV)
- Professional finance-style dark theme with `matplotlib`

## What is Implied Volatility?
Implied volatility (IV) is the market's forecast of a likely movement in a security's price. It is derived from the market price of an option using a pricing model (like Black-Scholes). IV is not directly observable; it is the volatility value that, when input into the Black-Scholes formula, returns the market price of the option.

## The Volatility Smile Effect
In theory, Black-Scholes assumes constant volatility, but in practice, IV varies with strike price and maturity. When plotting IV against strike price for a fixed maturity, the curve often forms a 'smile' shape—hence, the term "volatility smile." This effect reflects market realities such as supply/demand imbalances and the probability of extreme price moves.

## Project Structure
- `main.py` — Main script: fetches data, computes IV, and plots
- `black_scholes.py` — Black-Scholes pricing formula
- `iv_solver.py` — Numerical solver for implied volatility
- `requirements.txt` — Python dependencies
- `README.md` — This documentation

## Usage
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Run the main script:
   ```bash
   python main.py
   ```

## How to Fork
1. Click the **Fork** button at the top right of this repository on GitHub.
2. Clone your forked repo:
  ```bash
  git clone https://github.com/your-username/volatility-surface-builder.git
  ```
3. Make your changes and push to your fork.
4. (Optional) Submit a pull request if you want to contribute.

---

## Example Output
- **Volatility Smile:**
  ![smile](https://user-images.githubusercontent.com/finance-smile-example.png)
- **Volatility Surface:**
  ![surface](https://user-images.githubusercontent.com/finance-surface-example.png)

---

*For educational and research use. Not investment advice.*
