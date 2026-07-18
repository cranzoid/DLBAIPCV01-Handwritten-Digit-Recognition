# Handwritten Digit Recognition using CNNs

This repository contains the implementation and experimental outputs for the IU course project:

**DLBAIPCV01 – Project: Computer Vision**

## Project objective

The project compares two convolutional neural networks for handwritten digit recognition using the MNIST dataset:

1. Chollet's simple MNIST CNN
2. A LeCun et al. (1989) inspired CNN implemented with modern Keras layers

The models are compared using:

- Test accuracy
- Test loss
- Training time
- Time per epoch
- Trainable parameter count

## Dataset

The project uses the MNIST dataset, which contains:

- 60,000 training images
- 10,000 test images
- 28 × 28 grayscale images
- 10 digit classes from 0 to 9

During model training, 10% of the original training set was used for validation.

## Experimental environment

- TensorFlow 2.20.0
- CPU runtime
- Batch size: 128
- Random seed: 42
- Chollet CNN: 15 epochs
- LeCun-inspired CNN: 30 epochs

## Final results

| Model              | Test accuracy | Test loss |  Training time | Parameters |
| ------------------ | ------------: | --------: | -------------: | ---------: |
| Chollet CNN        |        99.17% |  0.026534 | 597.89 seconds |     34,826 |
| LeCun-inspired CNN |        97.51% |  0.022703 | 588.39 seconds |      3,246 |

The loss values should not be compared directly because the models use different loss functions.

## Repository contents

- `DLBAIPCV01_Task1_Final_Notebook.ipynb`: executed project notebook
- `outputs/`: generated figures and comparison tables
- `requirements.txt`: project dependencies

## Running the notebook

1. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

Important implementation note

The LeCun-inspired model is not an exact reproduction of the 1989 architecture. Standard average pooling replaces trainable subsampling, dropout replaces the historical sparse H2-to-H3 connection pattern, and SGD with momentum replaces the original second-order training method.

References

LeCun, Y., Boser, B., Denker, J., Henderson, D., Howard, R. E., Hubbard, W., & Jackel, L. D. (1989). Handwritten digit recognition with a back-propagation network. Advances in Neural Information Processing Systems, 2, 396–404.

Chollet, F. (2021). Simple MNIST convnet. Keras.

Deng, L. (2012). The MNIST database of handwritten digit images for machine learning research. IEEE Signal Processing Magazine, 29(6), 141–142.
