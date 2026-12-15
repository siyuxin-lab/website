Blog Post 11: When the Fed Taps the Brakes: A Bayesian SVAR, and a Puzzle

This post estimates and explains a Bayesian Structural Vector Autoregression (SVAR) with Markov Chain Monte Carlo to ask a concrete macroeconomic question: when the Federal Reserve unexpectedly tightens, how deep is the hit to output, how long until it lands, and does tightening actually push prices down. It identifies a monetary policy shock through a recursive (Cholesky) timing assumption, places a Minnesota prior over the VAR, samples the posterior with a Gibbs sampler, checks convergence, and constructs posterior impulse-response functions with credible intervals — including the well-known "price puzzle."

The analysis is fully reproducible and runs offline: the dataset is committed to the repository, and every number and figure is generated from the code with a fixed random seed.

Where to find everything
blog/posts/post11/index.qmd has the code and the blog post.
blog/posts/post11/data/macrodata.csv is the committed dataset (read directly, no download).
The two figures (impulse responses; MCMC diagnostics) are generated at render time into blog/posts/post11/index_files/.
How to run the analysis

Download the whole repository and open the project's .Rproj file (at the repository root) in RStudio. You will need R, Quarto, and Python (this post uses Python chunks, so Jupyter must be available; Anaconda's base environment already has what is needed).

The post uses standard scientific-Python packages — numpy, pandas, and matplotlib. If any is missing, install with:

bash
pip install pandas numpy matplotlib

Then open blog/posts/post11/index.qmd and click Render. Quarto runs the Python chunks, which read the local CSV, estimate the VAR, run the Gibbs sampler across four chains, compute convergence diagnostics, and draw the impulse responses with credible bands. The full render takes well under a minute. Alternatively, from the repository root: quarto render blog/posts/post11/index.qmd.

Method and data
Data: quarterly U.S. macroeconomic series bundled with statsmodels (1959Q1–2007Q4, 196 observations), stopping before the 2008 zero-rate era. Three variables enter the VAR: real GDP and the consumer price index (both in 100·log points) and the 3-month Treasury-bill rate as the policy-rate proxy, committed here as data/macrodata.csv.
Model: a VAR with four lags; recursive (Cholesky) identification of a monetary policy shock under the timing assumption that output and prices do not react within the quarter, while the policy rate does. A Minnesota prior shrinks each variable toward a random walk.
Estimation: an independent Normal-inverse-Wishart Gibbs sampler (four chains, 12,000 retained draws), coded from scratch in NumPy; convergence checked with the Gelman–Rubin statistic, effective sample size, and trace plots; posterior impulse responses reported with 68% and 90% credible intervals.

Blog Post 10: What Makes a House Expensive? A Machine-Learning Workflow, Start to Finish

This post runs a complete machine-learning workflow on California housing data to ask two linked questions: how accurately can a model predict home prices, and what has it actually learned when it does. It compares a naive baseline and a linear-regression benchmark against two machine-learning models (random forest and gradient boosting), tunes the tree models with cross-validation that never touches the test set, evaluates all four out of sample, and then opens the winning model with permutation feature importance and partial-dependence plots.

The analysis is fully reproducible and runs offline: the dataset is committed to the repository, and every number and figure is generated from the code with a fixed random seed.

Where to find everything
blog/posts/post10/index.qmd has the code and the blog post.
blog/posts/post10/data/housing.csv is the committed dataset (read directly, no download).
The three figures are generated at render time into blog/posts/post10/index_files/.
How to run the analysis

Download the whole repository and open website2.Rproj in RStudio. You will need R, Quarto, and Python (this post uses Python chunks; Anaconda's base environment already has what is needed).

The post uses standard scientific-Python packages — numpy, pandas, matplotlib, and scikit-learn. If any is missing, install with:

bash
pip install scikit-learn pandas numpy matplotlib

Then open blog/posts/post10/index.qmd and click Render. Quarto runs the Python chunks, which read the local CSV, fit and tune the models, score them on a held-out test set, and draw the figures. The full render takes well under a minute.

Method and data
Data: the classic 1990 California census housing dataset (20,640 block groups), with median house value as the target and eight predictors including median income, house characteristics, latitude/longitude, and distance to the ocean. Source: the Hands-On Machine Learning dataset mirror of the StatLib California housing data, committed here as data/housing.csv.
Workflow: an 80/20 train/test split; median imputation for missing bedroom counts; standardisation + one-hot encoding (one-hot only for the tree models); hyperparameter tuning via 3-fold cross-validation on the training set only; out-of-sample evaluation with RMSE and R².
Interpretability: permutation feature importance (which features the model relies on) and partial-dependence plots (the shape of the income effect), plus a map of predicted price by location.
Blog Post 9: Can a Simpler Model Pick Better Stocks?

This experiment studies tree depth, not an added relative-market-momentum signal. It independently selects a shallow model on pre-2024 validation observations. Both model portfolios use equal weights to isolate stock ranking. The original model is reproduced with its features and settings, but its leaking split and portfolio evaluation are corrected for both models.

Where to find everything
article.html — the complete rendered English article, which opens and reads offline.
article.qmd (Quarto) and article.md (plain Markdown) — editable versions.
figures/ — figures; data/ — underlying data; code/ — new analysis code; results/ — computed results.
How to run the analysis

From the extracted folder:

Install R and the packages with: Rscript -e 'install.packages(c("dplyr","tidymodels","slider","xgboost","jsonlite"))'.
Run Rscript code/run_all.R. The included frozen CSV is sufficient; no account or API key is needed.
Run python code/verify.py (Python standard library only).
Install Matplotlib with python -m pip install -r requirements.txt, then run python code/figures.py and python code/write_article.py.
With Quarto installed, run quarto render article.qmd --to html. The output embeds its figures and opens offline. The downloadable source and CSV links need the extracted folder; the browser's internet access is needed only for external references.

Reference execution: R 4.6.2; xgboost 3.2.1.1; tidymodels 1.5.0; Python 3.14; Matplotlib 3.11.2. Exact R package details are in results/session_info.txt. Package upgrades can change numerical output.

Design and definitions
Price data: 95 course-selected stocks plus SPY, 1,218 trading sessions each, January 3, 2022 through November 9, 2026. Fields are symbol, date, open, high, low, close, volume and adjusted close, in USD. Provenance and input checksum are in data/provenance.json. Data were downloaded November 10, 2026 and frozen before this experiment. No prices from November 10 are used.
Predictor inputs match the supplied course model, including its inverse lagged-price ratio definitions. There is no relative-market-momentum feature. All lookbacks use data no later than the signal day's close. The order executes at the next close.
Target: adjusted close at t+20 divided by adjusted close at t+1 minus one (19 daily return intervals). This is the original forward target, not a calendar-month return.
Depth selection: candidates 1, 2, 3; lowest July–December 2023 validation RMSE wins, ties choose shallower. Early fitting uses only target end dates before July 1, 2023. Depth 5 is also evaluated on validation for reference, but cannot win the shallow-model selection. The final two models refit once on all eligible outcomes ending before January 1, 2024. Model settings otherwise stay fixed: 300 trees, learning rate .05, loss reduction 0, minimum node size 10, seed 123.
The first 126 sessions are lookback warm-up. Labels ending after available data are excluded. Final training has 33,725 rows, validation 10,070 rows, and testing 66,215 rows. Boundary dates and sample sizes are in results/audit.json.
Portfolio: first signal of each calendar month, buy ten top-ranked stocks at the next close and sell at t+20 close. Equal 10% weights; ties broken by ticker. These 34 windows do not overlap. The two benchmarks use precisely the same dates. Gains compound on exit; cash earns zero between windows. The window range is January 3, 2024 to October 29, 2026, shorter than the full date range of usable daily test signals.
Gross returns exclude costs. The optional 10 basis points (0.10%) per side scenario applies (1-.001)^2 * (1+gross_return)-1 to each fully funded entry/exit window for every strategy. It does not assume continuous SPY holding or tax treatment.
Limitations: fixed universe can create selection/survivorship bias; Yahoo history is retrospectively adjusted, not a point-in-time tape; fewer than three test years and overlapping daily targets mean the 66,215 observations are not independent experiments. No significance or live trading profitability claim is made.
Sources and classroom context
Instructor model on Penn Canvas; stock list and model settings are recorded in config.json. Original private source is not bundled.
Class game results announcement. Only a supplied aggregate (45 paired balances, 30 indicator wins) is described. No individual balances, names, or private classroom spreadsheets are included.
tidyquant Yahoo Finance documentation.
XGBoost tree-depth parameter.
Gu, Kelly and Xiu, Empirical Asset Pricing via Machine Learning.
Blog Post 8: What Does "95% Confident" Actually Mean? Inference by Simulation

This post uses simulation to explain statistical inference. It (1) builds a confidence interval by bootstrap resampling and shows the bootstrap distribution, (2) repeats the experiment many times to show that a 95% confidence interval contains the true parameter about 95% of the time, and (3) simulates the distribution of a test statistic under a null hypothesis to make the rejection region and p-value visible. The first figure is interactive (a slider varies the sample size).

The analysis is fully self-contained: the population and every sample are simulated in code with a fixed random seed, so there is no external data to download and every number and figure reproduces exactly.

Where to find everything
blog/posts/post8/index.qmd has the code and the blog post.
The figures (one interactive Plotly, two static ggplot) are generated at render time into blog/posts/post8/index_files/.
How to run the analysis

Download the whole repository and open website2.Rproj in RStudio. You will need R and Quarto installed.

Install the packages if needed:

r
install.packages(c("dplyr", "tidyr", "ggplot2", "scales", "plotly"))

Then open blog/posts/post8/index.qmd and click Render.

Method

A right-skewed "household income" population is simulated as a lognormal distribution, so its true mean is known. Confidence intervals use the bootstrap (percentile method); coverage is checked by repeating the sampling many times; the hypothesis test simulates the sampling distribution of the mean under the null by recentering the sample on the claimed value and bootstrapping it. The p-value is the share of simulated means at least as far from the claim as the observed mean.

Blog Post 7: When Inflation Came, Which Central Banks Were Caught Behind?

For this post I used central bank policy rates and consumer-price inflation to ask a concrete question: as inflation surged in 2021–2023, which central banks kept their policy rate ahead of inflation and which fell "behind the curve" (a negative real rate), and how fast did they catch up? The answer is about movement over time, so it is told with an interactive Plotly chart (a year slider) rather than a static image.

The data are pulled programmatically from source and then cached, so the analysis is fully reproducible from the saved files.

Where to find everything
blog/posts/post7/index.qmd has the code and the blog post.
blog/posts/post7/data/bis_cbpol.csv — cached central bank policy rates (downloaded on first render).
blog/posts/post7/data/wdi_inflation.csv — cached World Bank inflation series (downloaded on first render).
The two interactive figures are generated at render time into blog/posts/post7/index_files/.
How to run the analysis

Download the whole repository and open website2.Rproj in RStudio. You will need R and Quarto installed.

If you have not installed the packages yet, run this in the R Console:

r
install.packages(c("readr", "dplyr", "tidyr", "stringr", "plotly", "WDI", "here", "htmlwidgets"))

Then open blog/posts/post7/index.qmd and click Render. On the first render the code downloads both datasets and saves them to data/; on every later render it reads those saved copies, so results are reproducible offline. To re-pull fresh data, set refresh <- TRUE in the code.

Data sources
Central bank policy rates — Bank for International Settlements, dataset WS_CBPOL, downloaded as the bulk CSV from https://data.bis.org/static/bulk/WS_CBPOL_csv_flat.zip. Each country's year-end rate is used.
Inflation — World Bank, consumer prices annual % (FP.CPI.TOTL.ZG), read through the WDI R package.

The core transformation is the real policy rate = policy rate − inflation. A country is "behind the curve" when this is negative (its policy rate is below inflation). A few hyperinflation economies are kept off the 0–20% display scale for readability.

Blog Post 6: Like Parent, Like Child — Measuring Economic Mobility with SQL in Python

A tutorial that matches parents to children with SQL (in Python), estimates the intergenerational elasticity of income (IGE), and shows why one year of income understates it while a multi-year average recovers it. The data are simulated with a known true IGE of 0.40, so the method's accuracy is visible directly.

The analysis is fully self-contained: the panel is simulated in code with a fixed random seed, so there is no external data to download and every number reproduces exactly.

Where to find everything
blog/posts/post6/index.qmd has the code and the blog post.
The two figures are generated at render time into blog/posts/post6/index_files/.
How to run the analysis

Download the whole repository and open website2.Rproj in RStudio. You will need R, Quarto, and Python (this post uses Python chunks; Anaconda's base environment already has what is needed).

The post uses only standard scientific-Python packages — numpy, pandas, matplotlib, and the built-in sqlite3. If a render complains that Jupyter is missing, run once in a terminal:

bash
pip install jupyter

Then open blog/posts/post6/index.qmd and click Render. Quarto runs the Python chunks, which simulate the panel, match parents to children with SQL, estimate the IGE, and draw the figures.

Method and data

The data are simulated: for each of 4,000 families a parent and a child are given a permanent (lifetime) income, linked by a true IGE of 0.40, plus year-to-year transitory noise. Parent–child matching uses sqlite3 (SELECT, JOIN ... ON family_id, GROUP BY, AVG); the IGE is the slope of a regression of child log income on parent log income, estimated with numpy.

Blog Post 5: Where Is America's Money? The Geography of Household Income

This post maps median household income by U.S. county to ask whether America's income geography is mostly a story of rich states versus poor states, or of divisions inside them. The central figure is a county choropleth; a within- vs between-state variance split shows most of the income gap is local.

Where to find everything
blog/posts/post5/index.qmd has the code and the blog post.
blog/posts/post5/data/county_income.rds — cached county income + geometry (created on first render).
The map is generated at render time into blog/posts/post5/index_files/.
How to run the analysis

Download the whole repository and open website2.Rproj in RStudio. You will need R and Quarto installed.

Install the packages if needed:

r
install.packages(c("tidycensus", "dplyr", "stringr", "ggplot2", "scales", "sf", "here"))

One-time Census API key (free, instant): request one at https://api.census.gov/data/key_signup.html, then in the R Console run census_api_key("YOUR_KEY", install = TRUE) and restart R. This is only needed to pull the data the first time.

Then open blog/posts/post5/index.qmd and click Render. The first render pulls from the Census API and caches data/county_income.rds; later renders read that cache, so reproducing the map needs no key. Set refresh <- TRUE to re-pull fresh data.

Data sources

U.S. Census Bureau, American Community Survey 2018–2022 five-year estimates, median household income (table B19013), retrieved with the tidycensus R package, which also supplies county boundaries. Alaska and Hawaii are repositioned with shift_geometry() for a national view.

Blog Post 4: The Burger Standard — What a Hamburger Says About Cheap and Dear Currencies

For this post I used The Economist's Big Mac Index to ask which currencies a hamburger calls cheap or expensive against the US dollar — and whether that verdict survives once you account for how rich each country is. An exchange rate alone can't tell you if a currency is cheap; the Big Mac index answers it by comparing the price of the same burger across countries (a simple form of purchasing-power parity). The post builds the answer in three figures: a cheap-to-dear ranking, an income correction (the Balassa-Samuelson effect), and the Japanese yen's 25-year slide.

The data are pulled programmatically from the official repository and then cached, so the analysis is fully reproducible from the saved snapshot.

Where to find everything
blog/posts/post4/index.qmd has the code and the blog post.
blog/posts/post4/data/big-mac-full-index.csv is the cached snapshot of the dataset (downloaded automatically on first render).
The three figures are generated at render time into blog/posts/post4/index_files/.
How to run the analysis

Download the whole repository and open website2.Rproj in RStudio. You will need R and Quarto installed (Quarto ships with recent RStudio).

If you have not installed the packages yet, run this in the R Console:

r
install.packages(c("readr", "dplyr", "tidyr", "stringr", "ggplot2", "scales", "knitr", "here"))

Then open blog/posts/post4/index.qmd and click Render. On the first render the code downloads the dataset from the URL below and saves it to data/; on every later render it reads that saved copy, so results are reproducible offline. To re-pull fresh data, set refresh <- TRUE in the code.

Data sources
The Economist, Big Mac Index — TheEconomist/big-mac-data on GitHub (MIT-licensed), read directly from its raw CSV: https://raw.githubusercontent.com/TheEconomist/big-mac-data/master/output-data/big-mac-full-index.csv
Exchange rates and GDP-per-capita figures are those bundled in the dataset.

The core transformation computes each currency's over/under-valuation as (Big Mac price in USD) / (US Big Mac price) − 1, which reproduces the Economist's raw index; the GDP-adjusted index corrects for income using the relationship shown in Figure 2.

Blog Post 3: Did Paychecks Keep Up? Real Wages Through the 2021–2024 Inflation Shock

For this post I used IPUMS Current Population Survey (CPS) microdata to ask whether American workers' pay actually kept up with inflation during the 2021–2024 price surge. Nominal pay rose the whole time, but what matters is whether it beat prices — so I compute inflation-adjusted (real) hourly wages and look at them three ways: overall, by education, and across the wage distribution.

Where to find everything
blog/posts/post3/index.qmd has the code and the blog post.
blog/posts/post3/data/cps_00001.csv.gz is the IPUMS CPS extract (kept compressed; the code reads it directly).
The three figures and the percentile table are generated at render time into blog/posts/post3/index_files/.
How to run the analysis

Download the whole repository and open website2.Rproj in RStudio. You will need R and Quarto installed (Quarto ships with recent RStudio).

If you have not installed the packages yet, run this in the R Console:

r
install.packages(c("readr", "dplyr", "tidyr", "stringr", "forcats", "ggplot2", "scales", "knitr", "here"))

Then open blog/posts/post3/index.qmd and click Render. The code reads the saved CPS extract, applies the sampling weights, deflates wages to 2024 dollars, and recreates the figures, table, and post — no internet connection or IPUMS account needed.

Data sources
IPUMS CPS (Flood et al.), Annual Social and Economic Supplement (ASEC), survey years 2019 and 2021–2025 (income years 2018 and 2020–2024). Population statistics use the ASEC person weight ASECWT.
BLS Consumer Price Index (CPI-U, series CUUR0000SA0, annual average) for the inflation adjustment; annual index values are hard-coded in index.qmd with their source noted.

Hourly wage is computed as INCWAGE / (WKSWORK1 × UHRSWORKLY) for prime-age (25–64) workers with positive wages, weeks, and hours.

Blog Post 2: What Is the Market Talking About?

For this post I used R to scrape financial-news headlines from public RSS feeds (CNBC, Bloomberg, and MarketWatch) and turn them into two things: which themes the market is talking about most right now, and whether the coverage of each theme leans positive or negative. Every trading morning there is a wall of financial news that people read by gut, so I wanted to see whether that "morning scan" could be turned into a single repeatable number instead of a feeling.

I saved a snapshot of the headlines the day I collected them, because news changes by the minute. This lets someone else repeat the analysis using the exact same headlines I used, even after the live feeds have moved on.

Where to find everything

Open website2.Rproj at the top of the repository. The relevant files are:

blog/posts/post2/index.qmd has the code and the blog post.
data/raw/headlines.csv is the saved snapshot of the headlines I used.
data/loughran_lexicon.csv is the saved Loughran-McDonald sentiment dictionary, so no download is needed to reproduce the scores.
blog/posts/post2/index.html is the rendered post.
The figures are generated at render time into blog/posts/post2/index_files/, and the summary table is generated inline in the post.

(The data and the dictionary live in the repo-level data/ folder because the code uses the here package to locate them from the project root.)

How to run the analysis

Download the whole repository and open website2.Rproj in RStudio. You will need R and Quarto installed (Quarto ships with recent versions of RStudio).

If you have not installed the packages yet, run this in the R Console:

r
install.packages(c("here", "rvest", "tidyverse", "tidytext", "textdata", "knitr"))

Then open blog/posts/post2/index.qmd, leave refresh <- FALSE, and click Render. The code will use the saved snapshot and the saved dictionary to recreate the cleaned data, figures, table, and blog post — no internet connection needed, and the numbers will match those discussed in my post.

To collect a newer set of listings, change refresh to TRUE. The code will then scrape the live feeds again, and the results may differ from those discussed in my original post because the news will have changed.

Data sources

Public RSS feeds — the machine-readable feeds these outlets publish specifically for programs to subscribe to. No logins, paywalls, or CAPTCHAs are involved, and the code pauses one second between requests so it never stresses a server:

CNBC — Top News, Markets, Finance
Bloomberg — Markets, Business, Technology
MarketWatch — Top Stories

Sentiment scoring uses the Loughran-McDonald financial dictionary via the tidytext package.
