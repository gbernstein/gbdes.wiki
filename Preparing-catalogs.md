Each step of the photometric/astrometric solution process will look for the data on your detections in FITS binary table extensions.  Certain metadata is required to exist in the headers of these extensions too, or potentially supplied manually in the [[Configuration files]].  This page describes the format that these FITS files must have, and the information that needs to be available in either the headers or the columns of the FITS files.

Note that `configure.py` allows a translation mechanism whereby any of the information required by `gbdes` can be sought under a different keyword name in your files.  For instance your [[Configuration files]] can tell `configure.py` that the `RA` that the code needs for each exposure will be found under the FITS header keyword `TELRA`.  So you don't have to worry about what your keywords and columns are called, you just have to insure that the information is available somewhere in the files (or, for metadata, can be provided directly in the configuration files).

## File formats

Recall that FITS files are made up of a series of **extensions,** each of which contains a **header** and some **data.**  The first extension in a FITS file is the **primary extension** and it cannot contain the binary tabular (bintable) data that the `gbdes` programs are looking for.

Our codes assume that **_any information in the primary header applies to all of the tables stored in the further extensions of the file._**  This makes it easy to store exposure-wide information in the primary header of a FITS file that contains multiple bintable extensions for different devices in that exposure.  Values given in the later extensions overrides values found in the primary header, however.  And you may generate errors if conflicts arise, e.g. different devices' headers indicate conflicting values for the exposure time of a particular exposure.

All non-primary extensions in the input FITS catalog must be bintables of the detections found on a particular device in a particular exposure.  At the moment one cannot mix detections from different devices into the same table.

Thus a FITS file input to `gbdes` will have an extension structure like this:

0. Primary extension, header info used for all subsequent extensions
1. Bintable for detections in device A, w/header info that applies to this device/exposure
2. bintable for detections in device B, w/header info that applies to this device/exposure
...

`gbdes` codes will check for one alternative, which is the "LDAC" format output by `SExtractor`:

0. Primary extension
1. bintable extension named "LDAC_IMHEAD" containing header information for device A
2. bintable extension named "LDAC_OBJECTS" containing data for detections in device A
3. bintable extension named "LDAC_IMHEAD" containing header information for device B
4. bintable extension named "LDAC_OBJECTS" containing data for detections in device B
...
If `configure.py` encounters an extension with `EXTNAME="LDAC_IMHEAD"` it assumes that this and the following extension follow this LDAC convention.

It is required neither that all devices from a given exposure be in the same FITS file, nor that all extensions in a given FITS file be from the same exposure.  But it's clearest if you have one FITS file per exposure.

## Units

All photometric quantities are expected in magnitudes.  The units used for astrometric quantities are specified
in the file `include/Units.h` where these are defined (make sure this text is in synch with the file!):
* `WCS_UNIT` (=degrees) is the unit that should be used for all RA's and Dec's, and also will be used for all gnomonic projections.  This includes the RA's and Dec's of exposure pointings, of stars in astrometric reference catalogs and their uncertainties, and the units of world coordinates for all WCS's that you provide.
* `RESIDUAL_UNIT` (=milliarcsec) will be used when reporting fit residuals or errors
* `PM_UNIT` (=mas/yr) will be assumed for all inputs and outputs of stellar proper motions.
* `PARALLAX_UNIT` (=mas) will be assumed for parallax I/O.
From most user exposures, the input positions will be given in pixels.

## Detection quantities

This table lists the quantities that must be given in the bintable for each detection.  For each quantity:
* _Attribute_ is the name of the attribute that specifies the table column in which the info will be found.
* _Required_ gives "A" and/or "P" depending on whether this is needed for astrometric or photometric fitting.
* _Typical value_ is the column name that Gary uses, which is usually one of the output quantities produced by `SExtractor`.
* _Description_ tells you more.


| Attribute | Required? | Typical | Description |
| :---: | :--- | :---: | :--- |
| `XKEY` | AP | `XWIN_IMAGE` | Name of column with X pixel position |
| `YKEY` | AP | `XWIN_IMAGE` | Name of column with Y pixel position |
| `ERRKEY` | A | `ERRAWIN_IMAGE` | Name of column with measurement error on x,y pixel positions |
| `MAGKEY` | P | `MAG_APER[7]` | Name of column with measured magnitude |
| `MAGERRKEY` | P | `MAGERR_APER[7]` | Name of column with mag measurement error |
| `IDKEY` | AP | `_ROW` | Name of column with object ID number; `_ROW` means use row number |

The notation `MAG_APER[7]` means that the `MAG_APER` output from SExtractor is an array, and we want to use element 7 of it (which is the 8th since we zero-index).  See [[Configuration files]].

In addition our standard SExtractor outputs include the quantities `SPREAD_MODEL`, `MAGERR_AUTO`, `FLAGS`, and `IMAFLAGS_ISO` because we will use these in `gbdes` in cuts for object quality and star/galaxy separation.  `PhotoFit` uses only stellar images; `WCSFit` could use galaxies if you are desperate.

### Which positions should I use?
Your object detection software probably has multiple options for object centroid determination.  You want something that is low-noise and robust to the presence of outlying neighbors.  For `SExtractor`, the `[XY]WIN_IMAGE` positions work well.  PSF-fitting positions may have slightly lower noise, but their definition becomes dependent on getting the PSF models correct.  The windowed centroids also remain useful for galaxies while the PSF-fitting ones do not.

### Which magnitudes should I use?
It is important that the fluxes derived from the image have weak dependence on the seeing, i.e. that any aperture corrections be invariant across the array and, even better, between exposures.  Remember that the software will be attempting to homogenize whatever magnitudes you tell it to use, and your calibrations will be correct only for this type of magnitude.  For `SExtractor` we prefer to use apertures that are generously larger than the seeing FWHM: a 6 arcsecond diameter, by default.  This is not optimal for S/N purposes, but we are limited by aperture correction systematics, not shot noise, if we use bright stars to generate the starflat solutions.  `MAGAUTO` and `MAGPSF` are generally less successful.

### What about reference catalogs?

Astrometric reference catalogs need the same columns present as above.  Since the coordinates are already known in RA/Dec systems, we don't have "pixel" positions: the `XKEY` and `YKEY` columns should give the RA and Dec directly **in degrees.**  The `ERRKEY` column should also be **in degrees** of error on the sky.

Reference catalogs do not need most of the entries above.  They will be assigned later to have `INSTRUMENT`=`REFERENCE`.


## Metadata

This table describes the metadata that must be available for each extension or exposure.  In this case the _Typical_ value may either be a value or the name of a header keyword that contains the desired information. The _Expo?_ column is marked if the quantity should be common to all extensions belonging to a given exposure.

| Attribute | Required? | Expo? | Typical | Description |
| :---: | :--- | :---: | :---: | :--- |
| exposure | AP | X | `EXPNUM` | String identifying the exposure |
| `INSTRUMENT` | AP | X | `FILTER` | String identifying the instrument |
| `BAND` | AP | X | `FILTER` | String defining photometric band |
| `FIELD` | AP | X | `_NEAREST` | Name of field holding exposure.  `_NEAREST` means pick nearest field center|
| `DEVICE` | AP | | `DETPOS` | String identification of the device taking data |
| `RA` | AP | X | `TELRA` | Telescope axis RA, either decimal **degrees** or HH:MM:SS.sss|
| `DEC` | AP | X | `TELDEC` | Telescope axis Dec, either decimal **degrees** or +-DD:MM:SS.sss|
| `WCSIN` | AP |  | `_HEADER` | Starting WCS description string.  See below |
| `WEIGHT` | A |  | 1. | Relative astrometric weight on this catalog's objects |
| `MAGWEIGHT` | P | | 1. |Relative photometric weight on this catalog's objects |
| `AIRMASS` | P | X | `AIRMASS` | Airmass on axis of exposure |
| `APCORR` | P | X | `APCORR09` | (optional) measure of correction from catalog mag to "total" |
| `EXPTIME` | P | X | `EXPTIME` | Exposure time - magnitude are adjusted by 2.5 log(EXPTIME) |

In addition, the exposure information on `HA` must be in the catalogs if we want to calculate differential chromatic refraction (DCR) corrections to the astrometry or to calculate `AIRMASS` to higher accuracy then is currently provided in the DECam raw images.  We also read some form of `MJD` for each exposure.  This is used by some of our codes to assign an `EPOCH` keyword, which is a string defining a particular date interval for which the instrument configuration is fixed.

The `WCSIN` provided for each extension is some kind of serialization of a starting world coordinate system that is used to match objects and to initialize the astrometric solutions.  The special value `_ICRS` means that the coordinates are already in ICRS RA/Dec (degrees).  The special value `_HEADER` means to read the starting WCS from the extension header using the FITS standards (the code only understands the TPV format right now).  The other option is to point to a (long) string that contains a serialized WCS in the YAML format that `WCSFit` produces.
