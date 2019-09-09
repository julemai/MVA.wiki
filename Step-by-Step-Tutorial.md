This tutorial is to demonstrate how to derive MVA derived sensitivity indexes and giving some guidance how to interpret these results. The mathematical background and detailed explanations can be found in our [publication](https://agupubs.onlinelibrary.wiley.com/doi/abs/10.1029/2018WR023382).

## Create parameter sets
First you need to create parameter sets to run your model and later calculate the augmented model outputs. For the latter, no further model runs are required; only the model runs with the original model parameters will be used here.

An example calling sequence to create 1000 parameter sets with one uniform and one Gaussian distributed parameter to perform a PAWN sensitivity analysis with 50 conditioning values ('n' in [Piaonosi & Wagener, 2015](https://doi.org/10.1016/j.envsoft.2015.01.004)), the 'max' statistic, and a confidence level of 0.05 for the Kolmogorov-Smironov test, as well as a delta for MVA of 0.1 is:
```python
python 1_create_parameter_sets.py \
              -n 1000 \
              -d [['uniform',0.1,0.4],['gaussian',0.0,2.0]] \
              -e 0.1 \
              -m ['pawn',50,'max',0.05] \
              -o parameter_sets

>>> wrote:   'parameter_sets_original.out'
>>> wrote:   'parameter_sets_augmented.out'
```
or a calling sequence for a Sobol' sensitivity analysis with three parameters that are all uniformly distributed between -pi and pi and a delta for MVA of 0.1 is:
```python
python 1_create_parameter_sets.py \
             -n 1000 \
             -d [['uniform',-3.14159,3.14159],['uniform',-3.14159,3.14159],['uniform',-3.14159,3.14159]] \
             -e 0.1 \
             -m ['sobol'] \
             -o parameter_sets

>>> wrote:   'parameter_sets_original.out'
>>> wrote:   'parameter_sets_augmented.out'
```

#### Number of parameter sets: [mandatory flag -n]
You will need to specify the number of parameter sets `nsets` you want to use. Note, that the larger the number of parameter sets the more reliable your sensitivity index estimates will be. The number of model runs required depends on the sensitivity method you will choose. For the Sobol' method it is `nsets*(npara+2)`, for the PAWN method it is `nsets*(Nf*npara+1)`. `nsets` is the number of parameter sets (specified with `-n`), `npara` is the number of parameters (specified with `-d`), `Nf` is the number of conditioning values used for the PAWN method only (given via `-m` option by `[pawn,Nf,stat,alpha]`). `Nf` corresponds to the parameter `n` in [Pianosi & Wagener (2015)](https://doi.org/10.1016/j.envsoft.2015.01.004). For PAWN, one has to specify also the statistic used- options are `'max'`, `'median'`, and `'mean'`- and the confidence level for the Kolmogorov-Smirnov test `alpha` (e.g., 0.05).
#### Distribution of parameters: [mandatory flag -d]
You need to specify the kind of distribution for each of your original model parameters. So far, we support `uniform` and `gaussian`. For `uniform`, you need to specify the lower and upper bound while for `gaussian` the mean and standard deviation of the Gaussian distribution need to be given. Parameters are assumed to be independent. The below example expects the model to be dependent on two parameters: one uniform distributed between 0.1 and 0.4 and one Gaussian distributed with zero mean and standard deviation of 2.0 (variance of 4.0).
#### Delta for MVA: [mandatory flag -e]
MVA needs exactly one parameter `delta`. Delta needs to be larger than 0.0 and smaller than 1.0. A delta of 0.1 is a good starting point. You might want to try different values. The parameter sets used to run the model will not be influenced by your choice of delta.
#### Sensitivity analysis method: [mandatory flag -m]
There are two methods available right now in this framework- the variance-based sensitivity method of Sobol' [] and the moment-independent method of PAWN.

#### Output file: [mandatory flag -o]
Lastly, you need to specify the basename of the file where the sampled parameter will be stored. The column delimiter within the file will be blanks. The number of columns is the number of parameters you have specified. The number of lines equals the number of parameter sets (see flag `-n`). The filename can include a relative or absolute path. In the example below the file named `parameter_sets_original.out` will be created next to the script. It will also create a file called `parameter_sets_augmented.out` which will contain the sampled three augmented parameters. We will need that file later in section [Calculate augmented model outputs](https://github.com/julemai/MVA/wiki/Step-by-Step-Tutorial#calculate-augmented-model-outputs).

## Run your model
Now you will now need to run your model with the previously sampled parameter sets stored in a text file. Provide the name of this file with mandatory flay `-i`. The (scalar or 1-dimensional) model outputs need to be stored in a text file. Specify the name of this file with mandatory flag `-o`. The number of lines in the output file need to be the same as the number of lines in the input file, i.e. you need to derive the model output for each parameter set.

The example model used here is the Ishigami-Homa function (Ishigami and Homa, 1990) which requires three model parameters that are uniformly distributed between -pi and pi. The calling sequence to derive the model outputs and store them in a file is:

```python
python 2_run_model.py \
             -i parameter_sets_original.out \
             -o model_output_original.out

>>> wrote:   'model_output_original.out'
```

This is the main function you need to adjust for your own purposes.

## Calculate augmented model outputs
The next step is to determine the augmented model outputs y<sub>MVA</sub> as described in Eq. 2 of Mai & Tolson (2019). Therefore, you need to provide the original model outputs (flag `-i`), the values for the augmented variables that were sampled in [step 1](https://github.com/julemai/MVA/wiki/Step-by-Step-Tutorial#create-parameter-sets) (flag `-a`), a name of a file you'd like to store the augmented model outputs in (flag `-o`), the MVA parameter delta (flag `-e`), the number of parameter sets used for sampling (flag `-n`), and the method you want to use for the sensitivity index estimation (flag `-m`). Please make sure that the given parameters are consistent with the ones you have used in the previous steps.

```python
python 3_calculate_augmented_model_outputs.py \
             -i model_output_original.out \
             -a parameter_sets_augmented.out \
             -o model_output_augmented.out \
             -e 0.1 \
             -n 1000 \
             -m ['sobol']

>>> wrote:   'model_output_augmented.out'
```

## Derive sensitivity indexes of original and augmented parameters
The last step is to derive the sensitivity index estimates of the previously derived augmented model outputs (flag `-I`) and save them in a file (flag `-o`). The number of reference parameter sets needs to be specified (flag `-n`) as well as the method to be used to derive the sensitivity index estimates (flag `-m`). Please make sure that the given parameters are consistent with the ones you have used in the previous steps.
```python
python 4_derive_sensitivity_indexes.py \
             -i model_output_augmented.out \
             -o sensitivity_indexes_augmented.out \
             -n 1000 \
             -m ['sobol']

>>> wrote:   'sensitivity_indexes_augmented.out'
```
The output file for the Ishigami-Homa example based on `n=1000` reference parameter sets, the MVA parameter `delta=0.1`, and the **Sobol' method** will contain six values each for the Sobol' main effect `Si` and the Sobol' total effect `STi`. The first three sensitivity estimates are for the three model parameters of the Ishigami-Homa function. The last three estimates are for the MVA augmented parameters z<sub>0</sub>, z<sub>1</sub>, and z<sub>2</sub>.

## Summary: MVA for Sobol' sensitivity analysis

The four modules to run one after the other for a Sobol' sensitivity analysis using 
* `n=1000` reference parameter sets, and
*  MVA parameter `delta=0.1`
are:

```python
python 1_create_parameter_sets.py -n 1000 -d [['uniform',-3.14159,3.14159],['uniform',-3.14159,3.14159],['uniform',-3.14159,3.14159]] -e 0.1 -m ['sobol'] -o parameter_sets

python 2_run_model.py -i parameter_sets_original.out -o model_output_original.out

python 3_calculate_augmented_model_outputs.py -i model_output_original.out -a parameter_sets_augmented.out -o model_output_augmented.out -e 0.1 -n 1000 -m ['sobol']

python 4_derive_sensitivity_indexes.py -i model_output_augmented.out -o sensitivity_indexes_augmented.out -n 1000 -m ['sobol']
```

The results are stored in `sensitivity_indexes_augmented.out` and should look like:
```ascii
# Si                   STi 
   0.309380910309      0.98514760323 
   0.000394970960387   0.00089493635691 
  -0.0706929512498     0.617304388845 
   0.0                 0.0 
  -0.000272844674799   0.00319872572818 
   4.73208517209e-05   0.00346625659534 
```

## Summary: MVA for PAWN sensitivity analysis

The four modules to run one after the other for a PAWN sensitivity analysis using 
* `n=1000` reference parameter sets, 
* the MVA parameter `delta=0.1`, and 
* using the **PAWN' method** with `Nf=10`, `stat='max'`, and `alpha=0.05` 
are:
```python
python 1_create_parameter_sets.py -n 1000 -d [['uniform',-3.14159,3.14159],['uniform',-3.14159,3.14159],['uniform',-3.14159,3.14159]] -e 0.1 -m ['pawn',10,'max',0.05] -o parameter_sets

python 2_run_model.py -i parameter_sets_original.out -o model_output_original.out

python 3_calculate_augmented_model_outputs.py -i model_output_original.out -a parameter_sets_augmented.out -o model_output_augmented.out -e 0.1 -n 1000 -m ['pawn',10,'max',0.05]

python 4_derive_sensitivity_indexes.py -i model_output_augmented.out -o sensitivity_indexes_augmented.out -n 1000 -m ['pawn',10,'max',0.05]
```

The output file for the Ishigami-Homa example using the **PAWN' method** contains six values each for the PAWN sensitivity index and the ratio that the statistic exceeded the critical value of the Kolmogorov-Smirnov test. The first three sensitivity estimates are for the three model parameters of the Ishigami-Homa function. The last three estimates are for the MVA augmented parameters z<sub>0</sub>, z<sub>1</sub>, and z<sub>2</sub>.

The results are stored in `sensitivity_indexes_augmented.out` and should look like:
```ascii
# PAWN    Influential 
  0.492   1.0 
  0.151   0.6 
  0.305   1.0 
  0.0     0.0 
  0.029   0.0 
  0.030   0.0 
```