#Type 1
The Extension 1 of FIG type 0 (FIG 0/1) defines the basic sub-channel organization. Each sub-channel is described explicitly by its start address (in the range 0 to 863 CUs) and (either explicitly or implicitly) by the size of the sub-channel and the error coding protection mechanism employed. The structure is shown in figure 22.

Two forms of signalling the sub-channel size and error protection are used. The first is a shorter form which is used for service components employing the Unequal Error Protection (UEP) profiles given in clause 11.3.1. In this case, the UEP index is signalled explicitly and the sub-channel size can be implicitly derived from it. The second form requires the sub-channel size and error protection to be signalled explicitly. In this case, eight options for defining these parameters are allowed; only the first two are defined and are used for Equal Error Protection (EEP) according to clause 11.3.2.

UEP profiles are designed for audio at bit-rates indicated in table 6, but the use of UEP profiles for other applications is not excluded. EEP profiles may be used for audio as well as for data (see also clauses 11.3.1 and 11.3.2). In particular, UEP profiles are not defined for audio bit-rates 8 kbit/s, 16 kbit/s, 24 kbit/s, 40 kbit/s and 144 kbit/s. For these audio bit-rates, EEP profiles should be used. 

![Type 1](https://i.imgur.com/MEN54uD.png)

***
##Header Structure
###Charset



###OE



###Extension




***
##Field Structure
