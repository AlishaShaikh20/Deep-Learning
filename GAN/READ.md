# GAN Face Generation

A Generative Adversarial Network (GAN) built with PyTorch that generates synthetic human faces from random noise, trained on the CelebA dataset without any labels.

## Goal
Train two networks against each other so the **Generator** learns to create realistic 64×64 RGB faces, while the **Discriminator** tries to tell real CelebA images apart from fake ones.

## How It Works
- **Data prep:** CelebA dataset resized to `64×64` RGB images and normalized to `[-1, 1]`.
- **Two-network setup:**
  `Random Noise → Generator (Fake Face) → Discriminator (Real / Fake)`
- **Training:** Adversarial training using Binary Cross-Entropy (`BCE`) loss and separate `Adam` optimizers for the Generator and Discriminator.

## Result
As training progresses, the Generator moves from pure noise to synthetic 64×64 images that resemble real human faces.

## Tools Used
`Python` · `PyTorch` · `Torchvision` · `NumPy` · `Matplotlib` · `Pillow` · `Hugging Face Hub` · `CUDA`
