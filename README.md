# Neural Network Notebooks Portfolio

Cleaned and corrected neural-network notebooks by **Tohidul Islam Tareq, BSc Computer Science and Artificial Intelligence**.

This repository contains separate Jupyter notebooks for classic scikit-learn MLP examples and PyTorch neural-network models. The notebooks were prepared for portfolio/CV use and include fixes for common runtime issues such as missing local folders, deprecated PyTorch arguments, unavailable online datasets, and incorrect model evaluation calls.

## Notebooks

| File | Topic |
|---|---|
| `notebooks/01_sklearn_regression_classification.ipynb` | MLP regression and binary classification with scikit-learn |
| `notebooks/02_multiclass_neural_net_sklearn.ipynb` | Multiclass MLP classification with scikit-learn |
| `notebooks/03_pytorch_nn_mnist.ipynb` | Fully connected PyTorch neural network for MNIST |
| `notebooks/04_pytorch_cnn_mnist.ipynb` | PyTorch CNN for MNIST |
| `notebooks/05_pytorch_rnn_time_series_flight.ipynb` | RNN time-series forecasting |
| `notebooks/06_pytorch_lstm_time_series_flight.ipynb` | LSTM time-series forecasting |
| `notebooks/07_pytorch_lstm_stock_price.ipynb` | LSTM stock-price forecasting |

## How to run

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate

pip install -r requirements.txt
jupyter notebook
```

Then open the notebooks from the `notebooks/` folder.

## Notes

- The PyTorch notebooks automatically use CUDA when a compatible GPU is available.
- `models/` and `data/` folders are created/used by the notebooks.
- The stock notebook can use a local CSV file named `data/IBM_2006-01-01_to_2018-01-01.csv`. If the file is not present, it uses a deterministic synthetic stock-like dataset so the notebook still runs.
- The flight notebooks include an embedded fallback for the airline passenger series if `seaborn.load_dataset("flights")` is unavailable.
- The multiclass notebook tries to load the Stanford vowel dataset and falls back to scikit-learn's wine dataset if internet access is unavailable.

## Author

Tohidul Islam Tareq, BSc Computer Science and Artificial Intelligence
