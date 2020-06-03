# Michigan limit changes starting July 2, 2020

### PIP coverage can be rated at the following limits or can be rejected.  All vehicles must have the same limit.

| Limit | tt2 Tag Value | 
| :--- | :--- |
| $50,000 | 50000 |
| $250,000 | 250000 |
| $500,000 | 500000 |
| Unlimited | 2147483646 |

> Here is a sample tt2 snippet for rating with unlimited PIP: 

> "pip","car1","Y"

> "piplimit","car1","2147483646"

> Here is a sample tt2 snippet for rejecting PIP:

> "pip","car1","N"

### Attendant Care Option can be rated at the following limits or can be rejected.  All vehicles must have the same limit.

| Limit | tt2 Tag Value |
| :--- | :--- |
| $5,000 | 5000 |
| $10,000 | 10000 |
| $25,000 |	25000 |
| $50,000 |	50000 |
| $100,000 | 100000 |

> Here is a sample tt2 snippet for rating Attendant Care Option coverage at 5,000:

> "pipattendantcareoption","car1","Y"

> "pipattendantcareoptionlimit","car1","25000"

> Here is a tt2 snippet for rejecting Attendant Care Option coverage:

> "pipattendantcareoption","car1","N"

### There are 4 new PIP-related underwriting questions

  * Total number of household members not listed on policy.  Valid values range from 0 to 99.
    "totalresidentsinhousehold","pol0","3"

  * Total number of household members not listed on policy that are excluded from PIP.  Valid values range from 0 to 99.
     "numofotherresidentsexcludedfrompip","pol0","0"

  * Should this driver be excluded from PIP coverage?  Valid values: Y or N.  
   "excludefrompip","drv1","N"

  * Health insurance carrier of the driver.  Valid values:

    | Carrier | tt2 Tag Value |
    | :--- | :--- |
    | Medicare | Mcare |
    | Medicaid | Mcaid |
    | Qualified Coverage | QualCovg |
    | Not Qualified Coverage | NotQualCovg |

    "healthinsurancecarrier","drv1","QualCovg"


### Liability BI can be rated at the following limits or can be rejected.  All vehicles must have the same limit.

   |Limit | liablimits1 | liablimits2 |
   | :--- | :--- | :---
   | $50,000 / $100,000 | 50 | 100 |
   | $100,000 / $300,000 |	100 | 300 |
   | $250,000 / $500,000 |	250 | 500 |
   | $300,000 / $300,000 |	300 | 300 |
   | $300,000 / $500,000 |	300 | 500 |
   | $500,000 / $500,000 |	500 | 500 |
   | $500,000 / $1,000,000 | 500 | 1000 |
   | $1,000,000 / $1,000,000 |	1000 | 1000 |
   | $5,000,000 / $5,000,000 |	5000 | 5000 |
   | $100,000 CSL | 100 | -1 |
   | $300,000 CSL | 300 | -1 |
   | $500,000 CSL | 500 | -1 |

   "liabbi","car1","Y"

   "liablimits1","car1","100"

   "liablimits2","car1","300"

### Limited PD can be rated at ,000 or can be rejected.  All vehicles must have the same limit.

   "limitedliabpd","car1","Y"

"limitedliabpdlimit","car1","3000"
