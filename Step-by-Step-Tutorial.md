This tutorial is to demonstrate how to derive MVA derived sensitivity indexes and giving some guidance how to interpret these results. The mathematical background and detailed explanations can be found in our [publication](https://agupubs.onlinelibrary.wiley.com/doi/abs/10.1029/2018WR023382).

## Create parameter sets
First you need to create parameter sets to run your model and later calculate the augmented model outputs. For the latter, no further model runs are required; only the model runs with the original model parameters will be used here.

An example calling sequence to create 1000 parameter sets with one uniform and one Gaussian distributed parameter to perform a PAWN sensitivity analysis with 50 samples for each CDF is:
```python
python create_parameter_sets.py -n 1000 \
                                -d [['uniform',0.1,0.4],['gaussian',0.0,2.0]] \
                                -m ['pawn',50]
                                -o parameter_sets

>>> wrote:   'parameter_sets_original.out'
>>> wrote:   'parameter_sets_augmented.out'
```
or a calling sequence for a Sobol' sensitivity analysis with three parameters that are all uniformly distributed between -pi and pi:
```python
python create_parameter_sets.py -n 1000 \
                                -d [['uniform',-3.14159,3.14159],['uniform',-3.14159,3.14159],['uniform',-3.14159,3.14159]] \
                                -m ['sobol']
                                -o parameter_sets

>>> wrote:   'parameter_sets_original.out'
>>> wrote:   'parameter_sets_augmented.out'
```

#### Number of parameter sets: [mandatory flag -n]
You will need to specify the number of parameter sets `nsets` you want to use. Note, that the larger the number of parameter sets the more reliable your sensitivity index estimates will be. The number of model runs required depends on the sensitivity method you will choose. For the Sobol' method it is `nsets*(npara+2)`, for the PAWN method it is `nsets*(Nf*npara+1)`. `nsets` is the number of parameter sets (specified with `-n`), `npara` is the number of parameters (specified with `-d`), `Nf` is the number of samples per distribution (only used for PAWN given via `-m` option by `[pawn,Nf]`).
#### Distribution of parameters: [mandatory flag -d]
You need to specify the kind of distribution for each of your original model parameters. So far, we support `uniform` and `gaussian`. For `uniform`, you need to specify the lower and upper bound while for `gaussian` the mean and standard deviation of the Gaussian distribution need to be given. Parameters are assumed to be independent. The below example expects the model to be dependent on two parameters: one uniform distributed between 0.1 and 0.4 and one Gaussian distributed with zero mean and standard deviation of 2.0 (variance of 4.0).
#### Sensitivity analysis method: [mandatory flag -m]
There are two methods available right now in this framework- the variance-based sensitivity method of Sobol' [] and the moment-independent method of PAWN.

#### Output file: [mandatory flag -o]
Lastly, you need to specify the basename of the file where the sampled parameter will be stored. The column delimiter within the file will be blanks. The number of columns is the number of parameters you have specified. The number of lines equals the number of parameter sets (see flag `-n`). The filename can include a relative or absolute path. In the example below the file named `parameter_sets_original.out` will be created next to the script. It will also create a file called `parameter_sets_augmented.out` which will contain the sampled three augmented parameters. We will need that file later in section [Calculate augmented model outputs](https://github.com/julemai/MVA/wiki/Step-by-Step-Tutorial#calculate-augmented-model-outputs).

## Run your model
You will now need to run your model and provide the model outputs in a text file (e.g., with name `model_output_original.out`). Each line of the file needs to contain as many lines as the number of parameter sets you had chosen before (see flag `-n` in `create_parameter_sets.py`). Right now only one-dimensional model outputs are supported. This means only the first value per line is taken into account; all the others are ignored. Blanks as column delimiters are expected.

```python
python run_model.py -i parameter_sets_original.out \
                    -o model_output_original.out

>>> wrote:   'model_output_original.out'
```

## Calculate augmented model outputs
```python
python calculate_augmented_model_outputs.py \
                               -i model_output_original.out \
                               -a parameter_sets_augmented.out \
                               -o model_output_augmented.out \
                               -d 0.1

>>> wrote:   'model_output_augmented.out'
```

## Derive sensitivity indexes of original and augmented parameters
```python
python derive_sensitivity_indexes.py \
                               -o model_output_original.out \
                               -a parameter_sets_augmented.out \
                               -d 0.1
```


## Analyse your results