The tags at this level all have a scope of “drvX:vioX”.

Tag|Type|Description|Example
---|---|---|---
AtFault|Boolean|True, if the driver was at fault.|"atfault", "drv1:vio1", "Y"
Convicted|Boolean|True, if the driver was convicted|"convicted", "drv1:vio1", "Y"
ConvictedDate|Date|The date on which the driver was convicted|"convicteddate", "drv1:vio1", "09/11/2001"
CustomViolCode|Integer|The violation code, if it is a custom, added code.|"customviolcode", "drv1:vio1", "151"
Location|String|The location at which the violation occurred.|"location", "drv1:vio1", "1300 Hwy 75"
LocationCity|String|The city in which the violation occurred.|"locationcity", "drv1:vio1", "Dallas"
LocationState|String|The state in which the violation occurred|"locationstate", "drv1:vio1", "TX"
OriginalSaveDate|Date|The data on which the violation was originally entered and saved|"originalsavedate", "drv1:vio1", "09/11/2001"
PoliceReport|Boolean|True if a police report was filed for the violation|"policereport", "drv1:vio1", "Y"
PrayerForJudgement|Boolean|True if a prayer for judgment motion was filed for the violation|"prayerforjudgement", "drv1:vio1", "Y"
SameDay|Boolean|True if the violation occurred on the same day as another violation|"sameday", "drv1:vio1", "Y"
SecondaryViolPoints|Integer|The points charged by the Secondary Company for this violation|"secondaryviolpoints", "drv1:vio1", "4"
UseSecondaryData|Boolean|Use secondary company data (IL Only)|"usesecondarydata", "drv1:vio1", "Y"
ViolationEntryStatus|Float|Used to determine the method used for violation entry A=Agent; M=MVR; C=MVR, modified by agent|"violationentrystatus", "drv1:vio1", "A"
ViolAttr1|Float|The first attribute for the violation. See [Violation Attributes](https://github.com/getitc/turbotags/wiki/Violation-Attributes).  TurboRater specific.|"violattr1", "drv1:vio1", "10.0"
ViolAttr2|Float|The second attribute for the violation. See [Violation Attributes](https://github.com/getitc/turbotags/wiki/Violation-Attributes).  TurboRater specific|"violattr2", "drv1:vio1", "1.2"
ViolAttr3|Float|The third attribute for the violation. See [Violation Attributes](https://github.com/getitc/turbotags/wiki/Violation-Attributes).  TurboRater specific.|"violattr3", "drv1:vio1", "200.00"
ViolCode|[Violation Code](https://github.com/getitc/turbotags/wiki/Custom-Types#violation-codes)|The standard code that indicates the specific violation (See "[Violation Codes](https://github.com/getitc/turbotags/wiki/Custom-Types#violation-codes)" section)|"violcode", "drv1:vio1", "130"
ViolDate|Date|The date on which the violation occurred|"violdate", "drv1:vio1", "09/11/2001"
ViolPoints|Integer|The number of violation points charged by the company for this violation|"violpoints", "drv1:viol1", "4"