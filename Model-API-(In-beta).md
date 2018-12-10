This page is an overview of an internal model API for bioscrape currently in the WPDev Branch. This API allows for models to be constructed programmatically as well as through BioSCRAPE XML or SBML files.

# Creating Models
Models can be created from bioscape xml files, lists of species, reactions, parameters, and rules, or a combination of the above.

## bioscrape.types.Model.__init__ [Constructor]

#### Inputs: 
* filename = None: the filename of a bioscrape xml file.
* species = []: A list of species (str) to add to the model. Species will also be inferred from reactions, rules, and the initial_condition_dict parameter.
* reactions = []: A list of reactions to add to the model. Reactions without delay are represented as tuples: (reactants (list of str), products (list of str), propensity_type (str), propensity_parameters (dictionary)) Reactions with delay are represented by larger tuples: (reactants (list of str), products (list of str), propensity_type (str), propensity_param_dict delay_type (str), delay_reactants (list of str), delay_products (list of str), delay_parameters (dictionary)). See create_reaction for more details.
* parameters = []: A list of parameters to add to the model. Parameters are represented as a tuples: (param_name(str), param_value(float)).
* rules = []: A list of rules to add to the model. Rules are represented as tuples: (rule_type (str), rule_attributes (dictionary), rule_frequency (str)). See create_rule for more details. 
* initial_condition_dict = {}: a dictionary {Specie(str) : initial_amount(int/double)}. Species not passed in this way default to a value of 0.


# Creating Reactions
Reactions can be created automatically if they use the default supported types with Model.create_reaction. Reactions with custom delay types and propensity types (such as user defined delays and propensities) can be added to the model with Model._add_reaction.

## Model.create_reaction
#### Required Inputs:
* reactants (list): a list of reactant specie names (strs)
* products (list): a list of product specie names (strs)
* propensity_type (str):  the type of propensity
  * Supported types: "massaction", "hillpositive", "proportionalhillpositive", "hillnegative", "proportionalhillnegative", "general"
* propensity_param_dict: a dictionary of parameters for the given propensity type
  * Specifications of the attributes required by each propensity type can be found in the [propensity](Propensities) section.
  * Note: parameter dictionaries can be of the form {key (str) -> var_name (str)} or {key (str) --> var_val (float or a string representation of a float)}. In the first case, the parameter var_name must be added with a value explicitly. In the second case, dummy variables are automatically created in the model and set to the value var_val.

#### Optional Inputs:
* delay_type = None: a str indicating the type of delay
  * Supported types: "fixed", "gaussian", and "gamma"
* delay_reactants = []: a list of delay reaction reactant specie names (str)
* delay_products: a list of delay reaction products specie names (str)
* delay_param_dict: a dictionary of the parameters for the delay distribution
  * Specifications of the attributes required by each delay type can be found in the [delay](Delays) section.
  * Note: parameter dictionaries can be of the form {key (str) -> var_name (str)} or {key (str) --> var_val (float or a string representation of a float)}. In the first case, the parameter var_name must be added with a value explicitly. In the second case, dummy variables are automatically created in the model and set to the value var_val.

## Model._add_reaction

#### Inputs:
* reaction_update_dict: A dictionary species_index (accessible via Model.species2index) --> stochiometric change (a positive integer for species created by the reaction, a negative integer for species consumed by the reaction, and 0 for catalysts). Only species involved in the reaction as inputs or outputs should be in the dictionary.
* propensity_object: An instance of a propensity object
* propensity_param_dict: a dictionary of propensity object parameters used by the propensity_object.initialize function.
  * Specifications of the attributes required by each propensity type can be found in the [propensity](Propensities) section.
  * Note: parameter dictionaries can be of the form {key (str) -> var_name (str)} or {key (str) --> var_val (float or a string representation of a float)}. In the first case, the parameter var_name must be added with a value explicitly. In the second case, dummy variables are automatically created in the model and set to the value var_val.

#### Optional Inputs:
* delay_reaction_update_dict = {}: same as reaction_update_dict but occurs with a delay.
* delay_object = None: An instance of a delay object.
* delay_param_dict = {}: a dictionary of delay object parameters used by the delay_object.initialize function.
  * Specifications of the attributes required by each delay type can be found in the [delay](Delays) section.
  * Note: parameter dictionaries can be of the form {key (str) -> var_name (str)} or {key (str) --> var_val (float or a string representation of a float)}. In the first case, the parameter var_name must be added with a value explicitly. In the second case, dummy variables are automatically created in the model and set to the value var_val.

# Adding Rules
Rules take the form of algebraic expressions involving species and parameters which are updated periodically during simulation.

## Model.create_rule
Creates a rule using one of the supported rule types.

#### Inputs:
* rule_type (str): the type of rule
  * Supported Types: 'additive' and 'assignment'
* rule_attributes (dict): a dictionary of rule attributes and parameters
  * Required attributes: 'Equation' --> Algebraic Rule Equation written using BioSCRAPE conventions
* rule_frequency (str): frequency of how often the rule is updated.
  * Supported Frequencies: "repeated" (updated every simulation step)

# Adding and Setting Species Values
Species are usually added automatically from reactions and rules. However they can also be added directly and have their initial conditions changed (the default is always 0). 

## Model.set_species
Sets the value of multiple species stored in a dictionary. Species not already in the model will not be added this way. Recommended function for changing initial conditions.

#### Inputs:
* species_dict: specie_name (str) --> species value (double)

## Model._set_species_value
Sets the value of one species and adds it to the model if it has not already been added.

#### Inputs:
* specie (str): specie name
* value (double): specie value

## Model._add_species
Adds a specie to the model with default value of 0.

#### Inputs:
* species (str): species name

# Adding and Setting Parameters

## Model.set_params
Sets the value of multiple parameters stored in a dictionary. Parameters not already in the model will not be added this way.

#### Inputs:
* param_dict: param_name (str) --> param value (double)

## Model._add_param
Adds a parameter to the model, with the default value nan.

#### Inputs:
* parameter_name (str): The name of the parameter.

## Model.set_parameter
Sets the value of a parameter and adds it to the model (if its not already in the model).

Inputs:
* param_name (str): the name of the parameter
* param_value (double): the value of the parameter




