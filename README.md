# Deep Learning Projects

My PyTorch deep learning projects covering ANNs, CNNs, RNNs, and GANs. Each folder has the notebook, dataset (where included), and a short README explaining what I built and the results.

## Projects

| Project | Architecture | Task | Main Result | Folder |
|---|---|---|---|---|
| **Date Fruit Classification** | ANN | Multi-class classification (7 date varieties) | `95.0%` test accuracy | [ANN_Date_Fruit_Classification](./ANN_Date_Fruit_Classification) |
| **Power Plant Energy Output** | ANN | Regression (energy output prediction) | R²: `0.9377` | [ANN_Power_Plant](./ANN_Power_Plant) |
| **CIFAR-10 Image Classification** | CNN | Image classification (10 classes) | `74.71%` test accuracy | [CNN_CIFAR10](./CNN_CIFAR10) |
| **IMDB Sentiment Analysis** | RNN | Binary sentiment classification (TF-IDF) | `82.85%` test accuracy | [RNN_IMDB](./RNN_IMDB) |
| **GAN Face Generation** | GAN | Generating 64×64 synthetic faces on CelebA | Trained Generator & Discriminator | [GAN](./GAN) |

## What I practiced here
- Building and training PyTorch models from scratch (`nn.Module`, custom training loops, loss functions, optimizers)
- Picking the right architecture for the data—tabular (ANN), images (CNN), text (RNN), and image generation (GAN)
- Evaluating on test accuracy and R² instead of just watching training loss drop
- Dealing with overfitting and tuning hyperparameters on CPU setups

## Tools Used
`Python` · `PyTorch` · `Pandas` · `NumPy` · `Matplotlib` · `Seaborn` · `Jupyter Notebook`
