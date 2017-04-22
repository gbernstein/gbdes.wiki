This page summarizes the steps you'll need to take to create your own starflats (i.e. solutions for the multiplicative functions of pixel coordinates that equalize the photometry across your detector array) or astrometric solutions using the `gbdes` codes.  See the [[Glossary]] for definitions of terms.

## Installing software
The [README file](https://github.com/gbernstein/gbdes/blob/master/README.md) contains instructions on building this code.

## Taking and reducing your data
The starflat solutions are derived essentially by enforcing internal consistency between different exposures' measurements of the same star, either in magnitude or in position.  This means you are going to need many thousands of "connections" whereby a given star is observed on different parts of the detector array.  These connections should span different length scales, i.e. there should be some exposure pairs that are only slightly shifted but others with larger relative shifts (but still overlapping on the array).  And obviously you'll need to have photometric conditions for exposures being used to derive photometry starflats.  

The exposures should have as many high-S/N but unsaturated stellar images as possible; but you don't want crowded fields because the accuracy of the photometry will suffer.

For astrometric solutions, you will also need a *reference catalog,* such as Gaia, that overlaps your exposures and provides fixed RA/Dec positions for stars that are measurable in your catalogs.  This is necessary to set the overall linear scaling of the images, because this cannot be determined solely from internal data.  2MASS, USNO-B, etc., will work also.

You will need to reduce your images into FITS binary tables of object properties (positions and fluxes).  See [[Preparing catalogs]] for the requirements on these outputs.  You also need to have a WCS for each exposure which is accurate to better than 1 arcsecond, so that accurate object matching can take place.  `SCAMP` is perfect for this - you will need to install the WCS derived by `SCAMP` into the catalog headers.

## Write configuration files
Aside from the catalogs themselves, you need to prepare three kinds of input files telling the codes what you want and where to find information about your data.  These specifications are all given in [YAML format](http://docs.ansible.com/ansible/YAMLSyntax.html), which is easy for humans to read and write.

1. [[Configuration files]] tell `configure.py` where to find the catalogs, what keywords and columns contain various required information, how you want to divide your data into distinct fields, etc.  We usually give such files the suffix `.config`.

2. [[Model specifications|Specifying models]] describe the parametric maps from pixel coordinates to sky coordinates (for astrometry, `.astro` files) or the maps from instrumental to calibrated magnitudes (for photometry, `.photo` files).  These formats allow complex nesting and sharing of models components.  The results of the fitting processes are stored in the same format.

3. [[Photometric priors|Specifying priors]] tell [[PhotoFit]] the relations that you expect between the magnitude zeropoints of different exposures, e.g. that all _r_-band exposures on a given night should have zeropoints on a common linear function of airmass.  We name these files the suffix `.prior`.  The `nightlyPriors.py` program will automatically generate a sensible prior for most cases and is called as part of the `allfit.py` script.

## Running the codes

With all the setup files in hand one can run the codes to find the parameters of the best astrometric and photometric models for your data.  The script [`allfit.py`](https://github.com/gbernstein/gbdes/blob/master/src/allfit.py) will execute the typical series of steps involved in this for produced starflats and WCS models from series of disregistered exposures.  Each directory in the [`setups`](https://github.com/gbernstein/gbdes/blob/master/setups) region of the repo contains example configuration and parameter files for executing the fits on some type of DECam data. 

The next section gives instructions for running `allfit.py`.  But first, here's is a summary of the steps that `allfit.py` will execute, or can call in your own procedures.  Follow the links for detailed instructions on each.  We'll assume that you have some base name that you want to apply to the input and output files for your analysis.

1. *Configuration:* [`configure.py`](https://github.com/gbernstein/gbdes/blob/master/src/configure.py) will extract information from the catalogs and instructions from your `<basename>.config` file,
and will create a FITS file `<basename>.db` containing tables describing all of the catalogs, exposures, instruments, and fields that are used in your observations - a poor-man's relational database.   There are also some **adjustments** that can be made to the `<basename>.db` file at this point, such as recalculating the telescope pointings (`recenter.py`) or calculating the airmasses and expected differential chromatic refraction for each exposure (`decamDCR.py`).

2. *Matching:* [[WCSFoF]] will read `<basename>.db` and all of the catalogs and perform position matching using the friends-of-friends algorithm.  The output file `<basename>.fof` contains the config tables plus an additional table for each field which describes all of the matched sets in that field.

3. *Photometric priors:* We need to tell the photometric fitting program something about which exposures are taken on the same night and band, and hence expected to have similar zeropoints.  We also need to specify at least one exposure as the absolute reference that sets the overall magnitude scale for the solution.  The `nightlyPrior.py` program will figure these out for typical circumstances and produce the requisite `<basename>.<band>.prior` files.  See [[Specifying priors]].

3. *Photometric fitting:* [[PhotoFit]] will find the parameters of some photometric model that maximize the agreement between different detections of a given source.  You will first need to [[specify the model|Specifying models]] that you want to use, again with a YAML-format file.    The most interesting output of this step are the files `<basename>.<band>.photo`, which are YAML files that completely specify your photometric solution in each band.

4. *Color determination:* Since both the photometric and astrometric solutions for DECam (and just about any other broadband camera) have dependence on source color, the solutions you derived in step 3 can probably be improved by a model that includes color terms.  To fit such a model, we need to assign a color to each of the objects, i.e. one color for each set of matched detections.  [[MagColor]] does this.  We will use this to create a `<basename>.color.fof` file that augments the FoF tables with links to a color catalog that it creates.  These colors are built from magnitudes that use the photometric solutions created in Step 3.

5. *Iterate photometry:* At this point you probably want to re-run Step 3 with a model that incorporates the color terms.  And perhaps then rerun Step 4 to make a more accurate color catalog, and finish off with a run of Step 3.

6. *Astrometric solution:* If you want to generate or update an astrometric solution, you now run [[WCSFit]].  In analogy to `PhotoFit`, it maximizes the astrometric agreement between distinct detections of a common source by optimizing the parameters of [[a model you specify|Specifying models]].  The output will be a YAML-format solution file `<basename>.astro`.  Note that `WCSFit` should run on all bands simultaneously, while `PhotoFit` is run band-by-band.  So `WCSFit` will be slower and need more memory, but runs just once.

## Running `allfit.py`
Here is the output of `allfit.py --help`:
```
usage: allfit.py [-h] [--setup_dir SETUP_DIR] [--color COLOR]
                 [--first {config,dcr,recenter,match,prior,photo,astro,draw}]
                 [--last {config,dcr,recenter,match,prior,photo,astro,draw}]
                 [--bands BANDS] [--prior PRIOR]
                 basename

Derive photometric and astrometric solutions from a set of detection catalogs

positional arguments:
  basename              Root name for solution-specific files

optional arguments:
  -h, --help            show this help message and exit
  --setup_dir SETUP_DIR
                        Directory holding generic setup files
  --color COLOR         Produce colors and color terms
  --first {config,dcr,recenter,match,prior,photo,astro,draw}
                        First step of process to execute
  --last {config,dcr,recenter,match,prior,photo,astro,draw}
                        Last step of process to execute
  --bands BANDS         Comma-separated list of bands for photometry
  --prior PRIOR         Names of photometric prior files, if pre-constructed
```

And more explanation of the arguments:

* `basename`: The script looks for a file named `<basename>.config` in the current directory to specify the analysis to be done. All of the files produced during the script will be prefixed by the `basename`.
* `first, last`: The script goes through the listed series of steps.  You can have the program start and stop at selected steps, for instance if it crashed partway through in an earlier run, or if you don't want the results of later steps.  Default is to start at the beginning and end at the end!
* `bands`: Which bands to produce photometric solutions for.  Should include the two that define your color, if you are using a color.
* `color`: Bool input of whether to use color terms in the solution. Default is true. 
* `setup_dir`: The path to a directory where numerous configuration files are to be found.  These files should be there:
  * `std.config`: (Optional) YAML configuration file that will be prepended to (i.e. lower priority than) your `<basename>.config` during initial configuration.  Should contain all the Attributes, etc., that are common to a class of fits.
  * `nocolor.input.photo, color.input.photo`: [[Model specifications|Specifying models]] for the photometric solutions that are done without / with chromatic terms.  Remember that usually a no-color fit is done first, to bootstrap a color catalog.
  * `nocolor.input.astro, color.input.astro`: Specifies the astrometric model.  Which one is used depends on the `color` argument.
  * `allsf.guts.photo, allsf.guts.astro`: Library of photo/astrometric model components that have already been solved and
will be read along with the input files above, either to be used as fixed values or as starting values for optimization.
  * `wcsfof.params, photofit.params, magcolor.params, wcsfit.params`: parameter file inputs for respective program steps.  Need to attend in particular to the `fixMaps` parameters that say which parts of the model are (not) free to vary in the solutions.
* `prior`: By default the `nightlyPrior.py` program will be run by `allfit.py` to generate `<basename>.<band>.prior` files for each chosen band.  With this argument, you can instead provide your own prior files.  You can enter something like `gary.{:s}.prior` and the `{:s}` will be replaced by the name of each band.

After the script runs, you will have these new files:
* `<basename>.db`, `<basename>.fof`, `<basename>.color.fof`: The intermediate databases / catalogs produced along the way.
* `<basename>.*.log` - Records of the stderr/stdout from major steps of the processing.
* `<basename>.<band>.prior`: The auto-generated photometric prior files (unless you gave your own in `--prior`)
* `<basename>.<band>.prior.out`: Reports on the photometric priors, i.e. derived airmass terms, residuals, etc.
* `<basename>.<band>.photo.fits, <basename>.astro.fit`: Big files giving the residuals of every detection to the solutions.
* `<basename>.<band>.photo, <basename>.astro`: **The things we wanted - the serialized photo/astrometric solutions!!**
* If you do the `draw` step, you'll have lots of FITS files holding images of the solutions, and `<basename>.<band>.tpv` files giving FITS-TPV format approximations to the astrometric solutions.

## Using the results

The `<basename>.<band>.photo` and `<basename>.astro` files contain the information you want about calibrating your data.  Here are some tools available to [[make use of these solutions:|Using your models]]

* [`Photo2DESDM`](https://github.com/gbernstein/gbdes/blob/master/src/Photo2DESDM.cpp) draws pixelized images for each DECam CCD of a chosen solution in the `<basename>.<band>.photo` file.  These are formatted such that DESDM can use them as part of the flat-fielding processing.
* [`DrawAstro`](https://github.com/gbernstein/gbdes/blob/master/src/DrawAstro.cpp) will find the FITS-standard TPV-format WCS that is the best least-squares fit to a full astrometric solution in `<basename>.astro`.  These are returned in an ASCII file with FITS header cards, akin to `SCAMP`'s ".head" files.
Note that `WCSFit` solutions have more flexibility than the FITS WCS standard, so these TPV solutions will just be approximate, but the best approximation one can easily put into a FITS header.  `DrawAstro` will also output FITS images that can be used as _DGEO_ corrections for the new versions of Emmanuel Bertin's _Astromatic_ codes that allow input of pixel-by-pixel astrometric "tweaks."
* [`ApplyWCS`](https://github.com/gbernstein/gbdes/blob/master/src/ApplyWCS.cpp) and [`ApplyPhoto`](https://github.com/gbernstein/gbdes/master/src/ApplyPhoto.cpp) will apply a specified astro/photometric solutions to the coordinates / magnitudes of objects given as lines of ASCII data at standard input.