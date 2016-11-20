#Type 1





#Extension Numbers
##Extension 0 - Ensemble label
The ensemble label feature is used to identify the ensemble in a textual format. The feature is encoded in Extension 0 of the FIG type 1 (FIG 1/0) and FIG type 2 (FIG 2/0). Figure 60 shows the structure of the Identifier field for the ensemble label which is part of the Type 1 field (see also figure 5) or part of the Type 2 field (see also figure 6). The OE flag see clause 5.2.2.2) shall be set to "0" for the current ensemble and to "1" for other ensembles.

![Ext. 0](https://i.imgur.com/jHmeecb.png)

Ensemble Identifier (EId): this 16-bit field shall identify the ensemble. The coding details are given in clause 6.4. 


##Extension 1 - Programme service label
The Programme service label feature is encoded in Extension 1 of the FIG type 1 (FIG 1/1) and FIG type 2 (FIG 2/1). Figure 61 shows the structure of the Identifier field for the service label which is part of the Type 1 field (see also figure 5) or part of the Type 2 field (see also figure 6). The OE flag (see clause 5.2.2.2) shall be set to "0" for the services carried in the current ensemble and set to "1" for services carried in other ensembles. 

![Ext. 1](https://i.imgur.com/x00QPaz.png)

Service Identifier (SId): this 16-bit field shall identify the service (see clause 6.3.1). 


##Extension 5 - Data service label
The Data service label feature is encoded in Extension 5 of the FIG type 1 (FIG 1/5) and FIG type 2 (FIG 2/5). Figure 62 shows the structure of the Identifier field for the service label which is part of the Type 1 field (see also figure 5) or part of the Type 2 field (see also figure 6). The OE flag (see clause 5.2.2.2) shall be set to "0" for the services carried in the current ensemble and set to "1" for services carried in other ensembles. 

![Ext. 5](https://i.imgur.com/ol4Dzhb.png)

Service Identifier (SId): this 32-bit field shall identify the service (see clause 6.3.1). 