[Link to CGM data](https://public.jaeb.org/direcnet/stdy/159) - Must enter name, email, institution and purpose upon download.

[Link to original paper](https://doi.org/10.2337/diacare.28.5.1101)

[Link back to table](https://github.com/irinagain/Awesome-CGM/wiki)


## Study Summary

This study was designed to assess the effectiveness of the Glucowatch Biographer (GWB) a non-invasive CGM device developed by Cygnus. All subjects underwent a baseline analysis using the Medtronic CGMS monitor, then subjects were randomized into GWB (test) and control groups. At 3 and 6 month follow-ups, the participants again wore Medtronic CGMS devices for a period of a few days. At the end of the study duration, A1c measurements were used to compare the two groups.  

Sample size | Diabetes Type | Population Group | CGM device | Duration
:---: | :---: | :---: | :---: | :-:
200 | Type 1 | Children (7-18) | Medtronic CGMS<br>& Cygnus GlucoWatch G2 Biographer (GWB) | 6 months  

## Covariate Data

The following data is available at the above link, in addition to the CGM data.
- A1c
- Insulin
- Patient Demographics

## Pre-processing Script
Below are two scripts, one to pre-process the Medtronic CGMS data and one to pre-process the Cygnus GWB data:
- [CGM (CGMS) pre-processor](https://github.com/irinagain/Awesome-CGM/blob/master/R/Chase2005/preprocessor-CGMS.R) R script
In addition, here is a script to pre-process the Cygnus GWB data:
- [CGM (GWB) pre-processor](https://github.com/irinagain/Awesome-CGM/blob/master/R/Chase2005/preprocessor-GWB.R) R script



## Use agreements 
This data set comes with the following data use agreement:  

> Use of the DirecNet publicly-available data requires that you include the following attribution and disclaimer in any publication, presentation or communication resulting from use of these data:  
>
> The source of the data is DirecNet, but the analyses, content and conclusions presented herein are solely the responsibility of the authors and have not been reviewed or approved by DirecNet.  
>
> By downloading a DirecNet dataset, you are agreeing to these requirements.

The above use agreement comes from the JAEB website and is presented on the download page.