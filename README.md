
This project implements an Artificial Neural Network (ANN) for image classification using the Fashion MNIST dataset. The model is trained and evaluated using a complete training pipeline, including data preprocessing, batch training, and performance evaluation.

For efficient data handling, PyTorch’s Dataset and DataLoader classes are used to sample data and create batches during training. The model achieves approximately **95% training accuracy** and **83% test accuracy**, indicating a gap between training and generalization performance.

To address overfitting, manual hyperparameter tuning techniques were applied, including **dropout, batch normalization, and weight decay**. While these methods improved generalization to some extent, the model still exhibits signs of overfitting.

As future work, we plan to apply **automated hyperparameter optimization using Optuna with Bayesian search**, and compare the results with the current manually tuned model to achieve better generalization performance.





