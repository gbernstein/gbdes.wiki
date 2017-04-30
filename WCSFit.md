[`WCSFit`](https://github.com/garyb/gbdes/glob/master/src/WCSFit.cpp) optimizes the parameters of an astrometric model to maximize the internal agreement between positions derived for distinct detections of objects on the sky.  See the [DECam astrometry paper](https://arxiv.org/abs/1703.01679) for some deeper explanations of how this works and how our particular DECam models are chosen.  This wiki page will document usage of the program.

The structure and usage of `WCSFit` are very similar to the photometric-fitting program [[PhotoFit]], so this wiki page will just refer there for many details, and here we highlight the differences.  The primary distinction is that `WCSFit` does not have the equivalent of a photometric prior - instead, it requires that we have a _reference catalog_ of at least objects with known sky positions in each field, used to remove degeneracies.

## Preparation

The primary input to `WCSFit` is a matched catalog, as prepared by `configure.py` operating on your [[Configuration files]] and then [[WCSFoF]] finding all spatially coincident detections.  This `<basename>.fof` file only indexes the detections; `WCSFit` will still access the [[catalog files|Preparing catalogs]] to read each detection's magnitude, position, and errors.  If your astrometric model has chromatic terms, it will be necessary to have at least one color catalog matched with the detections.  In the standard processing, `WCSFit` is run after `PhotoFit` and `MagColor` have established colors for each match and put these into an augmented matched catalog named `<basename>.color.fof`.

You also need to have file(s) [[specifying the astrometric model|Specifying models]].

## Functional description

`WCSFit` should be run to fit the solution for _all bands simultaneously_, since all bands should agree on the sky position of stars [Note: this is not the case for galaxies, whose photocenter can vary from band to band. See the discussion of _affinities_ in ???] .

A rough outline of the `WCSFit` process is:

1. Read and validate the program's parameters.

2. Read the input `.astro` YAML files specifying the model structure.

3. Read from the input `fof` file the tables describing all fields, instruments, exposures, and extensions.  Determine which are relevant to the solution for the requested bands and ignore the remainder.

4. For each useful input extension, deserialize the nominal WCS, which will be used to initialize the free parameters of the astrometric model.  

5. Build an initial `PixelMap` for each extension by looking up its _EXPOSURE/DEVICE/base_ name in the input maps.

6. Freeze the parameters of any model component matching the `fixMaps` parameter.  An error results if any parameter to be frozen was initialized with default values.

7. Examine the map structure to reveal possible degeneracies: are there composited maps that are degenerate with each other, e.g. is there a reference catalog in each field to prevent the solution from wandering?  Are there degeneracies between the instrument and exposure portions of the solutions?  If so it will attempt to break this by converting one or more exposure solutions to the `Identity` map.

8. Initialize free parameters of maps by fitting them to the starting WCS provided for each extension.

9. Read the input positions, errors for all Detections passing selection cuts.  If there are color terms in the solution, also read the catalogs providing color information for each match.

9. Purge any detections that are too noisy, matches that have too few detections or don't have needed color information, and exposures that have too few matched detections to be fit.  Freeze the parameters of maps that refer solely to the purged elements.

10. Randomly select the specified `reserveFraction` of the matches to be withheld from the fitting process, so that they can be used for validation of the fit.

12. Begin the optimization loop by executing a Newton-method minimization of chi-squared.  If this does not converge quickly, we switch to a Levenberg-Marquardt solution.  Should the normal matrix of the solution have any all-zero rows, this indicates we have an unconstrained parameter.  We freeze the parameter and continue.  If the normal matrix is still degenerate, the nature of the degenerate eigenvector(s) is reported and the program halts.

13. After the fit, look for outlier detections and clip them out of the solution.  Iterate with (12) until sigma-clipping changes the chi-squared by less than `chisqTolerance`.

14. Output the results of the fit: the astrometric solution itself to the `outWcs`, and a table of residuals to the fit for all detections to `outCatalog`. A table of the quality of fit to each exposure is printed at stdout.

## Usage / Parameters

The command-line call for the program is
```csh
% WCSFit <match file> [parameter file] [parameter file...]  [-parameter[=]value...]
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
Here are more details on the program parameters:

* `maxMagError`: Will not use detections with magnitude error above this value.  The error is taken from the column specified by `MAGERR_KEY`.  Note that S/N~1/magerr.
* `sysError, sysErrorColumn`: The specified `sysError` will be added in quadrature to the `MAGERR` listed in the catalogs for each object.  If a `sysErrorColumn` is given, the systematic error for each exposure will instead be taken from the database attribute with the prescribed name.
* `minMatch`: Will not uses matches with less than this many detections in the instruments being used for this fit.
* `minFitExposures`: Do not attempt to fit any exposure that contains fewer than this many usefully matched detections.
* `skipExposures`: A comma-separated list of regular expressions.  Any exposure whose name matches one of these will be ignored.
* `useInstruments`: A comma-separated list of regular expressions.  Instruments matching one or more of these will be used in the fits.  Note that it is still true that only magnitudes in a common BAND are being forced to agreement by the fit.  **Important.**
* `colorExposures`: names(s) (or matching regexes) of catalog files that are considered to hold valid colors for the matches  in their `COLOR` column. **Important** to set when doing any color-dependent solution.
* `colorMin, colorMax`: the range of object colors to use in the fit, discard matches with colors outside this range.
* `clipThresh, clipEntireMatch`: what multiple of the measured RMS will be used as threshold for sigma-clipping of detections?  If `clipEntireMatch` is set to true, then in the final rounds of sigma-clipping, we will discard an entire match whenever one of its detections is an outlier.  Sometimes this is useful if the catalog contains some horrible matches that are forcing many rounds of sigma-clipping that are discarding 1 detection per round.  But if you are matching many exposures, you may find that `clipEntireMatch=True` leads to a large fraction of the data being discarded.  Usually best to leave this off.
* `priorClipThresh, clipEntirePrior`: analagous parameters used when deciding when to remove individual exposures from the chi-squared being calculated for agreement of zeropoints within a night.  One can opt to have late clipping rounds throw away entire nights instead of just single exposures.  Note that when an exposure is "clipped," its detections are still used to calculate chi-squared, we just remove it from the chi-squared terms arising from exposure zeropoints (the "prior").
* `chisqTolerance`: Sigma-clipping rounds halt when they no longer reduce the chisq per DOF by more than this fractional amount.  This is the program's stopping condition.
* `reserveFraction, seed`: Specify the fraction of matches that are _not_ used in the optimization process.  After parameters are derived, the program applies the solution to the reserved matches, clips outliers, and reports their statistics alongside those of the matches used in fitting.  A substantial difference between these two statistics indicates overfitting of the data.
* `inputMaps`: Comma-separated list of `.photo`-format files specifying the `PhotoMaps` that are applied to the data, and giving any desired starting values to their parameters.  **Important!**
* `fixMaps`: Comma-separated list of regular expressions.  Any map whose name matches one of these expressions is *frozen* during the fit, meaning that its parameters are held fixed at the input values.  **Important**
* `outCatalog, outPhotFile, outPriorFile`: the names of the output files containing the fit residuals, the model with best-fit parameters, and a listing of each exposure's adherence to the photometric priors, respectively.  **Important**

## Potential pitfalls, subtle and otherwise

* The most common source of failure, in particular obtaining singular normal matrices, is when the starting WCS for one or more catalogs was in error, leading to the exposure(s) having detections that match, and those that match being spurious.
If the number of spurious detections is very low then the exposure will be rejected at the outset as degenerate or below the `minDetection` threshold.  But degeneracies may arise after rounds of sigma clipping have removed many of the spuriously matched detections.  And you may see many rounds of sigma-clipping while cleaning out the spurious matches.
* It can be tricky to specify photometric models that do not have zeropoint-shift degeneracies.  We do not use reference catalogs in photometry, so in any particular field, the program is at liberty to shift the magnitudes (or colors) of all the stars by a constant amount.  The only way that distinct fields' zeropoints are tied together is if they are observed in a common night being governed by a term in the photometric prior.  See discussion of this in the paper.  Each fit will require some combination of absolute-zeropoint contraints in the `.prior` file, and setting some of the exposure's `PhotoMap` terms to `Identity` to break the degeneracy with the instrumental terms.  I cannot offer a blanket prescription for this.  The automatic choices in the fitting programs and in the `nightlyPrior.py` script will handle many, but not all cases.  In particular there is not yet any code to look for degeneracies in the photometric color terms.