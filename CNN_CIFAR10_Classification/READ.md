# Power Plant Energy Output Prediction (ANN)

A PyTorch Artificial Neural Network (ANN) that predicts the electrical energy output of a Combined Cycle Power Plant from 4 environmental readings.

## Goal
Predict the net hourly electrical energy output (**PE**) using:
- Ambient Temperature (**AT**)
- Exhaust Vacuum (**V**)
- Ambient Pressure (**AP**)
- Relative Humidity (**RH**)

## How It Works
- **Split & scale:** Train-test split followed by `StandardScaler` so all 4 features are on the same scale.
- **Data setup:** Converted to PyTorch tensors and loaded in mini-batches with `DataLoader`.
- **Model:** Simple feedforward ANN with ReLU activations:
  `Input (4) → Linear (6) + ReLU → Linear (6) + ReLU → Output (1)`
- **Training:** Mean Squared Error (`MSE`) loss with the `Adam` optimizer, tracking validation loss and saving the best checkpoint (`best_model.pt`).

## Results

| Metric | Value |
|---|---|
| Training MSE | `19.51` |
| Testing MSE | `17.82` |
| R² Score | `0.9377` |

The model explains about **93.8%** of the variance in power output. Because the training and testing MSE are very close, it generalizes well without overfitting.

## Files
- `Power_Plant_ANN_Regression.ipynb` — Full notebook with training and plots
- `power_plant_dataset.csv` — Dataset
- `best_model.pt` — Saved best model weights

## Tools Used
`Python` · `PyTorch` · `Pandas` · `NumPy` · `Scikit-learn` · `Matplotlib`
