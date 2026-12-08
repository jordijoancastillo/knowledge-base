# Quantitative Research Workflow

## 1. Research philosophy

The objective of quantitative research is to identify statistically credible, economically meaningful and practically executable trading opportunities.

A profitable historical backtest does not establish the existence of a persistent trading edge.

Research must prioritize:

- Mathematical correctness
- Statistical rigor
- Data quality
- Economic intuition
- Reproducibility
- Realistic execution assumptions
- Risk-adjusted performance
- Robustness across market regimes
- Operational feasibility

Distinguish between discovering a pattern and establishing a tradeable strategy.

## 2. Research lifecycle

    Hypothesis
        ↓
    Data acquisition
        ↓
    Data validation
        ↓
    Exploratory analysis
        ↓
    Signal construction
        ↓
    Portfolio construction
        ↓
    Backtesting
        ↓
    Statistical validation
        ↓
    Robustness testing
        ↓
    Paper trading
        ↓
    Production assessment
        ↓
    Monitoring

Every stage should produce documented and reproducible outputs.

A strategy can be rejected at any stage.

## 3. Default technology stack

| Tool | Purpose |
|---|---|
| Python | Primary research language |
| uv | Environment and dependency management |
| NumPy | Numerical computations and linear algebra |
| Polars | High-performance data processing |
| Pandas | Financial analysis and interoperability |
| SciPy | Scientific computing and optimization |
| Statsmodels | Econometrics and statistical modelling |
| Scikit-learn | Machine learning and PCA |
| DuckDB | Analytical SQL |
| PyArrow | Arrow and Parquet integration |
| Parquet | Columnar data storage |
| Matplotlib | Scientific visualization |
| Plotly | Interactive visualization |
| Jupyter | Exploratory research |
| Pytest | Numerical and regression tests |
| Ruff | Code quality |
| Git | Research version control |
| IBKR | Broker integration and paper trading |
| Azure | Remote execution infrastructure |

Install only the dependencies required by each research project.

## 4. Hypothesis formulation

Every strategy should begin with a written hypothesis.

Document:

- Research question
- Expected market inefficiency
- Economic or behavioral explanation
- Target instruments
- Expected holding period
- Expected source of return
- Expected risks
- Conditions under which the hypothesis should fail
- Criteria for accepting or rejecting the hypothesis

### Example: overnight equity strategy

Hypothesis:

Certain equity returns exhibit persistent behavior between the closing auction and the following opening auction.

Potential explanations:

- Overnight risk premium
- Institutional positioning
- Liquidity asymmetry
- Information arrival outside trading hours
- Investor behavioral patterns

Research questions:

- Is the effect persistent across instruments?
- Is it concentrated in particular stocks?
- Does it survive transaction costs?
- Is it explained by market or sector exposure?
- Can factor-neutral portfolios improve risk-adjusted returns?
- Does the effect persist out of sample?

Do not optimize parameters before defining the underlying research question.

## 5. Research project structure

    strategy-name/
    ├── src/
    │   └── strategy_name/
    │       ├── data/
    │       ├── features/
    │       ├── signals/
    │       ├── portfolio/
    │       ├── backtesting/
    │       ├── execution/
    │       └── analytics/
    ├── notebooks/
    ├── tests/
    ├── config/
    ├── scripts/
    ├── experiments/
    ├── reports/
    ├── outputs/
    ├── docs/
    ├── AGENTS.md
    ├── CLAUDE.md
    ├── pyproject.toml
    ├── uv.lock
    ├── .gitignore
    └── README.md

Use a simpler structure for early-stage experiments.

Do not create modules without a defined responsibility.

Keep notebooks separate from reusable strategy implementations.

## 6. Data acquisition

Potential data categories:

| Category | Examples |
|---|---|
| Market prices | Open, high, low, close |
| Intraday prices | Minute bars, trades |
| Quotes | Bid, ask, quoted sizes |
| Volume | Trading volume and liquidity |
| Corporate actions | Dividends, splits |
| Reference data | Symbols, exchanges, currencies |
| Trading calendars | Holidays, session hours |
| Fundamentals | Financial statements |
| Macro data | Rates, inflation, economic releases |
| Alternative data | News, sentiment, external datasets |

For each source record:

- Provider
- Acquisition date
- Historical coverage
- Frequency
- Time zone
- Adjustment methodology
- Licensing restrictions
- Known limitations
- Update frequency
- Data version

Raw data should be preserved whenever practical.

Verify whether the data license permits sharing and centralized storage.

## 7. Centralized data architecture

Avoid downloading and storing identical datasets independently for every strategy.

Preferred architecture:

    External data providers
            ↓
    Data ingestion
            ↓
    Immutable raw data
            ↓
    Validation and normalization
            ↓
    Shared analytical datasets
            ↓
    Data access layer
            ↓
    Independent research strategies

Recommended storage:

- Parquet for large analytical datasets.
- DuckDB for local analytical queries.
- Polars for transformations.
- Shared storage for common historical data.

Keep strategy-specific features and model outputs separate from original market data.

A centralized Bluegrey data repository should expose consistent schemas and documented data contracts.

## 8. Data validation

Before performing research, verify:

- Missing timestamps
- Duplicate records
- Invalid prices
- Negative or inconsistent volumes
- Incorrect time zones
- Trading calendar alignment
- Corporate actions
- Symbol changes
- Delisted instruments
- Suspended instruments
- Stale quotes
- Unexpected outliers
- Adjusted versus unadjusted prices
- Historical index membership

Never silently replace missing market prices with zero.

Distinguish missing observations from legitimate non-trading periods.

Validate opening and closing auction prices against the intended execution methodology.

For overnight research, verify that each closing price is matched with the correct subsequent trading session.

## 9. Return definitions

### Simple return

    r_t = P_t / P_(t-1) - 1

### Logarithmic return

    g_t = ln(P_t / P_(t-1))

Simple returns compound multiplicatively.

Logarithmic returns aggregate additively over time for the same asset.

### Overnight return

    r_overnight,t = Open_t / Close_(t-1) - 1

### Intraday return

    r_intraday,t = Close_t / Open_t - 1

### Close-to-close return

    r_daily,t = Close_t / Close_(t-1) - 1

When prices use consistent adjustment conventions:

    1 + r_daily = (1 + r_overnight) × (1 + r_intraday)

Do not add simple overnight and intraday returns when exact compounding is required.

For actual trading returns, incorporate dividends, corporate actions, currency effects and execution costs where applicable.

## 10. Exploratory data analysis

Investigate:

- Return distributions
- Mean and median returns
- Volatility
- Skewness
- Kurtosis
- Autocorrelation
- Cross-sectional dispersion
- Correlation structure
- Missing observations
- Extreme events
- Liquidity patterns
- Seasonal effects
- Market regime dependence

Analyze results by:

- Instrument
- Sector
- Market capitalization
- Year
- Month
- Day of week
- Volatility regime
- Market direction
- Liquidity regime

Exploratory analysis generates hypotheses.

It does not constitute independent confirmation of those hypotheses.

## 11. Feature engineering

Potential features:

- Historical returns
- Momentum
- Mean reversion
- Realized volatility
- Relative strength
- Volume anomalies
- Cross-sectional rankings
- Market beta
- Sector exposure
- Residual returns
- Overnight gaps
- Liquidity measures
- Bid-ask spreads
- Fundamental characteristics

Every feature must have a documented information availability timestamp.

A signal calculated using information unavailable at the execution time introduces look-ahead bias.

Use point-in-time information.

Fit transformations using only the applicable training or historical estimation window.

## 12. Factor models

A general linear factor model:

    r_t = α + B f_t + ε_t

Where:

- r_t: vector of asset returns, dimension N × 1
- α: intercept vector, dimension N × 1
- B: factor loading matrix, dimension N × K
- f_t: factor returns, dimension K × 1
- ε_t: residual returns, dimension N × 1

Possible factors:

- Market
- Size
- Value
- Momentum
- Volatility
- Liquidity
- Sector
- Statistical latent factors

Factor models help distinguish:

- Systematic market exposure
- Common sources of return
- Idiosyncratic return components

A strategy with strong historical performance may simply be capturing an existing systematic risk premium.

## 13. Principal Component Analysis — PCA

Let X be a centered historical return matrix:

    X ∈ R^(T × N)

Where:

- T: number of observations
- N: number of assets

The sample covariance matrix is:

    Σ = XᵀX / (T - 1)

Dimensions:

    Σ ∈ R^(N × N)

Eigenvalue decomposition:

    Σ = VΛVᵀ

Where:

- V contains eigenvectors.
- Λ contains eigenvalues.
- Each eigenvector has N components.
- Each eigenvalue represents variance explained by its associated component.

The component scores are:

    F = XV

For the first K principal components:

    F_K = XV_K

The rank-K reconstruction is:

    X_K = F_K V_Kᵀ

Residual returns:

    E = X - X_K

Equivalently:

    E = X(I - V_K V_Kᵀ)

Potential applications:

- Identify dominant common risk factors.
- Remove systematic return components.
- Construct statistical arbitrage signals.
- Estimate residual volatility.
- Reduce dimensionality.
- Improve covariance estimation.
- Analyze portfolio risk concentration.

Important distinctions:

- Eigenvectors define component directions.
- Eigenvalues measure component variance.
- Eigenvalues are not portfolio weights.
- Covariance PCA and correlation PCA produce different results.
- The first principal component often resembles a market factor, but this must be verified.

### PCA validation requirements

- Estimate PCA using historical rolling or expanding windows.
- Do not fit PCA on the complete backtest dataset.
- Evaluate factor stability across time.
- Test different numbers of retained components.
- Examine eigenvalue concentration.
- Verify economic interpretation.
- Compare residual-based strategies against simple market-neutral benchmarks.
- Account for sign ambiguity of eigenvectors across estimation windows.

Removing the first principal component does not automatically produce a fully market-neutral or risk-neutral portfolio.

Residualizing historical returns is not equivalent to constructing an executable factor-neutral portfolio.

## 14. Signal construction

A signal transforms available information into a trading preference.

Potential signal types:

- Binary long or short
- Continuous scores
- Cross-sectional ranks
- Z-scores
- Residual-based signals
- Expected return estimates
- Classification probabilities

Document:

- Input features
- Estimation window
- Update frequency
- Signal availability time
- Entry criteria
- Exit criteria
- Holding period
- Missing-data behavior

Example standardized residual:

    z_i,t = (ε_i,t - μ_i,t) / σ_i,t

Estimate the mean and standard deviation using information available before execution.

Test whether standardization improves performance rather than assuming it does.

## 15. Portfolio construction

Signals are not portfolio weights.

Portfolio construction translates signals into executable allocations.

Potential approaches:

- Equal weighting
- Signal proportional weighting
- Rank-based weighting
- Inverse volatility weighting
- Minimum variance
- Mean-variance optimization
- Risk parity
- Factor-neutral optimization
- Constrained optimization

Portfolio expected return:

    E[R_p] = wᵀμ

Portfolio variance:

    Var(R_p) = wᵀΣw

Portfolio volatility:

    σ_p = sqrt(wᵀΣw)

Possible constraints:

- Maximum individual position
- Maximum sector exposure
- Gross exposure
- Net exposure
- Maximum leverage
- Liquidity limits
- Minimum trade size
- Turnover limits
- Factor exposure limits

Market-neutral dollar exposure:

    Σ w_i = 0

Gross exposure:

    Σ |w_i|

Factor-neutral exposure:

    Bᵀw = 0

Dollar neutrality does not guarantee factor neutrality.

Account for estimation uncertainty in expected returns and covariance matrices.

Consider covariance shrinkage when sample covariance estimates are unstable.

## 16. Backtesting architecture

Keep separate responsibilities:

    Historical data
          ↓
    Feature calculation
          ↓
    Signal generation
          ↓
    Portfolio target weights
          ↓
    Order generation
          ↓
    Execution simulation
          ↓
    Position accounting
          ↓
    Performance analytics

### Vectorized backtesting

Useful for:

- Initial hypothesis screening
- Large parameter studies
- Simple portfolio strategies
- Fast exploratory analysis

### Event-driven backtesting

Useful for:

- Order lifecycle simulation
- Realistic execution
- Position accounting
- Intraday strategies
- Complex trading rules
- Broker integration

Use a simple independent reference implementation to verify critical calculations.

A faster backtest is not useful if its execution assumptions are incorrect.

## 17. Execution modelling

Model:

- Bid-ask spread
- Commissions
- Slippage
- Exchange fees
- Market impact
- Partial fills
- Borrow costs
- Financing costs
- Currency conversion
- Trading taxes
- Order rejection
- Liquidity constraints

For opening and closing auction strategies:

- Understand applicable order types.
- Verify auction submission deadlines.
- Use information available before order submission.
- Distinguish auction prices from ordinary market prices.
- Model whether the intended order could have participated in the auction.

Do not assume that a strategy can observe the final closing price and then execute at that same price.

## 18. Transaction cost sensitivity

Test multiple cost scenarios.

Illustrative round-trip assumptions:

| Scenario | Transaction cost |
|---|---|
| Optimistic | 2 basis points |
| Base case | 5 basis points |
| Conservative | 10 basis points |
| Stress case | 20 basis points |

These are hypothetical scenarios, not actual broker cost estimates.

Actual assumptions must reflect the instrument, market, order type, broker and trade size.

Calculate break-even transaction costs.

Investigate the relationship between:

- Turnover
- Average trade return
- Liquidity
- Position size
- Net performance

A strategy with a small gross edge may become economically unviable after execution costs.

## 19. Performance metrics

| Metric | Purpose |
|---|---|
| Cumulative return | Total compounded performance |
| CAGR | Annualized compounded growth |
| Annualized volatility | Return variability |
| Sharpe ratio | Excess return per unit of volatility |
| Sortino ratio | Return relative to downside risk |
| Maximum drawdown | Largest peak-to-trough decline |
| Calmar ratio | CAGR relative to maximum drawdown |
| Win rate | Percentage of profitable trades |
| Profit factor | Gross profits divided by gross losses |
| Turnover | Trading activity |
| Average trade return | Typical trade profitability |
| Exposure | Capital and market participation |
| Tail risk | Extreme loss characteristics |

### Equity curve

    V_t = V_0 × ∏(1 + r_s)

### Drawdown

    DD_t = V_t / max(V_s, s ≤ t) - 1

### Maximum drawdown

    MDD = min(DD_t)

### Sharpe ratio

For periodic excess returns:

    SR = mean(r_excess) / std(r_excess)

Under suitable independence and stationarity assumptions:

    SR_annualized ≈ SR_periodic × sqrt(periods_per_year)

Adjust interpretation when returns exhibit autocorrelation, overlapping holding periods or irregular observations.

Calculate performance using the actual portfolio accounting methodology.

## 20. Benchmark selection

Compare the strategy against relevant alternatives:

- Buy and hold
- Market index
- Equal-weight portfolio
- Market-neutral portfolio
- Randomized signals
- Simple momentum
- Simple mean reversion
- Unconditional overnight exposure
- Risk-matched benchmark
- Existing Bluegrey strategies

A complex model should justify its complexity relative to simpler alternatives.

Analyze incremental performance, not merely standalone profitability.

## 21. Statistical validation

Potential methods:

- Confidence intervals
- Hypothesis testing
- Bootstrap resampling
- Block bootstrap
- Permutation tests
- HAC standard errors
- Multiple-testing corrections
- Deflated Sharpe ratio
- Probability of backtest overfitting

Respect dependence in financial data.

Avoid treating correlated assets or overlapping trades as independent observations.

Do not rely exclusively on a conventional p-value threshold.

Evaluate:

- Statistical significance
- Economic significance
- Sample size
- Estimation uncertainty
- Stability
- Selection bias

Document all significant research trials, including unsuccessful ones.

## 22. In-sample and out-of-sample validation

Use chronological partitions:

    Training → Validation → Final test

Example:

- Training: estimate models and parameters.
- Validation: select methodology.
- Final test: evaluate the locked strategy.

The final test period should remain untouched during model development.

If it is repeatedly inspected and used to modify the strategy, it is no longer genuinely out of sample.

Avoid random train-test splits for time-dependent financial strategies unless specifically justified.

For overlapping labels, consider purging overlapping observations and applying an appropriate embargo.

## 23. Walk-forward validation

Example:

    Train A → Test A
        Train B → Test B
            Train C → Test C

Potential approaches:

- Rolling estimation windows
- Expanding estimation windows
- Periodic recalibration

Rules:

- Refit models using available historical data only.
- Fit normalization and PCA within each estimation window.
- Apply learned parameters to subsequent unseen observations.
- Aggregate genuinely out-of-sample results.
- Include realistic recalibration and execution costs.

Document training window length, validation window length and retraining frequency.

## 24. Parameter optimization

Avoid selecting the single highest-performing historical parameter combination.

Prefer robust parameter regions.

Investigate:

- Sensitivity surfaces
- Neighboring parameter values
- Stability across periods
- Stability across instruments
- Stability after costs
- Complexity penalties

Record the complete parameter search.

Large-scale optimization increases the probability of discovering spurious patterns.

Use nested validation where appropriate.

Freeze the selected methodology before final evaluation.

## 25. Robustness testing

Test the strategy under:

- Higher transaction costs
- Increased slippage
- Delayed execution
- Reduced liquidity
- Missing data
- Different market regimes
- Different instruments
- Different time periods
- Different parameter values
- Removal of best-performing trades
- Removal of best-performing instruments
- Randomized signals
- Bootstrap scenarios
- Alternative data providers where available

Investigate concentration of returns.

A strategy may appear profitable because of a small number of exceptional observations.

Reject strategies whose performance depends excessively on fragile assumptions.

## 26. Common backtesting biases

| Bias | Description |
|---|---|
| Look-ahead bias | Using future information |
| Survivorship bias | Excluding failed or delisted assets |
| Data leakage | Information crossing estimation boundaries |
| Selection bias | Choosing favorable samples |
| Data snooping | Repeatedly testing the same data |
| Overfitting | Adapting to historical noise |
| Execution bias | Assuming unrealistic fills |
| Corporate action bias | Incorrect price adjustments |
| Benchmark bias | Selecting misleading comparisons |
| Reporting bias | Publishing successful experiments only |

Bias prevention should be implemented in the research architecture, not merely mentioned in the final report.

## 27. Combining strategies

Evaluate relationships between individual strategies:

- Return correlation
- Drawdown correlation
- Factor exposure
- Market regime dependence
- Instrument overlap
- Liquidity requirements
- Capital requirements
- Execution timing
- Operational dependencies

Low historical correlation alone does not establish reliable diversification.

Assess whether strategies become correlated during stressed market conditions.

Use covariance estimation and portfolio constraints to allocate capital across strategies.

Evaluate incremental portfolio contribution.

## 28. Experiment tracking

Each experiment should record:

- Experiment ID
- Date
- Git commit
- Hypothesis
- Dataset version
- Data coverage
- Universe
- Parameters
- Estimation methodology
- Execution assumptions
- Transaction costs
- Random seed
- Performance metrics
- Validation results
- Conclusions

Suggested structure:

    experiments/
    ├── experiment-001.yaml
    ├── experiment-002.yaml
    └── experiment-003.yaml

Store generated results in an appropriate artifact location.

Do not commit large datasets or unnecessary generated files to Git.

Record negative results to avoid repeating failed research.

## 29. Research report template

Every significant strategy should produce a research report.

Recommended sections:

1. Executive summary
2. Research hypothesis
3. Economic rationale
4. Data sources
5. Universe definition
6. Feature construction
7. Signal methodology
8. Portfolio construction
9. Execution assumptions
10. Backtesting methodology
11. Performance results
12. Benchmark comparison
13. Statistical validation
14. Out-of-sample results
15. Robustness tests
16. Risk analysis
17. Operational requirements
18. Limitations
19. Conclusion
20. Recommended next steps

The report should explain why a strategy works or fails, not merely present its best equity curve.

## 30. AI-assisted quantitative research

Use Codex and Claude Code to:

- Implement mathematical methods.
- Explore alternative models.
- Generate reference implementations.
- Write numerical tests.
- Audit data alignment.
- Review financial assumptions.
- Detect potential data leakage.
- Optimize measured bottlenecks.
- Produce research reports.

Require independent verification of:

- Mathematical formulas
- Matrix dimensions
- Eigenvalue decomposition
- Portfolio constraints
- Time alignment
- Signal availability
- Execution accounting
- Return compounding
- Performance annualization

For important calculations, compare multiple independent implementations.

Agreement between language models is not proof of mathematical correctness.

## 31. Paper trading

Before considering live deployment:

- Freeze the research methodology.
- Implement broker-compatible execution.
- Separate paper and live credentials.
- Configure position and order limits.
- Validate order generation.
- Validate position reconciliation.
- Compare expected and observed fills.
- Measure execution costs.
- Monitor data freshness.
- Test reconnect and failure behavior.

Paper trading should evaluate operational feasibility.

It does not fully reproduce live liquidity, market impact or execution quality.

## 32. Production readiness

Live deployment requires explicit human authorization and operational safeguards.

Minimum controls:

- Position limits
- Exposure limits
- Order size limits
- Duplicate order prevention
- Stale-data detection
- Connection monitoring
- Position reconciliation
- Error handling
- Kill switch
- Audit logging
- Credential isolation
- Recovery procedures
- Monitoring and alerts

Define acceptable losses, operational conditions and suspension criteria before deployment.

Never promote a strategy automatically from research to live trading.

## 33. Bluegrey research collaboration

For collaborative research:

- Maintain shared data standards.
- Use consistent return and risk definitions.
- Share validated analytical components.
- Version strategy implementations independently.
- Record research decisions.
- Review important mathematical implementations.
- Preserve experimental independence.
- Maintain separate paper trading configurations.
- Document common infrastructure.
- Evaluate strategy diversification at portfolio level.

The shared infrastructure should accelerate independent research without forcing every strategy into the same methodology.

## 34. Research decision framework

Classify every strategy:

| Status | Meaning |
|---|---|
| Idea | Initial hypothesis |
| Exploring | Preliminary research |
| Rejected | Insufficient evidence |
| Promising | Initial positive evidence |
| Validated | Predefined research criteria satisfied |
| Paper trading | Operational evaluation |
| Production candidate | Awaiting formal authorization |
| Live | Authorized production execution |
| Suspended | Temporarily disabled |
| Retired | Permanently discontinued |

Define transition criteria before promoting a strategy.

Avoid promoting a strategy solely because its recent performance is attractive.

## 35. Final research checklist

- [ ] Hypothesis documented
- [ ] Economic rationale established
- [ ] Data provenance documented
- [ ] Historical universe validated
- [ ] Corporate actions handled
- [ ] Time alignment verified
- [ ] Information availability verified
- [ ] Feature methodology documented
- [ ] Signal construction validated
- [ ] Portfolio constraints implemented
- [ ] Transaction costs included
- [ ] Execution assumptions realistic
- [ ] Numerical tests passed
- [ ] Benchmark comparison completed
- [ ] Statistical validation completed
- [ ] Out-of-sample validation completed
- [ ] Parameter sensitivity tested
- [ ] Robustness tests completed
- [ ] Research trials documented
- [ ] Risk exposures evaluated
- [ ] Research report completed
- [ ] Independent review completed
- [ ] Paper trading requirements defined
- [ ] Production authorization obtained if applicable

## 36. Recommended reading

- Marcos López de Prado — Advances in Financial Machine Learning
- Marcos López de Prado — Machine Learning for Asset Managers
- Ernest P. Chan — Quantitative Trading
- Ernest P. Chan — Algorithmic Trading
- Antti Ilmanen — Expected Returns
- John C. Hull — Options, Futures, and Other Derivatives
- Ruey S. Tsay — Analysis of Financial Time Series
- Richard Grinold and Ronald Kahn — Active Portfolio Management
- Larry Harris — Trading and Exchanges
- Trevor Hastie, Robert Tibshirani and Jerome Friedman — The Elements of Statistical Learning

## 37. Core principles

- Start with a hypothesis, not an optimization.
- Preserve point-in-time information.
- Understand the mathematics.
- Separate signals from portfolio construction.
- Separate research from execution.
- Prefer realistic assumptions.
- Validate against simple alternatives.
- Record every meaningful experiment.
- Protect the final out-of-sample evaluation.
- Investigate failure conditions.
- Reject fragile strategies.
- Keep research reproducible.
- Use independent validation.
- Require explicit authorization for live trading.

The objective is not to maximize historical performance.

The objective is to identify robust trading opportunities that remain economically meaningful under uncertainty and realistic execution conditions.
