#Type 0
The FIG type 0 is used to signal the current and future multiplex configuration, a multiplex re-configuration, time and
date and other basic Service Information. The structure of the FIG type 0 data field is shown in figure 4. 

![Type 0](https://i.imgur.com/hG9JM6V.png)

***
##Header Structure
###Current/Next (C/N) 
This 1-bit flag shall indicate one of two situations, as follows:

* a). the type 0 field applies to the current or the next version of the multiplex configuration, as follows:

   `0: current configuration;`

   `1: next configuration.`

The C/N flag applies to situation (a) for the Extensions associated with multiplex configuration features: these are
Extensions 1 to 4, 8 and 14 (see also clause 6 in etsi). 



***
##Field Structure
###Extension 1
###Extension 2
###Extension 3
###Extension 4
###Extension 5
###Extension 6
###Extension 7
###Extension 8