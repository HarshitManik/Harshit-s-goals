---


---

<h1 id="the-strategic-re-engineering-blueprint-quant-research-internship-roadmap">THE STRATEGIC RE-ENGINEERING BLUEPRINT: QUANT RESEARCH INTERNSHIP ROADMAP</h1>
<p><strong>Target Candidate Profile Transition:</strong> From Pure AI/ML Engineer <span class="katex--inline"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo>→</mo></mrow><annotation encoding="application/x-tex">\rightarrow</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut" style="height: 0.36687em; vertical-align: 0em;"></span><span class="mrel">→</span></span></span></span></span> Intraday Quantitative Researcher</p>
<h2 id="strategic-gap-analysis">1. STRATEGIC GAP ANALYSIS</h2>
<p>To bridge the gap between your current engineering-heavy profile and the world-class quantitative research profile you are building toward, we must aggressively target three core structural areas:</p>
<ul>
<li>
<p><strong>The Volatility &amp; Pricing Gap:</strong> Moving from directional price prediction (standard ML) to an understanding of option surfaces, mathematical regimes, and derivative pricing mechanics.</p>
</li>
<li>
<p><strong>The Institutional Awareness Gap:</strong> Eliminating retail trading language (“high percentage returns”) and replacing it with rigorous institutional metrics: execution decay, liquidity constraints, and statistical validation.</p>
</li>
<li>
<p><strong>The Scale Gap:</strong> Leveraging your existing big-data and AI pipeline strengths, but pointing them directly at financial market microstructure instead of generic datasets.</p>
</li>
</ul>
<h2 id="the-tactical-bridge-capstone-project">2. THE TACTICAL BRIDGE CAPSTONE PROJECT</h2>
<h3 id="project-title-intraday-statistical-arbitrage--volatility-regime-engine">Project Title: Intraday Statistical Arbitrage &amp; Volatility Regime Engine</h3>
<p>This project is engineered to serve as your ultimate portfolio centerpiece. It is designed to be highly realistic and achievable within a 90-day timeline while explicitly flashing heavy quantitative finance signals alongside your production software capabilities.</p>
<h3 id="system-architecture">System Architecture</h3>
<pre><code>[L2/L3 Order Book Data Stream] ---&gt; [Transformer Factor Extractor] ---&gt; [Vol Regime Switch (HMM)] ---&gt; [Execution Vector System]

</code></pre>
<h3 id="module-breakdown">Module Breakdown</h3>
<h4 id="a.-microstructure-ingestion-layer-python-fastapi-websockets">A. Microstructure Ingestion Layer (Python, FastAPI, Websockets)</h4>
<ul>
<li>
<p>Build an asynchronous data ingestion pipeline connecting directly to exchange websockets (e.g., CoinDCX or Binance APIs).</p>
</li>
<li>
<p>Stream real-time <strong>L2/L3 Order Book</strong> updates and compute rolling high-frequency features: <em>Order Book Imbalance (OBI)</em>, <em>Bid-Ask Spread Volatility</em>, and <em>Micro-price deviations</em>.</p>
</li>
</ul>
<h4 id="b.-statistical-core--machine-learning-layer-pytorch">B. Statistical Core &amp; Machine Learning Layer (PyTorch)</h4>
<ul>
<li>
<p>Implement a <strong>Lightweight Transformer Encoder</strong> to predict short-term (e.g., 5-minute ahead) mid-price movements using the computed order book features.</p>
</li>
<li>
<p><strong>The Quant Signal:</strong> Introduce a rolling <strong>Volatility-Regime Switch via a Hidden Markov Model (HMM)</strong> or a <strong>GARCH(1,1)</strong> process. This layer dynamically shifts your trading rules based on whether the market is in a low-volatility mean-reverting state or a high-volatility momentum breakout state.</p>
</li>
</ul>
<h4 id="c.-institutional-risk--backtesting-layer-pandas-numpy">C. Institutional Risk &amp; Backtesting Layer (Pandas, NumPy)</h4>
<ul>
<li>
<p>Write a custom, vectorized backtesting framework completely from scratch (avoiding slow, generic backtesting libraries).</p>
</li>
<li>
<p>Incorporate realistic execution constraints: full transaction costs (bid-ask spread penalties), fixed slippage parameters, and strict position limits.</p>
</li>
<li>
<p><strong>Output Metrics:</strong> Compute parametric <strong>Value at Risk (VaR)</strong>, <strong>Expected Shortfall (ES)</strong>, Maximum Drawdown, and rolling Sharpe/Sortino ratios.</p>
</li>
</ul>
<h2 id="the-90-day-technical-roadmap">3. THE 90-DAY TECHNICAL ROADMAP</h2>
<h3 id="phase-1-foundations--market-microstructure-days-1–30">Phase 1: Foundations &amp; Market Microstructure (Days 1–30)</h3>
<ul>
<li>
<p><strong>The Math:</strong> Complete Lectures 1–20 of <strong>Harvard Stat 110</strong>. Master Conditional Probability, Expectation, Covariance matrices, and joint distributions. This is mandatory for passing automated tech screens.</p>
</li>
<li>
<p><strong>The Markets:</strong> Read Chapters 1–8 of Larry Harris’s <em>Trading and Exchanges</em>. Understand exactly how order books function, how market makers manage inventory risk, and what causes adverse selection.</p>
</li>
<li>
<p><strong>The Code:</strong> Elevate your SQL score from a 2/10 to a production level. Complete <strong>SQLBolt</strong> and the first 30 problems of <strong>LeetCode SQL 50</strong> (focusing on Joins, Window Functions, and CTEs).</p>
</li>
</ul>
<h3 id="phase-2-building-the-capstone-portfolio-piece-days-31–60">Phase 2: Building the Capstone Portfolio Piece (Days 31–60)</h3>
<ul>
<li>
<p><strong>The Development:</strong> Dedicate these 4 weeks exclusively to building the <em>Intraday Statistical Arbitrage &amp; Volatility Engine</em> outlined in Section 2.</p>
</li>
<li>
<p><strong>The Polish:</strong> Document this project cleanly on GitHub. Write a deeply technical README explaining your mathematical and architectural choices (e.g., <em>“Why an HMM was utilized for volatility-regime filtering instead of a raw neural network”</em>).</p>
</li>
<li>
<p><strong>The Resume Signal:</strong> Join the <strong>WorldQuant BRAIN</strong> platform. Spend an hour a day translating your statistical ideas into expression alphas to hit your initial research consultant milestones. This adds an immediate, verified brand name to your CV.</p>
</li>
</ul>
<h3 id="phase-3-the-quant-interview-sprint--positioning-days-61–90">Phase 3: The Quant Interview Sprint &amp; Positioning (Days 61–90)</h3>
<ul>
<li>
<p><strong>The Interview Bible:</strong> Master <strong>“The Green Book”</strong> (<em>A Practical Guide to Quantitative Finance Interviews</em> by Xinfeng Zhou). Work through every problem in the Probability, Combinatorics, and Linear Algebra sections.</p>
</li>
<li>
<p><strong>Brain Teasers:</strong> Practice 3 riddles every single day on <strong>Brainstellar</strong> to build rapid mental problem-solving patterns for live rounds.</p>
</li>
<li>
<p><strong>Resume Refactoring:</strong> Re-write your actual experience (your AI/ML intern roles and startup CTO background) to read like a quantitative researcher. Frame your work around <em>data pipeline optimization, statistical distribution analysis, and high-throughput time-series processing</em>.</p>
</li>
<li>
<p><strong>Targeted Outreach:</strong> Apply for 6-month internships. Target <strong>CoinDCX, Wright Research, and Quantiphi</strong> by reaching out directly to their Quant Leads or Market Operations managers on LinkedIn with a highly concise, 3-sentence note pitching your newly built Microstructure Engine.</p>
</li>
</ul>
<h2 id="concise-resource-index">4. CONCISE RESOURCE INDEX</h2>
<p><strong>Topic</strong></p>
<p><strong>Primary Learning Resource</strong></p>
<p><strong>Practical Focus</strong></p>
<p><strong>Probability &amp; Stats</strong></p>
<p><a href="https://www.google.com/search?q=https://www.youtube.com/playlist%3Flist%3DPL2SOU6vxJW800_X67g6MWf95zS9S3S8-M">Harvard Stat 110 (YouTube)</a></p>
<p>Conditional Probability, Expectations, PMFs/PDFs.</p>
<p><strong>Time Series</strong></p>
<p><a href="https://www.google.com/search?q=https://www.youtube.com/user/ritvikmath">ritvikmath (YouTube)</a></p>
<p>Stationarity, GARCH, and ARIMA modeling intuition.</p>
<p><strong>Microstructure</strong></p>
<p><em>Trading and Exchanges</em> (Larry Harris)</p>
<p>Order Books, Liquidity, Bid-Ask Spreads, Adverse Selection.</p>
<p><strong>Brain Teasers</strong></p>
<p><a href="https://brainstellar.com/">Brainstellar (Website)</a></p>
<p>Discrete and Logic riddles up to Level 3.</p>
<p><strong>SQL Masterclass</strong></p>
<p><a href="https://leetcode.com/studyplan/top-sql-50/">LeetCode SQL 50</a></p>
<p>Windows functions, CTEs, complex aggregations.z</p>

