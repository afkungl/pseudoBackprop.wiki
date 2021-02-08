The user Manual describes the usage of the user-facing functionalities of the project.

# Training and testing a single setup on the MNIST dataset

The training takes the configurations from the specified json file and trains a single model on the MNIST dataset. The in-between results are saved for further testing

The testing takes the saved configuration and gets the loss and classification ratio on the MNIST. Note: If the dataset is not present then the code tries download it from the database behind PyTorch.

Command for training:
```bash
python -m pseudo_backprop.experiments.train_mnist --params model_config.json
```
Command for testing:
```bash
python -m pseudo_backprop.experiments.test_mnist --params model_config.json
```