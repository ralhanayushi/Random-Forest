 Random Forest Gold Price Prediction

Overview:
Gold price forecasting using Random Forest, compared with other financial indicators.

Algorithm & Tools:
Algorithm: Random Forest Regressor (100 trees).

Libraries:
pandas, numpy, scikit-learn, matplotlib, seaborn.

Data:
Features: SPX, USO, SLV, EUR/USD; target: GLD.

Dataset:
2,290 samples.

Performance:
R² score (Test): 0.99

How It Works:
Data is cleaned, feature correlations and descriptive stats are computed.

Train/Test split (80/20).
Random Forest model is trained to predict GLD.
Predicted vs actual plots are generated.
Metrics (R² score) are printed.
