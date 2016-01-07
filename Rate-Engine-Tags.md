These tags are for internal use. Use at your own risk.

Tag|Type|Description|Example
---|---|---|---
f_cd_jccompaniestorate|String|List of company rate module names for the engine to rate|"tf_cd_jccompaniestorate", "pol0", "Victoria"
Tf_cd_jcneedterritorylookup|Integer|Determines if the territory will be looked up.  See rate engine documentation for values|"tf_cd_jcneedterritorylookup", "pol0", "0"
Tf_cd_jcrateallpayplans|Integer|Determines if all pay plans will be rated or just the default.  See rate engine documentation for values|"tf_cd_jcrateallpayplans", "pol0", "1"
Jcbumplimits|Integer|Determines the bumping method the rate engine will use for limits.  See rate engine documentation for values|"jcbumplimits", "pol0", "2"
Jcembedfiles|Integer|Determines if the rate engine will write one or multiple output files. |"jcembedfiles", "pol0", "1"
Jcerrorfile|String|Path to the error file to which the rate engine should write|"jcerrorfile", "pol0", "..\data\IT329037.Err"
Jclogfile|String|Path to the log file to which the rate engine should write|"jclogfile", "pol0", "..\data\ITC329037.Log"
Jcestimateterm|Integer|Determines how the rate engine will bump terms.  See rate engine documentation for values.|"jcestimateterm", "pol0", "1"
Jcordercreditscore|Integer|Tells the rate engine to order credit.  See rate engine documentation for values.|"jcordercreditscore", "pol0", "0"
JcRateRenewal|Integer|Tells the rate engine to rate policy renewals.|"jcraterenewal", "pol0", "1"
JcReturnLowestCombo|Integer|Tells the rate engine to return the lowest combination of liability and physical damage companies rated under combined coverage. Applicable in IL Only.  Combined coverage must be turned on.|"jcreturnlowestcombo", "pol0", "1"