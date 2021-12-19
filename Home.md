Welcome to the AnisotropicMultiPF wiki!

This repository contains MATLAB scripts which were used to produce results in a paper published in XXX.
They are used to run multi phase field simulations of grain growth with anisotropic grain boundary properties (either mobility or interface energy) by Moelans [1]. Inclination dependence of both interface energy and grain boundary mobility was implemented as well.

To launch the simulation, the user must create input structure by calling 

    in = make_input;
    in = input_calc_PFpar_dt(in); 

This creates a structure `in` containing input to the `run_simulation.m`, which is the solver of the model PDEs. Individual fields in the input structure define

- the domain size and the initial-state geometry
- interface width, model type and physical interface properties (especially interface energy, mobility and their anisotropy)
- output behavior, such as the frequency of output saving or on-screen plotting

The function can be used for simulations of 2-phase materials and arbitrary number of grains. It was not memory-optimized for large-scale simulations, though.

Every function is commented to such detail that the input and output is clearly defined. The *simulations* as in the published paper do not require other functinos but the mentioned ones, where `make_input.m` is set appropriately.

