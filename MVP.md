 # Feature: Snapshot

As an operational engineer,  
in order to understand the state of the system,  
I want to see pressure, temperature and flowrate at each node based upon initial conditions.

## Scenario 1

Given the hynet model  
and the pressures at the reservoirs are:  

| Hamilton | Hamilton North | Lennox |  
| -------- | -------------- | ------ |
| 10 bar | 15 bar | 20 bar |  

and the input flowrate is 3 MTPA  
when the network is evaluated  
then the input pressure is ??? bar  
and the mass and energy balance for these nodes is:  

| Node | Pressure | Temperature | Flowrate |
| -------- | -------------- | ------ | --- |
| Input | | | |
| Splitter | | | |
| Hamilton | | | | 
| Hamilton North | | | | 
| Lennox | | | |  

