# The Economic Value of Adaptive Volatility Forecasting for Portfolio and Risk Management

**Evidence from Indonesian, U.S., and Cryptocurrency Markets**

This repository contains a Google Colab notebook for evaluating the forecasting accuracy, economic value, and risk-management implications of adaptive volatility forecasting strategies across U.S. equities, the Indonesian equity market, and major cryptocurrencies.

## Research scope

The notebook compares benchmark, static, periodically re-estimated, drift-triggered, and self-adaptive forecasting approaches. It evaluates both statistical forecast performance and the implications of forecast updates for portfolio decisions and financial risk assessment.

### Markets and data

Daily OHLC data are downloaded from Yahoo Finance for the following instruments:

| Market / asset | Yahoo Finance ticker |
|---|---|
| S&P 500 | `^GSPC` |
| Indonesia Composite Index (IHSG) | `^JKSE` |
| Bitcoin | `BTC-USD` |
| Ether | `ETH-USD` |

- Data period: 1 January 2016 to 31 October 2026 (subject to data availability from the provider).
- Out-of-sample evaluation begins: 1 January 2020.
- Forecast horizons: 1, 5, and 22 days.
- Economic state variables: VIX (`^VIX`) and USD/IDR (`IDR=X`).

The notebook constructs a range-based daily variance proxy using the Garman–Klass estimator, with an overnight component for equity indices. It also includes an overlapping 21-day target as a diagnostic comparison; results for this target should be interpreted separately from the non-overlapping forward variance targets.

## Analysis included

The notebook is organized into the following stages:

1. Install dependencies and import libraries.
2. Configure the sample, assets, forecasting horizons, and model settings.
3. Download and clean OHLC data; construct variance proxies.
4. Build forecast targets and predictors using information available at the forecast origin.
5. Run descriptive diagnostics, unit-root tests, and structural-break analysis.
6. Estimate benchmark and competing volatility forecasting models, including econometric, online/adaptive, and neural-network comparators.
7. Generate out-of-sample forecasts across assets and horizons.
8. Evaluate forecast accuracy using MSE, QLIKE, and MAE; compare models using Diebold–Mariano tests and the Model Confidence Set.
9. Examine performance over selected stress windows and measure forecast-error recovery.
10. Conduct VaR and ES backtesting using filtered historical simulation and associated statistical tests.
11. Estimate economic value for volatility-timing portfolios, including performance fees and turnover-related considerations.
12. Calculate an illustrative Basel-style market-risk capital measure.
13. Test conditional predictive ability and examine whether economic state variables explain adaptation gains.
14. Export tables and figures, record run metadata, and package the results.

## Repository contents

```text
.
├── Adaptive_Volatility_Colab.ipynb   # Main end-to-end research notebook
├── README.md                          # Project overview and run instructions
└── results/                           # Generated when the notebook is executed
    ├── figures/                       # Exported figures (PNG)
    ├── tables/                        # Exported data and result tables (CSV)
    └── run_metadata.json              # Execution environment and configuration
```

The notebook also creates `results_volatility_adaptive.zip` containing the generated results.

## Run the notebook

### Option 1: Google Colab

1. Upload `Adaptive_Volatility_Colab.ipynb` to Google Colab, or open it from the repository.
2. Select **Runtime → Change runtime type**.
3. Choose a GPU runtime if you intend to run the LSTM components. A GPU is optional; other analyses can run on CPU.
4. Run the notebook cells from top to bottom.
5. When execution completes, retrieve the generated `results_volatility_adaptive.zip` file.

The notebook installs its Python dependencies when run. An internet connection is required to retrieve market data from Yahoo Finance and install packages.

### Option 2: Local Jupyter environment

Use Python with Jupyter Notebook or JupyterLab, open the notebook, and execute all cells in order. Ensure that the environment can access the internet and install Python packages. A CUDA-compatible GPU is optional for the LSTM components.

## Configuration

The main configuration is defined in the `CFG` dictionary near the beginning of the notebook. It includes the date range, out-of-sample start date, tickers, forecast horizons, refitting interval, rolling window, drift-detector settings, model parameters, and output directory.

Two environment flags are available:

- `VOL_NOLSTM=1`: skips the LSTM models.
- `VOL_SYNTH=1`: uses simulated data to test the analysis pipeline. **Synthetic-data results are for pipeline testing only and must not be reported as empirical findings.**

## Output files

The notebook saves result tables as CSV files under `results/tables/` and figures as PNG files under `results/figures/`. Figures are exported at 600 dpi. A `run_metadata.json` file records the configuration and execution environment to support reproducibility.

## Important methodological notes

- Yahoo Finance is the data provider used by the notebook. Downloaded observations may be revised, adjusted, incomplete, or unavailable; record the retrieval date and inspect the downloaded data before interpreting results.
- The overlapping 21-day rolling-volatility target is included to investigate the effect of overlapping target construction. It is not directly comparable to the forward variance targets without accounting for the overlap.
- The Basel-style capital calculation in the notebook is an illustrative analytical measure. It should not be interpreted as an official regulatory capital calculation or as a substitute for institution-specific regulatory requirements.
- Stress-window labels and dates are research design choices. They should be checked against reliable historical sources and documented before publication.
- Re-run the notebook and independently verify the exported tables, statistical tests, and figures before using results in a manuscript.

## Reproducibility and citation

If you use this code in academic work, please cite the associated research manuscript and acknowledge the data provider and software packages used. Include the notebook version, data retrieval date, and key configuration settings when reporting results. Please do not cite this repository as a published article unless a formal publication record exists.

## Authors

Aldi Ulfah and Novialdi Ashari  
Universitas Sumatera Utara

## License

No license has been specified yet. Unless a license is added to this repository, reuse and redistribution are not automatically granted. Add an appropriate `LICENSE` file before inviting reuse or contributions.
