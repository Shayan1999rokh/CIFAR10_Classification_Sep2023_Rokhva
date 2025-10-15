This code implements and trains a Convolutional Neural Network (CNN) for image classification on the CIFAR-10 dataset. 
CIFAR-10 contains 60,000 color images of size 32×32 across 10 categories (such as airplane, automobile, bird, etc.). 
At the beginning, the script imports the required libraries and automatically checks whether a GPU is available. 
The dataset is then loaded using torchvision.datasets.CIFAR10, and a set of transformations such as normalization, random rotation, and horizontal flipping are applied to improve the model’s generalization ability.
Next, the CNN architecture is defined, consisting of several Convolution + Batch Normalization + ReLU + MaxPooling layers that progressively extract spatial and hierarchical image features. After multiple feature extraction stages, the output passes through a global average pooling layer and a final fully connected (Linear) layer with 10 outputs corresponding to the dataset’s classes.
For training, the model uses the Cross-Entropy Loss function combined with the Stochastic Gradient Descent (SGD) optimizer, configured with a learning rate of 0.01, momentum of 0.9, and a small weight decay for regularization. 
The training loop and evaluation loop are written separately, allowing the script to measure model performance on both training and test sets after each epoch. 
During training, key metrics such as accuracy and loss are recorded and printed or plotted after completion.
Finally, the trained model is saved for later use, and the user can easily modify parameters such as learning rate, number of epochs, or batch size to experiment with performance improvements. 
Overall, this script provides a clean, well-structured, and efficient implementation for understanding and practicing the fundamentals of Convolutional Neural Networks using PyTorch.
