This page summarizes the steps you'll need to take to create your own starflats (i.e. solutions for the multiplicative functions of pixel coordinates that equalize the photometry across your detector array) or astrometric solutions using the `gbdes` codes.  See the [[Glossary]] for definitions of terms.

## Installing software
The [README file](https://github.com/gbernstein/gbdes/blob/master/README.md) contains instructions on building this code.

## Taking and reducing your data
The starflat solutions are derived essentially by enforcing internal consistency between different exposures' measurements of the same star, either in magnitude or in position.  This means you are going to need many thousands of "connections" whereby a given star is observed on different parts of the detector array.  These connections should span different length scales, i.e. there should be some exposure pairs that are only slightly shifted but others with larger relative shifts (but still overlapping on the array).  And obviously you'll need to have photometric conditions for exposures being used to derive photometry starflats.  

The exposures should have as many high-S/N but unsaturated stellar images as possible; but you don't want crowded fields because the accuracy of the photometry will suffer.

For astrometric solutions, you will also need a *reference catalog,* such as Gaia, that overlaps your exposures and provides fixed RA/Dec positions for stars that are measurable in your catalogs.  This is necessary to set the overall linear scaling of the images, because this cannot be determined solely from internal data.  2MASS, USNO-B, etc., will work also.

You will need to reduce your images into FITS binary tables of object properties (positions and fluxes).  See [[Preparing catalogs]] for the requirements on these outputs.  You also need to have a WCS for each exposure which is accurate to better than 1 arcsecond, so that accurate object matching can take place.  `SCAMP` is perfect for this - you will need to install the WCS derived by `SCAMP` into the catalog headers.

## Running the codes

Here is a summary of the steps needed to derive photometric and astrometric solutions for your starflat catalogs.  Follow the links for detailed instructions on each.  We'll assume that you have some base name that you want to apply to the input and output files for your analysis.

1. *Configuration:* [`configure.py`](https://github.com/gbernstein/gbdes/blob/master/src/configure.py) will extract information from the catalogs and create a FITS file `<basename>.config` containing tables describing all of the catalogs, exposures, instruments, and fields that are used in your observations - a poor-man's relational database.  You will need to first write some YAML-format [[Configuration files]] that tell `configure.py` where to find the catalogs, what keywords and columns contain various required information, how you want to divide your data into distinct fields, etc.

2. *Matching:* [[WCSFoF]] will read `<basename>.config` and all of the catalogs and perform position matching using the friends-of-friends algorithm.  The output file `<basename>.fof` contains the config tables plus an additional table for each field which describes all of the matched sets in that field.

3. *Photometric fitting:* [[PhotoFit]] will find the parameters of some photometric model that maximize the agreement between different detections of a given source.  You will first need to [[specify the model|Specifying models]] that you want to use, again with a YAML-format file.  Another input are the [[Photometric priors]] that will be applied to the exposure: these files specify what you want `PhotoFit` to assume about the variation of the photometric zeropoint from exposure to exposure.  The most interesting output of this step are the files `<basename>.<band>.photo`, which are YAML files that completely specify your photometric solution in each band.

4. *Color determination:* Since both the photometric and astrometric solutions for DECam (and just about any other broadband camera) have dependence on source color, the solutions you derived in step 3 can probably be improved by a model that includes color terms.  To fit such a model, we need to assign a color to each of the objects, i.e. one color for each set of matched detections.  [[MagColor]] does this.  We will use this to create a `<basename>.color.fof` file that augments the FoF tables with links to a color catalog that it creates.  These colors are built from magnitudes that use the photometric solutions created in Step 3.

5. *Iterate photometry:* At this point you probably want to re-run Step 3 with a model that incorporates the color terms.  And perhaps then rerun Step 4 to make a more accurate color catalog, and finish off with a run of Step 3.

6. *Astrometric solution:* If you want to generate or update an astrometric solution, you now run [[WCSFit]].  In analogy to `PhotoFit`, it maximizes the astrometric agreement between distinct detections of a common source by optimizing the parameters of [[a model you specify|Specifying models]].  The output will be a YAML-format solution file `<basename>.astro`.  Note that `WCSFit` should run on all bands simultaneously, while `PhotoFit` is run band-by-band.  So `WCSFit` will be slower and need more memory, but runs just once.

## Using the results

The `<basename>.<band>.photo` and `<basename>.astro` files contain the information you want about calibrating your data.  Here are some tools available to [[make use of these solutions:|Using your models]]

* [`Photo2DESDM`](https://github.com/gbernstein/gbdes/blob/master/src/Photo2DESDM.cpp) draws pixelized images for each DECam CCD of a chosen solution in the `<basename>.<band>.photo` file.  These are formatted such that DESDM can use them as part of the flat-fielding processing.
* [`DrawAstro`](https://github.com/gbernstein/gbdes/blob/master/src/DrawAstro.cpp) will find the FITS-standard TPV-format WCS that is the best least-squares fit to a full astrometric solution in `<basename>.astro`.  These are returned in an ASCII file with FITS header cards, akin to `SCAMP`'s ".head" files.
Note that `WCSFit` solutions have more flexibility than the FITS WCS standard, so these TPV solutions will just be approximate, but the best approximation one can easily put into a FITS header.  `DrawAstro` will also output FITS images that can be used as _DGEO_ corrections for the new versions of Emmanuel Bertin's _Astromatic_ codes that allow input of pixel-by-pixel astrometric "tweaks."
* [`ApplyWCS`](https://github.com/gbernstein/gbdes/blob/master/src/ApplyWCS.cpp) and [`ApplyPhoto`](https://github.com/gbernstein/gbdes/master/src/ApplyPhoto.cpp) will apply a specified astro/photometric solutions to the coordinates / magnitudes of objects given as lines of ASCII data at standard input.
