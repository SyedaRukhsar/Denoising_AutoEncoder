# Denoising Autoencoder on MNIST Dataset

**Project Overview**

This project demonstrates the implementation of an **Autoencoder** using the MNIST dataset of handwritten digits.

First, a **basic Autoencoder** was built and trained to reconstruct digit images.
Later, **noise was added** to the MNIST images to train a **Denoising Autoencoder**, which learns to remove noise and restore clean images.

**Key Steps**

1. Load and preprocess the **MNIST dataset**.
2. Build and train a **simple Autoencoder** for image reconstruction.
3. Add random noise to MNIST images.
4. Train a **Denoising Autoencoder** to reconstruct clear images from noisy inputs.
5. Compare **input (noisy)** and **output (denoised)** images.


**Technologies Used**

 Python
 TensorFlow / Keras
 NumPy
 Matplotlib


**Results**

The model successfully removed noise and reconstructed clean digit images.

**Example:**
Noise → Denoised

**Applications**

 Image restoration (old/damaged images)
 Preprocessing for computer vision models
 Noise reduction in handwritten documents
