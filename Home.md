# `smelt`
# <u>S</u>tochastic, <u>M</u>odular, and <u>E</u>xtensible <u>L</u>ibrary for <u>T</u>ime histories

`smelt` is a modular and extensible C++ library for stochastically
generating time histories for various natural hazard scenarios. The
library interface is designed to make it easy to add new models that
require varying inputs while still providing the same output&mdash;a
time history of some value, whether it is ground acceleration during
seismic shaking or a wind velocity profile. These outputs are provided
in `JSON` format to make them portable. This is also the current
format used to pass data between NHERI SimCenter applications;
however, this can be changed as necessary.

## [Build Guide](https://github.com/shellshocked2003/smelt/wiki/Build-Guide)
This is a detailed guide on what is required to build `smelt` on different systems.

## [API Reference](https://nheri-simcenter.github.io/smelt/)
This section provides details on syntax used in the library and shows how different portions of functionality have been implemented.
