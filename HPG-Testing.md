## Setting up HPG Tests

## Envelopes Optimization

The idea here is to optimise the envelopes for reducing HPG errors. The methodology consists in smoothing the envelopes with the [Martinho and Batteen (2006)](https://www.sciencedirect.com/science/article/pii/S1463500306000060?via%3Dihub) algorithm to reduce their slope parameter value (and hence HPG errors) only in those grid points where spurious currents are larger than a given treshold. 

Two main points has to be considered:

1. This methods needs that a HPG test using non-optimised envelopes is conducted prior the optimisation: the numerical results from this earlier test will be used to generate a 2D field of maximum (in time and in the vertical) spurious currents due to HPG errors.

2. The choice of the HPG errors treshold (HPGEmax) and maximum slope parameter value to be applied locally (LOCrmax)     