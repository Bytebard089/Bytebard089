# Isha Tomar

I'm a computer science and data science student who works on recommendation, causal inference and forecasting problems. I care most about whether a result holds up, so I score my main projects on held-out data, compare them with simple baselines and write down their limits.

I'm looking for data science and applied scientist internships.

## Selected work

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/Bytebard089/two-stage-recsys"><img src="https://raw.githubusercontent.com/Bytebard089/two-stage-recsys/main/reports/figures/demo.gif" alt="Demo: 150 candidate products are pulled from the catalogue, then the ranker's top 10 are shown with reasons"></a>

### [Two-stage recommender](https://github.com/Bytebard089/two-stage-recsys)

Picks 10 of 25,612 Amazon products for each shopper. A PyTorch two-tower model finds candidates and LightGBM ranks them. On 13,963 shoppers in a later year, it doubled the ranking quality (NDCG@10) of the best single method, from 0.013 to 0.026.

[Live demo](https://two-stage-recsys.streamlit.app) · [Results](https://github.com/Bytebard089/two-stage-recsys/blob/main/reports/results.md)

</td>
<td width="50%" valign="top">

<a href="https://github.com/Bytebard089/criteo-uplift"><img src="https://raw.githubusercontent.com/Bytebard089/criteo-uplift/main/reports/figures/demo.gif" alt="Demo: moving the ad budget re-targets a crowd of users and moves each model along its curve"></a>

### [Ad uplift modelling](https://github.com/Bytebard089/criteo-uplift)

Finds the people an ad actually persuades, using Criteo's experiment on 14 million users. With budget for 20% of users, the best model earns 4.6 times the extra visits of random targeting. The plain A/B comparison overstated the ad's effect by 42%.

[Live demo](https://criteo-uplift.streamlit.app) · [Results](https://github.com/Bytebard089/criteo-uplift/blob/main/reports/results.md)

</td>
</tr>
</table>

### [Jet engine life prediction](https://github.com/vks-g/cmapss-rul-hybrid) (team of five)

Predicts how many cycles a turbofan engine has left, on NASA's C-MAPSS data. I built the machine learning baselines, the degradation features and the ablation study, and ran the final comparison on the official test set ([pull request](https://github.com/vks-g/cmapss-rul-hybrid/pull/112)). The best hybrid reached an RMSE of 15.2 cycles against 15.7 for XGBoost, a gap too small to call a win.

### [Scam Shield](https://github.com/Bytebard089/ai-public-safety-platform)

Scores messages for signs of "digital arrest" scams, where callers pose as police to extort money. On 238 synthetic test transcripts it raised no false alarms and caught 77% of the scams. [Live demo](https://ai-public-safety-platform-nine.vercel.app)

## Competitions

- **[Kaggle](https://www.kaggle.com/aarohi20) bronze medal**: 365th of 4,186 teams in AI Agent Security, a featured code competition
- **Amazon ML Challenge 2026**: matched business records across three noisy sources, as part of a team

## Tools

Python, SQL (DuckDB), PyTorch, LightGBM, XGBoost, scikit-learn, EconML, Streamlit, FastAPI, pytest
