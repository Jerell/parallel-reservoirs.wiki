Pipes are defined with length and elevation. X and Y positions from any input files should be used to determine the lengths of pipe segments. 

## Composition

Composition is fixed. Fluid properties such as density, viscosity and enthalpy should be determined by reading lookup tables.

Lookup tables will provide values for a range of pressures and temperatures.

- [x] The lookup function should identify the closest pressure/temperature points in the table  
- [x] If a point does not match those on the lookup table, its value should be determined using linear interpolation of the surrounding points

Gas and liquid both need to be handled but always single phase.  

- [x] The phase of the fluid should be evaluated throughout the system
- [x] If the fluid is ever two-phase, throw an error

## UI

Show whether the fluid is gas or liquid.

Display pressure, temperature and flowrate for the following points of interest:

- Compressor
- Douglas manifold
- Hamilton - wellhead
- Hamilton - reservoir
- Hamilton North - wellhead
- Hamilton North - reservoir
- Lennox - wellhead
- Lennox - reservoir

### Douglas to Lennox

Choose one pipeline definition from the input file and use its pipe segments for the model.  

### Wells

A splitter at the top of the well and use input file as written.