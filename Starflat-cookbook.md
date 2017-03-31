This page summarizes the steps you'll need to take to create your own starflats (i.e. solutions for the multiplicative functions of pixel coordinates that equalize the photometry across your detector array) or astrometric solutions using the `gbdes` codes.

## Installing software
The [README file](https://github.com/gbernstein/gbdes/master/README.md) contains instructions on building this code.

## Taking and reducing your data
The starflat solutions are derived essentially by enforcing internal consistency between different exposures' measurements of the same star, either in magnitude or in position.  This means you are going to need many thousands of "connections" whereby a given star is observed on different parts of the detector array.  These connections should span different length scales, i.e. there should be some exposure pairs that are only slightly shifted but others with larger relative shifts (but still overlapping on the array).  And obviously you'll need to have photometric conditions for exposures being used to derive photometry starflats.  

The exposures should have as many high-S/N but unsaturated stellar images as possible; but you don't want crowded fields because the accuracy of the photometry will suffer.

For astrometric solutions, you will also need a *reference catalog,* such as Gaia, that overlaps your exposures and provides fixed RA/Dec positions for stars that are measurable in your catalogs.  This is necessary to set the overall linear scaling of the images, because this cannot be determined solely from internal data.  2MASS, USNO-B, etc., will work also.

You will need to reduce your images into FITS binary tables of object properties (positions and fluxes).  See [[Catalog preparation]] for this.

## Running the codes

## Using the results