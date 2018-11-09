# Types of propensities

## Mass Action

    <propensity type="massaction" k="k1" species="X*Y*Z" />

A mass action propensity requires one constant parameter k as well as the species involved separated by astrices to signify multiplication. If a species should be raised to a power, then just do something like X*X*Y. The final rate will then be k1*X*Y*Z for this example. If you want a constitutive rate, then leave the species as an empty string.

If there is volume, then the rate will scale appropriately with the number of species. For example, a constitutive reaction's rate will scale proportionally with volume, a unimolecular reaction's rate will be independent of volume, and a bimolecular reaction's rate will scale as 1 / volume.

## Positive Hill Function
TODO

## Negative Hill Function
TODO

## Proportional Positive Hill Function
TODO

## Proportional Negative Hill Function
TODO

## General Propensities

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