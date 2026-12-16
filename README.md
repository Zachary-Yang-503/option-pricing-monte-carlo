# European Option Pricing with Monte Carlo Simulation

How closely can a Monte Carlo simulation reproduce Black-Scholes prices for a European call and put? With 100,000 simulations, the call estimate came within **USD 0.0062** of the benchmark. The put estimate differed by **USD 0.0844**.

[Open the Jupyter notebook](option_pricing.ipynb) · [Run the analysis](#run-the-analysis)

## Pricing results

I priced both options using the same simulated stock prices at expiration. All prices and errors below are in USD per share.

| Option | Black-Scholes | Monte Carlo | Absolute error |
|:---|---:|---:|---:|
| Call | 4.5701 | 4.5762 | 0.0062 |
| Put | 13.9464 | 14.0308 | 0.0844 |

Both benchmarks fell within the approximate 95% confidence intervals for the Monte Carlo estimates.

| Option | Standard error | 95% confidence interval |
|:---|---:|---:|
| Call | 0.0311 | 4.5152–4.6372 |
| Put | 0.0455 | 13.9417–14.1200 |

[View the full pricing results](pricing_comparison.csv)

## Market assumptions

The inputs are hypothetical. Both contracts expire in 30 days and share the same strike. The underlying stock pays no dividends.

| Parameter | Value |
|:---|---:|
| Stock price | USD 180 |
| Strike price | USD 190 |
| Time to expiration | 30 days |
| Annual volatility | 40% |
| Annual risk-free rate | 4% |
| Simulated terminal prices | 100,000 |

The chart shows 30 illustrative stock price paths generated separately from the pricing sample.

![Thirty simulated stock price paths with a dashed line at the USD 190 strike](stock_paths.png)

[See the distribution of all 100,000 terminal prices](terminal_distribution.png)

## Monte Carlo convergence

To see how much the call estimate varied across runs, I repeated the experiment 30 times at each sample size. I measured the root mean squared error (RMSE) against the Black-Scholes call price.

| Simulations per run | Mean call price (USD) | RMSE (USD) |
|---:|---:|---:|
| 100 | 4.4105 | 1.0864 |
| 1,000 | 4.5952 | 0.2890 |
| 5,000 | 4.5693 | 0.1353 |
| 10,000 | 4.5701 | 0.0963 |
| 50,000 | 4.5706 | 0.0481 |
| 100,000 | 4.5736 | 0.0242 |

At 10,000 simulations, the mean matched the benchmark to four decimal places, yet the 30 runs still had an RMSE of USD 0.0963. Increasing the sample size from 100 to 100,000 reduced RMSE by **97.8%** in this experiment.

![Observed call pricing RMSE and estimated standard error across six sample sizes](convergence.png)

[View the convergence results](convergence_results.csv)

## Option Greeks

| Greek | Call | Put |
|:---|---:|---:|
| Delta | 0.3499 | -0.6501 |
| Gamma | 0.0179 | 0.0179 |
| Theta | -0.1338 | -0.1131 |
| Vega | 0.1911 | 0.1911 |
| Rho | 0.0480 | -0.1076 |

Theta is measured per calendar day. Vega and Rho use a one percentage point change in annual volatility and the risk-free rate, respectively.

![Delta, Gamma, Theta and Vega as the stock price varies from USD 120 to USD 260](greeks_sensitivity.png)

Both options gained value as [volatility increased](volatility_sensitivity.png). With the stock held at USD 180, the call approached zero and the put approached USD 10 in the [final days before expiration](time_decay.png).

## Validation and limitations

The notebook checks put-call parity, price bounds, Delta consistency, equal call and put Gamma and Vega, and the number and validity of simulated prices.

Both methods assume constant volatility and interest rates, no dividends, and exercise only at expiration. The comparison measures numerical accuracy under those assumptions. It does not test agreement with market quotes or account for trading costs. The repeated convergence experiment covers only the call.

## Run the analysis

1. Download or clone the repository and open the project folder. The notebook was tested with Python 3.13.14.
2. Install the [dependencies](requirements.txt) in your Python environment.

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Open `option_pricing.ipynb` in VS Code with the Python and Jupyter extensions, or in Jupyter Notebook. Select the same environment as the kernel and choose **Run All**.

The notebook uses fixed random seeds and regenerates two CSV files and six PNG charts in the project folder. No external data is required. The final code cell should print `All validation checks passed.`

## Future work

Compare the model prices with market quotes, estimate implied volatility, and test whether antithetic sampling reduces pricing error for a fixed simulation budget.
