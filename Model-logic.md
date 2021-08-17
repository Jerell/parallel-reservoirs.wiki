## Fluid

A `Fluid` object has a set of properties that are specified on creation. It has no methods and does not act on other objects.

### Properties

- Pressure  
- Temperature  
- Flowrate  
- Viscosity  
- Density
- Enthalpy

These are just stored as numbers. The constructor function determines which units we use.  
The default constructor uses Pascal and Kelvin. I haven't yet [implemented](https://www.npmjs.com/package/physical-quantities) unit conversions for anything but pressure and temperature.

Viscosity, density and enthalpy are determined by interpolating the pressure and temperature points of the specified lookup tables. The lookup tables are chosen when the constructor is defined.

# Splitter

A `Splitter` object connects one pipe segment to multiple others. It has methods to control the flowrate to each of its branches.

## SearchBranchFlowrate

The `.searchBranchFlowrate()` method creates a new fluid with a specified flowrate and passes that new fluid to the first `PipeSeg` in the specified branch. The `.process()` method of all transport object calculates the output properties (pressure, temperature) of the component, creates a new `Fluid` with those properties, and passes that on to the next component. This ripples forward through to the end of the system until it stops at the final component, a `Reservoir`.

If the `pressure` property of the `Fluid` passed to the `Reservoir` matches the reservoir's own pressure, the `Reservoir` tells the `Splitter` that the flowrate is correct. Otherwise, it says whether the flowrate is too high or low.

If the pressure is too low, the `Splitter` applies a lower flowrate. If it is too high, the `Splitter` applies a higher flowrate. This repeats until the final `Fluid` pressure matches the `Reservoir` pressure or until the method has looped 25 times.

![Flowchart: Search branch flowrate method logic](https://raw.githubusercontent.com/Jerell/parallel-reservoirs/main/public/images/searchBranchFlowrate.png)

# Inlet

The `Inlet` object defines the properties of a new `Fluid` which is passed on to a `PipeSeg`. It has a method to search for a pressure that results in all downstream nodes reporting that the pressure of the received fluid is correct, which works similarly to the `Splitter.searchBranchFlowRate` method described above.

![Flowchart: Inlet pressure guess logic](https://raw.githubusercontent.com/Jerell/parallel-reservoirs/main/public/images/inlet.png)