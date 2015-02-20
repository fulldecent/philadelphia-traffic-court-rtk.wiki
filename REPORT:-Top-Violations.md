# Top Citations

This report shows the most popular violations, and a count of the number of these violations. Using all data from full years 2006 through 2013.

## Results

| Count  | Code    | Description          |
|--------|---------|----------------------|
| 81,134 | 1501A   | OPERATE W/O LICNSE#1 |
| 75,589 | 3111A   | DISREGRD TRAFFIC DEV |
| 75,285 | 1786F   | NO INSURANCE         |
| 61,918 | 4703A   | VIOLATE INSPECT REGL |
| 54,471 | 1543A   | OPR PRIV SUSP/REVK#1 |
| 47,287 | 4706C1  | CERTIF OF EMISS      |
| 41,911 | 1301A   | DRIVE UNREG VEH PROH |
| 37,096 | 3112A31 | DISREGRD RED IND     |
| 35,477 | 3323B   | DISRGRD STOP SIGN    |
| 31,192 | 6308A   | INVESTIGATE BY POLIC |
| 31,046 | 4581A2  | FAIL TO USE SEATBELT |
| 28,967 | 1511A   | FAIL TO CARRY LIC    |
| 28,513 | 4303B   | OPR W/NO REAR LIGHT  |
| 20,316 | 1311B   | FAIL TO CARRY REG    |
| 18,437 | 1309    | FAIL TO RENEW REG    |
| 18,125 | 1371A   | VEH REGSTR SUSPND    |
| 17,741 | 4303A   | OPR W/NO HEADLIGHTS  |
| 15,988 | 45200   | IMPROPER SUN SCREEN  |
| 15,534 | 3331C   | DISRGRD DEVICES      |
| 15,105 | 3714    | CARELESS DRIVING     |

## Methodology

All Philadelphia Traffic Court cases from 2006 to 2013 are used in this analysis. A limitation of this approach is that some violation codes are very similar or they were, perhaps, keyed improperly. For example: 

    1103 - APPL FOR CERT TITLE
    11031A - APPL FOR CERT TITLE

This data was collected with the following command:

    cut -f 4-5 citations2006.tsv citations2007.tsv citations2008.tsv citations2009.tsv citations2010.tsv citations2011.tsv citations2012.tsv citations2013.tsv | sort | uniq -c | sort