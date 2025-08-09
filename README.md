# LeNet-5 on MNIST

This project is my attempt to recreate **LeNet-5**, the classic convolutional neural network designed by Yann LeCun, and train it on the MNIST handwritten digit dataset using TensorFlow/Keras.

## Model Details

* **Architecture**:

  1. Conv2D → 6 filters, 5×5 kernel, `tanh` activation, input shape (32×32×1)
  2. AveragePooling2D
  3. Conv2D → 16 filters, 5×5 kernel, `tanh` activation
  4. AveragePooling2D
  5. Flatten
  6. Dense → 120 units, `tanh`
  7. Dense → 84 units, `tanh`
  8. Dense → 10 units, `softmax`

* **Optimizer**: SGD with momentum 0.9

* **Loss**: Sparse Categorical Crossentropy

* **Batch Size**: 128

* **Epochs**: 20 (with early stopping)

## Dataset

* **MNIST**: 60,000 training images and 10,000 test images of handwritten digits (0–9).
* Images resized from 28×28 to 32×32 to match the original LeNet input size.

## Results

* **Final Test Accuracy**: 98.86% 
* Example predictions:

  ```
  Pred: [7 2 1 0 4 1 4 9 5 9 0 6]
  True: [7 2 1 0 4 1 4 9 5 9 0 6]
  ```


## Reference

Yann LeCun et al., *Gradient-Based Learning Applied to Document Recognition*, Proceedings of the IEEE, 1998.
[http://yann.lecun.com/exdb/lenet/](http://yann.lecun.com/exdb/lenet/)

