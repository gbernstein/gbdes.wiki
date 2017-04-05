## Function

After `configure.py` gathers information about all the observations being used to determine our photo/astrometric solutions, it is time to establish the matches (see the [[Glossary]]).
[`WCSFoF`](https://github.com/gbernstein/gbdes/glob/master/src/WCSFoF.cpp) establishes connections between detections in your catalogs that are close together on the sky and therefore are likely to correspond to the same source on the sky.   Each detection in the catalogs that you provide is mapped to sky coordinates using the starting WCS that you have provided (via the `WCSIN` attribute).  A friends-of-friends algorithm is then used to associate all detections that lie within a chosen matching radius, typically 1 arcsecond.

## Usage 

The command line for `WCSFoF` is simple:

```csh
% WCSFoF <configfile> [parameter file] [parameter file...] [-parameter[=]value...]
```
The required argument is the name of the configuration file produced by `configure.py`, i.e. _<basename>.config_.
Then come the names of any number of files containing parameters for the program.  Finally one can specify the value of any parameter on the command line, by preceding the parameter name by a dash.

All of the `gbdes` C++ programs use a common parameter-parsing routine.  The format for parameter files is simple: one parameter per line; the format is <parameter name> [=] <value> with the equals sign being optional.  Anything after a `#` character, and blank lines, are ignored.

Running `WCSFoF` with no arguments yields a list of all parameters and their default values, which we reproduce here:
```
matchRadius = 1                   ;Matching tolerance (arcsec)
useAffinities= T                   ;Disallow star-galaxy matches & inter-filter 
outName     = match.fof           ;filename for FITS output catalog
minMatch    = 2                   ;Minimum number of detections for usable match
selfMatch   = F                   ;Retain matches that have 2 elements from same
```