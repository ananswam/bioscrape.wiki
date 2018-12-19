This documentation covers the cell-population simulation capabilities of BioSCRAPE as defined in the bioscrape.lineage package. For documentation of the original BioSCRAPE cell lineage functionality, see [Deprecated Documentation: Cell Lineage Simulation](Cell-Lineage-Simulation-Deprecated-Documentation).

## Overview:
bioscrape.lineage is a wrapper around the original bioscrape.types and bioscrape.simulator packages that contains its own sets of objects and simulators (largely sub-classed from existing objects in bioscrape) designed to flexibly simulate growing, dividing (including stochastic partitioning of molecular species), and dying cell populations. Briefly, this package allows for ensembles of cells to be simulated and offers flexible statistical wrappers (in development) to ensure that these simulations are of manageable size. 

### Simulators
bioscrape.lineage supports SSA simulation and SSA with Delay Simulation of single cells. Cell lineages can be simulated via the following methods: TODO

### Rules
Cell growth, death, and division be modeled as Rule objects, which are evaluated every simulation step. There are 3 overarching Rule types: DivisionRules, VolumeRules, DeathRules. A number of different subtypes exist for each of these as well which are optimized to ensure fast simulation. For more details, follow the Rule links.

### Events
Alternatively, cell growth, death, and division can be modeled as Event Objects which fire according to an internal [propensity](Propensities). There are 3 overarching Event types: DivisionEvents, VolumeEvents, and DeathEvents.

### Volume Splitters
As cells grow and divide, their internal species are re-partitioned according to VolumeSplitter objects which are associated with every DivisionRule and DivisionEvent.