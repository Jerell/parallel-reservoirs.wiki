* Pipes are defined with length and elevation.  
  * There is no requirement to validate that the pipes fit together.
* Composition is fixed therefore density and viscosity can be calculated from other properties.
* Gas and liquid both need to be handled but always single phase.  
  * Check the fraction of liquid is exactly 0 or 1. Error otherwise.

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

## Input

x is horizontal distance  
y is elevation relative to sea level - use trigonometry to calculate pipeline length

### Douglas to Lennox

Choose one pipeline definition from the input file and use its pipe segments for the model.  

### Wells

A splitter at the top of the well and use input file as written.