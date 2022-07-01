The user Manual describes the usage of the user-facing functionalities of the project.

# Functionalities

After installation, the following modules are available:

| Module        | Function  | 
| :------------- |:-------------| 
| `pseudo_backprop.experiments.train_mnist` | run training using model file and dataset specified (not just MNIST). Produces a folder with snapshots of the model every 10k samples. | 
| `pseudo_backprop.experiments.test_mnist` | evaluates model saved by train_mnist. Saves a csv with training and test results. |
| `pseudo_backprop.experiments.eval_dyn_pseudo` | **only for class dyn_pseudo**. Loads model saved by train_mnist and calculates angle between backwards weights and data-specific pseudoinverse of the forward weights. Saves a csv with train results and various angle measurements. |
| `exp_pseudo_backprop.single_run` | runs a single experiment (train_mnist, test_mnist, evaluation) on device specified for a single given model |
| `exp_pseudo_backprop.single_exps` | same as single_run, but for all implemented models |
| `exp_pseudo_backprop.multiple_exps` | same as single_exps, but for multiple repetitions with different seeds |
| `exp_pseudo_backprop.scan_learning_rate` | provided a list of learning rates (and backwards learning rates for dyn_pseudo), creates subfolders each with one parameter file and runs them as separate jobs |
| `exp_pseudo_backprop.plot_reps` | run in any folder with subdirectories rep0, rep1, ... to produce plots (epochs vs train/test results). No params required |

Run them with `python -m MODULE --params PARAMS.json`. Don't forget to add the appropriate `.json`, see below. For the `exp_pseudo_backprop` modules, you also need the appropriate command, see below.


# Training and testing a single setup on the MNIST dataset

The training takes the configurations from the specified json file and trains a single model on the MNIST dataset. The in-between results are saved for further testing

The testing takes the saved configuration and gets the loss and classification ratio on the MNIST. Note: If the dataset is not present then the code tries download it from the database behind PyTorch.

Command for training:
```bash
python -m pseudo_backprop.experiments.train_mnist --params CONFIG_FILE.json --per_images PER_IMAGES
```
Command for testing:
```bash
python -m pseudo_backprop.experiments.test_mnist --params CONFIG_FILE.json --dataset DATASET --per_images PER_IMAGES
```

Options for train_mnist:
- params: parameter file to load
- per_images: how often the model is saved. Can also be specified in the CONFIG_FILE.json

Options for test_mnist:
- params: parameter file to load
- dataset: train or test
- per_images: how often the model is tested. Should be equal or multiple of number used in training. Can also be specified in the CONFIG_FILE.json




An example for the _model_config.json_ file is:
```json
{
    "batch_size": 20,
    "layers": [784, 1000, 1000, 10],
    "epochs": 120,
    "model_folder": "model_gen_pseudo",
    "model_type": "gen_pseudo",
    "learning_rate": 0.00005,
    "momentum": 0.0,
    "weight_decay": 0.0,
    "random_seed": 456732,
    "pinverse_recalc": 500,
    "gen_samples": 60000,
    "dataset": "mnist",
    "dataset_path": "../../../../dataset/mnist",
    "weight_init": "uniform_"
}
```

Entries: (entries in brackets are only required by specific models)

| Entry        | Type           | Meaning  |
| :------------- |:-------------| -----:|
|criterion|"MSELoss" or "CrossEntropyLoss"| loss function (standard: MSELoss)|
|batch\_size|number| size of minibatch; number of examples used per iteration|
|layers|list of integers|Number of neurons in the layers. The first layer is the input.|
|epochs|integer|Length of training. One epoch is one training on the whole training set|
|model\_folder|str, relative path|folder to create the output to|
|model\_type|string|The used model. See explanation below.|
|learning\_rate|float|the learning rate|
|optimizer|"SGD" or "Adam"|Optimization algorithm. [Standard parameters](https://pytorch.org/docs/stable/optim.html) are used|
|momentum|float|the momentum term in the pytorch sgd grad descent optimization|
|weight\_decay|float|weight decay term with L2 regularization|
|random\_seed|int|Random number seed to be set|
|dataset|string|Dataset to be used: mnist or cifar10|
|dataset\_path|string, relative path|path to the dataset, if not found it will be downloaded|
|per_images|int|how often the model is saved and tested. For MNIST, chose e.g. 60000|
|(backwards_learning_rate)| float or list of floats | *only dyn_pseudo:* backwards learning rate|
|(size_of_regularizer)| float or list of floats | *only dyn_pseudo:* size of regularizers in each layer |
|(regularizer_decay)| **false** or float or list of floats | *only dyn_pseudo:* if nonzero, mismatch energy is calculated. If this is constant, regularizer is multiplied by decay constant |
|(pinverse\_recalc)|int| *only pseudo_backprop and gen_pseudo:* After how many iterations will be the (generalized) pseudoinverse recalculated|
|(gen\_samples)|integer| *only pseudo_backprop and gen_pseudo:* how many examples are used for calculating the generalized pseudo-inverse|
|weight_init| "kaiming_normal_", "uniform_", "zeros_" | initialization method for weights (standard: uniform_). See [torch.nn.init](https://pytorch.org/docs/stable/nn.init.html) page for meaning |
|(backwards_weight_init)| "kaiming_normal_", "uniform_", "zeros_" | *only FA and dyn-pseudo:* initialization method for backwards weights (standard: uniform_)|
|weight_rescale| float | rescaling factor for weights|
|(backwards_weight_rescale)| float | *only FA and dyn-pseudo:*  rescaling factor for backwards weights|

The potential entries for the model\_type are:
- __backprop__: the standard backpropagation algorithm.
- __fa__ : feedback alignment following to Lillicrap et al. (2016). The backward weights are drawn from the same probability distribution as the forward weights.
- __dyn_pseudo__: dynamical pseudobackprop. Backwards weights are updated at every step.
- __pseudo_backprop__ : Pseudobackprop algorithm. The backward weights are set to the Moore-Penrose Pseudoinverse of the forward weights every *pinverse\_recalc* steps, but do not evolve in between.
- __gen_pseudo__ : data-specific pseudobackprop algorithm. The backward weights are set to the data-specific pseudoinverse of the forward weights every *pinverse\_recalc* steps, but do not evolve in between.

The pinverse\_recalc is only applicable for the pseudo backrpop and the generalized pseudobackprop algorithm, otherwise they are ignored.
The gen\_samples is only applicable for the generalized pseudoinverse algorithm, otherwise it is ignored.

## Settings for the repeated experiments

An example for the `master/exp_control.json` is:
```json
{
    "random_seed": 229892,
    "seed_start": 452391,
    "repetitions": 10,
    "simulator": "css",
    "test_per_images": 60000
}
```

The parameters are:
| Entry        | Type           | Meaning  |
| :------------- |:-------------| -----:|
|random\_seed|number| random seed for generating the random seeds of the single repetitions|
|seed_start|number| Starting point for the seed of the single repetitions. Random numbers are added to this to generate the further seeds.|
|repetitions|integer|Length of training. One epoch is one training on the whole training set|
|simulator|string|name of the simulator. See below|
|test_per_images|number|Sets how often the tests will be executed after the training has finished. E.g. here after every 60000 images|

The potential `simulator` parameters are:
- direct: The simulation is started in the same environment as a subprocess as the outer command
- css: The simulations is started using the `master/slurm_script.sh` as a starting slurm script