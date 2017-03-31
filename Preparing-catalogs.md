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

## Detection quantities

This table lists the quantities that must be given in the bintable for each detection.  For each quantity:
* _Attribute_ is the name of the attribute that specifies the table column in which the info will be found.
* _Required_ gives "A" and/or "P" depending on whether this is needed for astrometric or photometric fitting.
* _Typical value_ is the column name that Gary uses, which is usually one of the output quantities produced by `SExtractor`.
* _Description_ tells you more.





## Metadata

This table describes the metadata that must be available for each extension or exposure.