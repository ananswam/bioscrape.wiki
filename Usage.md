# Usage of the bioscrape package

## SBML Import

In order to use SBML files, please see the final example in the examples notebook. This example reads in an SBML file and simulates it using bioscrape. Additionally, please note that SBML compatibility has the following limitations.

1. Cannot support delays or events when reading in SBML files. Events will be ignored and a warning will be printed out.

2. SBML reaction rates must be in a format such that when the reaction rates are converted to a string formula, sympy must be able to parse the formula. This will work fine for usual PEMDAS rates. This will fail for complex function definitions and things like that.

3. Species will be initialized to their initialAmount field when it is nonzero. If the initialAmount is zero, then the initialConcentration will be used instead.

4. Any information about compartments will be ignored. Bioscrape will only parse in information about reactions, species, and rates. If your model has more than one compartment or the compartment changes in volume, these facts will be ignored.

5. Assignment rules are supported, but any other type of rule will be ignored and an associated warning will be printed out.

6. Parameter names must start with a letter and be alphanumeric, same for species names. Furthermore, log, exp, abs, heaviside, and other associated keywords for functions are not allowed to be variable names. When in doubt, just pick something else.

## Examples

If you prefer to learn by example, then check out the [example notebook] (https://github.com/ananswam/bioscrape/blob/master/examples/examples.ipynb).

To run the testing notebook, from the main package directory, run the command

    jupyter notebook

and you should have a browser window open with a file system. Click on the file examples.ipynb to open the examples notebook. Hit Shift+Enter to execute the cells that have code in them. Enjoy!

## Overview 

There are fundamentally 3 parts to the package. If you want to simply *simulate* some biological circuits and maybe do parameter sweeps or whatever, you only need to know about parts 1 and 2. If you want to do parameter inference as well, then you'll need all 3 parts. If you have your own preferred method for parameter inference, you can still use parts 1 and 2 and build your own inference method on top of them.

1. The first is a [flexible XML specification](#xml-specification-language) format for inputting species, reactions, and reaction rates in a easily modifiable way. This way, if you specify a model and want to tweak it later to get different behavior or better fits, you can just quickly edit the XML file and proceed rather than re-write a ton of code. Once you have loaded your model from XML, you can then change parameters and species however you like, you can run deterministic or stochastic simulations, or you can do parameter inference from data. There are a ton of possible options.

2. The second is a set of [fast simulators](#simulation-options) written in Cython that can be used to simulate the model. These are much faster than other packages where the simulation is done in pure Python. The simulation can support cell growth and division, and it can be deterministic or stochastic in nature. It can also support delays in the reactions. However, delayed reactions and cell growth/division are not yet supported in the deterministic case.

3. The third piece is a set of methods for [Bayesian parameter inference](#bayesian-parameter-inference) that use the fast simulators underneath as well as existing Markov chain Monte Carlo libraries to do parameter inference given data. In this scenario, you specify a model, you specify the parameters you would like to identify, and you specify the data that you have measured. The inference method then runs for a while (could be a loooong time) and spits out parameter estimates as well as distributions.

## XML Specification Language

### Important: Naming Rules

As a rule, names should not contain any strange characters. Basically, only use alpha numeric characters and underscores in the names of parameters and species and do not start names with numbers. Do not use whitespace, colons, semicolons, ^, |, etc. as part of your species and parameter names. Additionally, simple functions like abs, log, exp, and heaviside are reserved keywords for functions, so do not use them as variable names. Also, the variable t is reserved for time and should not be used as a variable name. The word volume is reserved for cell volume and also should not be used as a variable name.

### Overview

The XML spec gives a way to specify the reaction related pieces of the model, i.e. the species, reactions, and rates/propensities and delays associated with each reaction. The other aspects of the model such a cell growth and division and type of simulation used (deterministic/stochastic/etc) all must be specified in your Python code.

An example XML reaction looks like this.

    <reaction text="DNA+RNAP--DNA_RNAP" after="DNA_RNAP--DNA+RNAP+mRNA" >
        <propensity type="massaction" k="k_tx" species="DNA*RNAP" />
        <delay type="fixed" delay="tx_delay" />
    </reaction>

The first part of the reaction tag specifies what happens in the reaction. The text field specifies what reactants go to what products immediately. The reactants are split by + signs and the -- separates the reactants from the products. The ideal delimiter would of course be an arrow --> but the ">" character is not allowed in XML :-)

The after part of the reaction tag has the same syntax as the text field, but it contains the stoichiometry that should be executed after some delay. In this case, when this reaction fires, we will immediately subtract one DNA and one RNAP and make one DNA_RNAP. After some delay, we will get rid of that DNA_RNAP and make one mRNA, one RNAP, and one mRNA. This represents a transcription with delay that models binding of a single polymerase to each copy of DNA at a time.

The propensity field specifies the reaction rate/propensity. The type field tells you the type of rate and based on the type of propensity, there are different additional parameters required. To see all the possible propensities, please see below. In this case, the propensity is a mass action propensity, so we have to specify what species are involved as well as the parameter involved. In this case, the propensity will have the form k_tx * DNA * RNA_P.

The delay field specifies the delay. The type field again tells you the type of delay. In this case, we have a fixed delay, and the delay="tx_delay" tells us that parameter tx_delay contains the value of that fixed delay.

If you're wondering where you specify the actual values of parameters and initial values of species, that will be covered later in this page. However, the basics of creating a system of reactions consist of making a set of reaction tags, each with a subtag describing the propensity and delay for that reaction.

Below, the different types of delays and propensities are covered.

### Types of propensities

#### Mass Action

    <propensity type="massaction" k="k1" species="X*Y*Z" />

A mass action propensity requires one constant parameter k as well as the species involved separated by astrices to signify multiplication. If a species should be raised to a power, then just do something like X*X*Y. The final rate will then be k1*X*Y*Z for this example. If you want a constitutive rate, then leave the species as an empty string.

If there is volume, then the rate will scale appropriately with the number of species. For example, a constitutive reaction's rate will scale proportionally with volume, a unimolecular reaction's rate will be independent of volume, and a bimolecular reaction's rate will scale as 1 / volume.

#### General Propensities

If these propensity types don't work for you, you can also create any custom combination of species, parameters, numbers, and volume that you can assemble together with standard parentheses, exponents, addition/subtraction and  multiplication/division. The general propensities also can handle functions of time as well as step functions, log, and exp. However, using this type of propensity might be somewhat slower, so always use the massaction type when you can if you want fast simulations.

    <propensity type="general" rate=" 0.15 + X / (X+_Kx) * Y^_n / (Y^_n+_Ky^_n)" />
    <propensity type="general" rate="log(exp(heaviside(t-4)*(t-4)))*_beta" />
    <propensity type="general" rate="(x+1)**2-x**2-2*x-1+t*_alpha" />

The rate field contains the entire form of the propensity. In this case, we have a small leak of 0.15 added to an AND gate on two species X and Y, where both X and Y must be high for this reaction to fire. Note that the parser needs to know what is a species and what is a parameters, so parameter named are tagged with a preceding underscore character to let the parser know that what follows is a parameter. The top line specifies three parameters Kx, Ky, and n, and creates a sum of 0.15 with a product of Hill functions in X and Y where the Hill coefficient for X is 1, but the Hill coefficient for Y is a parameter n. The next two lines show the more complex expressions that are possible.

This type of rate can be super general, but it can be about 50% slower than the above rates, so try and use it only when you really need to use it.

The keyword volume refers to the volume. This term is evaluated to the volume if you're doing a volume based simulation or 1.0 otherwise. For example,

    volume * X

would be just X when doing a volume less simulation or the volume multiplied by X if you're doing a simulation with volume.

Also, the keyword t refers to time. An expression like

    heaviside(t-60.0)*_beta

would enforce a reaction to have no rate until time reaches 60, after which it has a constant rate of beta. The heaviside function allows you to essentially model events within the reaction rate.

Here is an exhaustive list of all possible constructions in the general expression type.

##### Available functions

In addition to the usual parentheses, exponents, mutiplication/division, addition/subtraction, the following functions are possible.

The following gives time.

    t

The following gives cell volume.

    volume

The following computes the natural logarithm.

    log(x)

The following computes the exponential.

    exp(x)

The following computes the absolute value. Note the case!! Must be uppercase A.

    Abs(x)

The following computes the maximum or minimum of a bunch of values. Note the case!! Must be uppercase M.

    Max(x,y,z)
    Min(x,y,z)

The two following statements both compute the Heaviside step function. This is 1 if x is positive and 0 otherwise. Case does not matter here.

    heaviside(x)
    Heaviside(x)


### Types of delays

The delays are also specified by a type and relevant fields. A delay must be specified for each reaction.

#### No Delay

    <delay type="none" />

If there is no delay, just use this tag to specify that there is no delay.

#### Fixed Delay

    <delay type="fixed" delay="param1" />

If the delay is a fixed constant, then set the delay to a fixed constant specified by the parameter param1.

#### Gamma Distributed Delay

    <delay type="gamma" k="k1" theta="theta1" />

If the delay is distributed with a gamma distribution as is commonly the case in biological circuits, then you can specify that the delay type is gamma with k1 and theta1 being parameters that contain the k and theta parameters of the gamma distribution.

## Simulation Options

For examples of how to actually do simulations, check the [examples] (https://github.com/ananswam/bioscrape_distr/blob/master/examples.ipynb).

Simulations can be performed deterministically (without delay or cell division, i.e. regular deterministic ODE's for a system of reactions), or they can be performed stochastically with or without delay and with or without cell growth and division.

### Delay

To do simulations with delay, you must create a delay queue object that stores reactions that have been queued up to happen in the future. This is part of the initial state because the initial state is both the current species level as well as any reactions that have been queued up to occur. Currently, the only type of delay queue object available is called an ArrayDelayQueue and one can be created with the code

    q = ArrayDelayQueue.setup_queue(num_reactions, num_timepoints, dt)

This will create a delay queue that is capable of storing events up to num_timepoints*dt time units into the future with a temporal resolution of dt. Making dt smaller makes your timing more accurate, but will make your code slower. It will especially slow things down when you simulate cell division. You should select a suitable dt, and then select num_timepoints to be such that the maximum possible storeable delay is big enough for your purposes. The num_reactions parameter should be picked based on your system of reactions. If you want to add reactions to the queue, you can do so using the following code.

    q.py_add_reaction(time, rxn_id, amount)

The time is the time that the reaction occurs, the reaction ID is the index of that reaction in the stoichiometric matrix, and the amount is the number of times you want that reaction to fire at the specified time. This would typically be 1.0 since the reaction would usually fire once in a stochastic simulation, but in some cases you might want it to fire multiple times. If you want to set up a delay simulation with reactions queued up as part of the initial state, you can create a queue and use py_add_reaction() to pre-queue reactions that will occur.

### Volume

To do simulations with volume, you must specify growth and division dynamics for the cells.

#### Growth Dynamics

With volume simulations, you must specify the cell's growth and division dynamics. There are two cell growth models available. One is called the StochasticTimeThresholdVolume and can be initialized as followed.

    v = StochasticTimeThresholdVolume(cell_division_time,division_volume,noise)
    junk = np.zeros(10,)
    v.py_initialize(junk, junk, 0.0, 1.0)

Here, the object is initialized with a desired cell division time and a volume at which to divide. The volume must be initialized with the current time and volume. The two junk arguments correspond to the current state and parameters. This volume object however does not depend on the state/parameters and so we can just pass in a junk argument into the initialize function. In this volume model, the cell grows exponentially at a rate set by the cell division time and then divides when it reached the division_volume with some noise specified by the noise parameter. A normal value of the noise parameter is 0.05.

The general volume growth model allows the growth rate to depend on the state.

    growth_rate = '0.1 * (1 - toxin / _scaling_parameter)'
    v = StateDependentVolume(2.0, 0.05, growth_rate ,m)
    v.py_initialize(junk, junk, 0.0, 1.0)

This creates a volume model where the cell's growth rate decreases as the amount of toxin increases. Again, the 2.0 is the division volume, and 0.05 is a noise parameter that makes it so the division volume is not always exactly 2.0. The growth_rate is a string that contains the algebraic expression for the growth rate, and m is a Model object that contains the species toxin and parameter scaling_parameter. Again, this volume object does not depend on the state/parameters for initialization, so we can pass in junk to initialize. Once this volume has been created, simulations can be performed as normal for the Model m with a growth rate that varies as a function of the state.

#### Partitioning (Division)

There are two models for partitioning at cell division. The first one is simpler. It is called the PerfectBinomialVolumeSplitter and can be created as follows.

    from bioscrape.simulator import PerfectBinomialVolumeSplitter
    p = PerfectBinomialVolumeSplitter()

When the cell divides, this partitioning method will simply split the cell's volume exactly in half and split all the species with probability 0.5.

The second is the GeneralVolumeSplitter.

    from bioscrape.simulator import GeneralVolumeSplitter
    vsplit = GeneralVolumeSplitter()
    vsplit.py_set_partitioning({"perfect": ['mRNA'],"duplicate": ['genome_DNA']},m)

The third line here tells the splitter that mRNA should be divided perfectly between the daughter cells, while the genome_DNA should be duplicated and each daughter cell should receive a copy. Any species not explicitly mentioned will be partitioned binomially. 

#### Simulating with growth and division AND delay

When you are doing a simulation with growth/division and delay, you must use a different simulator as well as a different partitioning model because now the cell state is both the current species count as well as the queued up future reactions. Thus, you need a partitioning method that can split both the future reactions as well as the current state.

    p = PerfectBinomialDelayVolumeSplitter()

This will create a partitioner that will split the volume in half, partition all the species binomially with p=0.5, and then also partition all the queued up reactions binomially with p=0.5 as well.

Warning: If the queued up reactions are degradation reactions, this could lead to negative species counts, so be careful with this. It is really only a good idea if the delayed reactions are reactions that produce things but don't degrade things.

## Bayesian Parameter Inference

Bayesian parameter inference is still in progress and will be added in over time.