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

* b). the type 0 field carries information for a database. The database may be large and require more than one FIG
to transport. The C/N flag indicates the Service Information Version (SIV). Certain Extensions divide the
database into smaller portions each addressed by use of a database key. When the database is defined, the C/N
flag is used to indicate the first FIG carrying data for the database or subsequent FIGs. Any change to the
contents of the database is signalled by sending a Change Event Indication (CEI) which is a FIG with certain
parameters set to particular values.

   When the database is being defined, the C/N flag is used as follows:

   `0: start of database`

   `1: continuation of database.`

   When a change to the database needs to be signalled, using the CEI, the C/N flag is used as follows:

   `0: change event`

   `1: reserved for future use.`

The C/N flag applies to situation (b) for Extensions 6, 9, 11, 18, 21, 22, 24, 25, and 27 (see clauses 8.1.15, 8.1.3.2,
8.1.16.1, 8.1.6.1, 8.1.8, 8.1.9, 8.1.10.2, 8.1.10.5.1 and 8.1.11.2.1, respectively). The database key and CEI are defined
individually for each Extension.

For those Extensions which do not use this flag, the bit b7 shall be reserved for future use of the type 0 field. This
Reserved for future use (Rfu) bit shall be set to "0" for the currently specified extension field and type 0 field. 

###Other Ensemble (OE) 
This 1-bit flag shall indicate whether the information is related to this or another ensemble, as
follows:

   `0: this ensemble`

   `1: other ensemble (or FM or AM or DRM service).`

   The OE flag is used to indicate "other ensembles" for Extensions 6, 13, 16, 17, 21, and 24 (see clauses 8.1.15, 8.1.20,
8.1.4, 8.1.5.1, 8.1.8 and 8.1.10.2, respectively). For Extensions 16 and 17 it may also indicate FM, AM or DRM
services (see clauses 8.1.11.3, 8.1.11.4, 8.1.19.2 and 8.1.19.3). For Extension 21 the OE flag may also indicate FM and
AM services (see clauses 8.1.11.1, 8.1.8 and 8.1.19.1).

   For those Extensions which do not use this flag, the bit b6 shall be reserved for future use of the type 0 field. This Rfu bit shall be set to "0" for the currently specified Extension field and type 0 field.

###P/D
This 1-bit flag shall indicate whether the Service Identifiers (SIds) are in the 16-bit or 32-bit format, as follows:

 `0: 16-bit SId, used for programme services`

 `1: 32-bit SId, used for data services.`

The P/D flag is used for Extensions 2, 6, 8, 9, 13 and 24 (see clauses 6.3.1, 8.1.15, 6.3.6, 8.1.3.2, 8.1.20 and 8.1.10.2,
respectively). When the P/D flag is not used, the Service Identifier (SId) takes the 16-bit format.

For those Extensions which do not use this flag, the bit b5 shall be reserved for future use of the type 0 field. This Rfu
bit shall be set to "0" for the currently specified extension field and type 0 field.

`NOTE: 16-bit and 32-bit Service Identifiers may not be mixed in the same type 0 field. `

###Extension
This 5-bit field, expressed as an unsigned binary number, identifies one of 32 interpretations of the FIG type
0 field (see clauses 6.2, 6.3, 6.4 and 8.1). Those extensions, which are not defined, are reserved for future use. 

***
##Field Structure
###Extension 0
![ext. 0](https://i.imgur.com/j8cAGBk.png)

Link to info about [Extension 0](https://github.com/mattpascoe135/dab/wiki/Type-0-Extension-0)

***
###Extension 1
![ext 1](https://i.imgur.com/HlvaOoj.png)

Link to info about [Extension 1](https://github.com/mattpascoe135/dab/wiki/Type-0-Extension-1)

***
###Extension 2
![ext 2](https://i.imgur.com/ULXXuDp.png)

Link to info about [Extension 2](https://github.com/mattpascoe135/dab/wiki/Type-0-Extension-2)

***
###Extension 3
![ext 3](https://i.imgur.com/GZFOCjn.png)

Link to info about [Extension 3](https://github.com/mattpascoe135/dab/wiki/Type-0-Extension-3)

***
###Extension 4
![ext 4](https://i.imgur.com/tYSi1wL.png)

Link to info about [Extension 4](https://github.com/mattpascoe135/dab/wiki/Type-0-Extension-4)

***
###Extension 5
![ext 5](https://i.imgur.com/3mf8XPG.png)

Link to info about [Extension 5](https://github.com/mattpascoe135/dab/wiki/Type-0-Extension-5)

***
###Extension 6
![ext 6](https://i.imgur.com/wrhIRCs.png)

Link to info about [Extension 6](https://github.com/mattpascoe135/dab/wiki/Type-0-Extension-6)

***
###Extension 7


***
###Extension 8
![ext 8](https://i.imgur.com/8tIHko8.png)

Link to info about [Extension 8](https://github.com/mattpascoe135/dab/wiki/Type-0-Extension-8)


***
###Extension 9
![ext 9](https://i.imgur.com/AilbbnD.png)

Link to info about [Extension 9](https://github.com/mattpascoe135/dab/wiki/Type-0-Extension-9)


***
###Extension 10
![ext 10](https://i.imgur.com/nGJpYHA.png)

Link to info about [Extension 10](https://github.com/mattpascoe135/dab/wiki/Type-0-Extension-10)


***
###Extension 11
![ext 11](https://i.imgur.com/458MAa4.png)

Link to info about [Extension 11](https://github.com/mattpascoe135/dab/wiki/Type-0-Extension-11)


***
###Extension 12


***
###Extension 13
Check out the ETSI EN specification, it uses X-PAD data group information, look at page 88.


***
###Extension 14
![ext 14](https://i.imgur.com/IJYrhqK.png)

Link to info about [Extension 14](https://github.com/mattpascoe135/dab/wiki/Type-0-Extension-14)

***
###Extension 15

***
###Extension 16
![ext 16](https://i.imgur.com/yL6uV2U.png)

Link to info about [Extension 16](https://github.com/mattpascoe135/dab/wiki/Type-0-Extension-16)


***
###Extension 17
![ext 17](https://i.imgur.com/Mq6Boup.png)

Link to info about [Extension 17](https://github.com/mattpascoe135/dab/wiki/Type-0-Extension-17)


***
###Extension 18
![ext 18](https://i.imgur.com/HVhZysi.png)

Link to info about [Extension 18](https://github.com/mattpascoe135/dab/wiki/Type-0-Extension-18)


***
###Extension 19
![ext 19](https://i.imgur.com/S9ntWSs.png)

Link to info about [Extension 19](https://github.com/mattpascoe135/dab/wiki/Type-0-Extension-19)


***
###Extension 20

***
###Extension 21
![ext 21](https://i.imgur.com/OURX0GF.png)

Link to info about [Extension 21](https://github.com/mattpascoe135/dab/wiki/Type-0-Extension-21)


***
###Extension 22
![ext 22](https://i.imgur.com/45KVddQ.png)

Link to info about [Extension 22](https://github.com/mattpascoe135/dab/wiki/Type-0-Extension-22)


***
###Extension 23

***
###Extension 24
![ext 24](https://i.imgur.com/tuS8nSA.png)

Link to info about [Extension 24](https://github.com/mattpascoe135/dab/wiki/Type-0-Extension-24)


***
###Extension 25
![ext 25](https://i.imgur.com/9PJ0ueg.png)

Link to info about [Extension 25](https://github.com/mattpascoe135/dab/wiki/Type-0-Extension-25)


***
###Extension 26
![ext 26](https://i.imgur.com/oMOWrg5.png)

Link to info about [Extension 26](https://github.com/mattpascoe135/dab/wiki/Type-0-Extension-26)


***
###Extension 27
![ext 27](https://i.imgur.com/rvpcbkY.png)

Link to info about [Extension 27](https://github.com/mattpascoe135/dab/wiki/Type-0-Extension-27)



***
###Extension 28
![ext 28](https://i.imgur.com/7nKsssx.png)

Link to info about [Extension 28](https://github.com/mattpascoe135/dab/wiki/Type-0-Extension-28)


***
###Extension 29

***
###Extension 30


***
###Extension 31
![ext 31](https://i.imgur.com/qnPn8M2.png)

Link to info about [Extension 31](https://github.com/mattpascoe135/dab/wiki/Type-0-Extension-31)

