# Installation

The project consists of two git repositories:
[pseudo backrop](https://github.com/afkungl/pseudoBackprop)
[experiments](https://github.com/afkungl/exp_pseudo_backprop)

For the installation pull and install the packages locally with pip:
```bash
git clone git@github.com:afkungl/pseudoBackprop.git
cd pseudoBackprop
pip install .
```
and similarly
```bash
git clone git@github.com:afkungl/exp_pseudo_backprop.git
cd exp_pseudo_backprop
pip install .
```

## Tests
For checking the installation, run the tests.
In pseudoBackprop:
```bash
cd pseudoBackprop
nosetests
```
The exp_pseudo_backprop repository does not have (yet) any tests

# Running the first experiment
A single shot experiment running vanialla backpropagation, feedback alignment, pseudo-backpropagation and generalized pseudo backpropagation is found in the pseudoBackprop projects.
To run it:
```bash
cd pseudoBackprop/examples/single_shot
python run_complete.py
```
The run will train and test the four cases on the mnist dataset. It will produce four folders with data: `model_bp`, `model_fa`, `model_pseudo` and `model_gen_pseudo`, further several log files, finally a `results.png` file containing a comparison of the loss and learning rates during learning.