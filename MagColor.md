## Purpose

The [`MagColor`](https://github.com/gbernstein/gbdes/blob/master/src/MagColor.cpp) program has the job of calculating colors of objects in the catalogs so that chromatic solutions can be derived [one can also have the colors in a pre-existing catalog that is supplied in the initial configuration and matched by [[WCSFoF]] ].

`MagColor` does several bits of bookkeeping:

* Reads all matches from the `fof` file, looks up all detections in the catalogs corresponding to the request filters,
and applies the `PixelMap` and `PhotoMap` to each one to get calibrated mag, ra, and dec for each such detection.
* Calculates the mean ra and dec, and mean mag in each requested band, for all detections in each match.
* Calculates desired color(s) for each match having valid data in both bands comprising the color(s).  These are written into the output **color catalog,** typically named _basename.color.cat_.
* The input `fof` match file is augmented with information on the color catalog. It becomes a new "exposure" and extension, and the entries in the color catalog are added to the lists of detections for all matches having a color.  This augmented match list is output as the `match file out` which is typically named _basename.color.fof._  It is this file that is passed on to `PhotoFit` and `WCSFit` for derivation of chromatic solutions.
* The mean magnitudes and positions of every match with useful data in the requested bands are written to the `mag out file` as a binary FITS table, typically _basename.mags.cat_

## Usage

```
usage: MagColor <match file in> <match file out> <mag file out> [parameter file...]
   [-parameter[=]value...]
      <match file in>:  FITS file with binary tables produced by WCSFoF
      <match file out>:  FITS file with binary tables, augmented with match and color info
      <mag file out>: Name of output FITS catalog file to hold magnitudes
      Program parameters specified as command-line options or read from
          parameter file(s) specified on cmd line
#---- Parameter defaults: ----
maxMagError = 0.05                ;Only output mags with errors below this level
sysError    = 0.001               ;Systematic added in quadrature to mag error
clipThresh  = 5                   ;Magnitude clipping threshold (sigma)
skipFile    =                     ;Optional file containing extension,object pairs to ignore
bands       =                     ;bands to output and instruments they come from
colors      =                     ;colors to tabulate and files they go into
useInstruments= .*                  ;list of instruments to use for mags
wcsFiles    =                     ;files holding WCS maps to override starting WCSs
photoFiles  =                     ;files holding single-band photometric solutions for input catalogs
```