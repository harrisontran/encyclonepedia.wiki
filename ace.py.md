# ace.py
`ace.py` is a module that contains various functions related to calculating [Accumulated cyclone energy](https://en.wikipedia.org/wiki/Accumulated_cyclone_energy). Functions within this module are intended to use *knots*, so calculations done in mi/h, km/h, or any other unit of measurement should be converted to knots beforehand. **Accumulated cyclone energy** is a measure created by the National Oceanic and Atmospheric Administration as a quantitative metric for assessing the activity of a hurricane season by incorporating both the strength and longevity of storms. 

### calc(wind) and related functions
ACE is calculated using the following formula:

![](https://upload.wikimedia.org/math/1/b/2/1b2ef02019596530bd2aed11287daf7d.png)

However, ACE can also be calculated for single points of wind; `calc(wind)` takes an integer wind and returns its respective ACE value as a float. Typically, ACE ignores tropical depressions, but `calc_ignore(wind)` will ignore this threshold. `hdp(wind)` is similar to `calc(wind)`, but it instead only takes in winds of hurricane intensity; this represents the *Hurricane Destruction Potential*.

### cumACE(winds) and related functions
ACE is typically calculated across the entire lifespan of a tropical cyclone. `cumACE(winds)` takes in a list of wind speeds `winds` (in knots) and returns the accumulated cyclone energy for that list using the algorithm in `calc(wind)`. Similarly, `cumACE_ignore(winds)` uses the algorithm of `calc_ignore(wind)` and `cumHDP(winds)` utilizes `hdp(wind)`.

### climo_at(ace) and related functions
The NOAA has categorized the ACE values of seasons into several categories for both the Atlantic basin and Eastern Pacific. Both `climo_at(ace)` (for the Atlantic) and `climo_ep(ace)` (for the East Pacific) will take in an integer or float `ace` and return the classification of that seasonal value as a string.