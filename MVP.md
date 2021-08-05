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
then the mass and energy balance for these nodes is:  

| Node | Pressure | Temperature | Flowrate |
| -------- | -------------- | ------ | --- |
| Input | | | |
| Splitter | | | |
| Hamilton | | | | 
| Hamilton North | | | | 
| Lennox | | | |  

# Feature: Life of field

As an operational engineer,  
in order to understand the state of the system over time,  
I want to see pressure, temperature and flowrate at each node based upon initial conditions over time, including changing input flowrates.

Given the hynet model  
and the pressures at the reservoirs are:  

| Hamilton | Hamilton North | Lennox |  
| -------- | -------------- | ------ |
| 10 bar | 15 bar | 20 bar |  

and the input flowrate is 3 MTPA 
and we are modelling 10 years of field life  
and the flowrates are changed at months:

| Month | Flowrate |
| -------- | -------------- | 
| 3 | 6 MTPA |
| 6 | 10 MTPA | 
| 10 | 15 MTPA | 

when the network is evaluated  
then the mass and energy balance for these nodes over time is:

| Month | Node | Pressure | Temperature | Flowrate |
| ----- | -------- | -------------- | ------ | --- |
| 1 | Input | | | |
| 1 | Splitter | | | |
| 1 | Hamilton | | | | 
| 1 | Hamilton North | | | | 
| 1 | Lennox | | | |  
| 6 | Input | | | |
| 6 | Splitter | | | |
| 6 | Hamilton | | | | 
| 6 | Hamilton North | | | | 
| 6 | Lennox | | | |  

