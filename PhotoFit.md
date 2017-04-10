[`PhotoFit`](https://github.com/garyb/gbdes/glob/master/src/PhotoFit.cpp) optimizes the parameters of a photometric model to maximize the internal agreement between magnitudes derived for distinct detections of objects on the sky.  See the _DECam photometry paper_ (still in prep, sorry) for some deeper explanations of how this works and how our particular DECam models are chosen.  This wiki page will document usage of the program.

## Preparation

The primary input to `PhotoFit` is a matched catalog, as prepared by `configure.py` operating on your [[Configuration files]] and then [[WCSFoF]] finding all spatially coincident detections.  This `<basename>.fof` file only indexes the detections; `PhotoFit` will still access the [[catalog files|Catalog preparation]] to read each detection's magnitude, position, and errors.

You also need to have file(s) [[specifying the photometric model|Specifying models]] and [[the photometric prior|Specifying priors]].  The purpose of the latter is described a bit more below.

## Functional description

`PhotoFit` should be run to fit the solution for one band at a time, since there are usually no common parameters between different bands' solutions.  There is nothing preventing simultaneous solution for multiple bands, but this will incur significant speed and memory-use penalties over serial solutions per band.  So we'll assume that we are solving for one band.  Note that multiple instruments or filters can produce data in the same band and will be solved simultaneously.

A rough outline of the `PhotoFit` process is:

1. Read and validate the program's parameters.

2. Read the input `.photo` YAML files specifying the model structure.

3. Read from the input `fof` file the tables describing all fields, instruments, exposures, and extensions.  Determine which are relevant to the solution for the requested band and ignore the remainder.

4. For each useful input extension, deserialize the nominal WCS, which will be needed to place each detection into the coordinate system centered on its exposure's optic axis.  

5. Build an initial `PhotoMap` for each extension by looking up its _EXPOSURE/DEVICE_ name in the input maps.

6. Freeze the parameters of any model component matching the `fixMaps` parameter.  An error results if any parameter to be frozen was initialized with default values.

7. Examine the map structure to reveal possible degeneracies: are there composited maps that are degenerate with each other, e.g. a constant offset per exposure that is degenerate with shifting the instrument solution?  If so it will attempt to break this by converting one or more exposure solutions to the `Identity` map.

8. Read the input positions, magnitudes, and errors for all Detections using this band and passing selection cuts.  If there are color terms in the solution, also read the catalogs providing color information for each match.  Only stellar objects are used for photometric solutions.

9. Purge any detections that are too noisy, matches that have too few detections or don't have needed color information, and exposures that have too few matched detections to be fit.  Freeze the parameters of maps that refer solely to the purged elements.

10. Randomly select the specified `reserveFraction` of the matches to be withheld from the fitting process, so that they can be used for validation of the fit.

11. Read in the photometric prior constraints, discarding any that are irrelevant to the current band's fit.

12. Begin the optimization loop by executing a Newton-method minimization of chi-squared.  If this does not converge quickly, we switch to a Levenberg-Marquardt solution.  Should the normal matrix of the solution have any all-zero rows, this indicates we have an unconstrained parameter.  We freeze the parameter and continue.  If the normal matrix is still degenerate, the nature of the degenerate eigenvector(s) is reported and the program halts.

13. After the fit, look for outlier detections and clip them out of the solution.  Iterate with (12) until sigma-clipping changes the chi-squared by less than `chisqTolerance`.

14. Repeat the iteration process, now with the option of clipping an exposure out of consideration in the prior.  This should identify cloudy exposures that should not be forced to conform to nightly photometric solutions.

15. Output the results of the fit: the photometric solution itself to the `outPhotFile`, a table of residuals to the fit for all detections to `outCatalog`, and a table of each exposures' residuals to the photometric prior to `outPriorFile`.  A table of the quality of fit to each exposure is printed at stdout.

## Usage / Parameters

The command-line call for the program is
```csh
% PhotoFit <match file> [parameter file] [parameter file...]  [-parameter[=]value...]
```
The parameters of the program can be specified either in one or more parameter files passed on the command line
after the `<basename>.fof` file, or can be given individually on the command line.  Parameter files are read in order, with later values overriding earlier; and any value given on the command line overrides those in the files.

Running the program with no arguments will dump all the parameters and their values.  Here is the listing:
```
maxMagError = 0.05                ;cut objects with magnitude uncertainty above this
sysErrorColumn=                     ;Extension table column holding systematic error, if any
sysError    = 0.002               ;additional systematic error for all detected mags
minMatch    = 2                   ;minimum number of detections for usable match
minFitExposures= 200                 ;Minimum number of detections to fit exposure map
useInstruments= .*                  ;the instruments to include in fit
skipExposures=                     ;exposures to ignore during fitting
COLORS      =                     ;
colorExposures=                     ;exposures holding valid colors for stars
minColor    = -10                 ;minimum value of color to be used
maxColor    = 10                  ;maximum value of color to be used
CLIPPING    =                     ;
clipThresh  = 5                   ;Clipping threshold (sigma)
clipEntireMatch= F                   ;Discard entire object if one outlier on later passes
priorClipThresh= 5                   ;Clipping threshold (sigma)
clipEntirePrior= F                   ;Discard entire night's prior if one outlier
skipFile    =                     ;optional file holding extension/object of detections to ignore
FITTING     =                     ;
priorFiles  =                     ;File(s) specifying any priors to apply to zeropoints and colors
reserveFraction= 0                   ;Fraction of matches reserved from re-fit
seed        = 0                   ;seed for reserving randomizer, <=0 to seed with time
chisqTolerance= 0.001               ;Fractional change in chisq for convergence
inputMaps   =                     ;list of YAML files specifying maps
fixMaps     =                     ;list of map components or instruments to hold fixed
OUTPUTS     =                     ;
outCatalog  = photo.fits          ;Output FITS binary catalog
outPhotFile = photfit.phot        ;Output serialized photometric solutions
outPriorFile=                     ;Output listing of zeropoints etc of exposures tied by priors
```

## Potential pitfalls, subtle and otherwise

* If the your starting WCS for one or more catalogs was in error, then the matches it has with other detections are likely spurious and will yield junk results.  If the number of spurious detections is very low then the exposure will be rejected at the outset as degenerate or below the `minDetection` threshold.  But degeneracies may arise after rounds of sigma clipping have removed many of the spuriously matched detections.