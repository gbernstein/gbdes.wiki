These terms have specific meaning within the `gbdes` context:

* The **affinity** of a detection describes what other types of detections it can match with.  Stars have `STELLAR` affinity, meaning we expect their positions to agree with any other measurement of that object's position.  But galaxies do not necessarily have the same centroid at different wavelengths, so they should be assigned to the affinity class of the band in which they are observed, so that we are never forcing a common position to observations in different bands. [In practice we use only stellar objects for most purposes.]
* An **attribute** is a property assigned to an extension or exposure during the configuration process.
* A **band** describes one or more filters for which we expect the magnitudes to agree.  Thus the `i` band might apply to different filters `iDECam` and `iCFHT` if we thought these magnitudes should agree.  We will generally use **band** instead of **filter**. Every exposure has exactly one band.
* A **catalog** is the collection of all detections from a
  single exposure, i.e. the union of the extensions from all the
  devices in use for that exposure.
* A **detection** is a single measurement of a position or magnitude of an astronomical source.
* A **device** is a region of the focal plane over which we
  expect to have a continuous photo/astrometric solution, i.e. one of the CCDs
  in the DECam focal plane.  Every detection belongs to exactly one device.
* An **exposure** comprises all the detections obtained
  simultaneously during one opening of the shutter.  The exposure
  number is essentially our discrete time variable.
* An **extension** comprises the detections made on a single
  device in a single exposure. The name arises from each
    device's detection list typically appearing in a distinct
    binary table extension of a FITS-format file.  
  Every detection belongs to exactly one extension.
* An **epoch** labels a range of dates over which the physical
  configuration of the camera, aside from filter choice and the
  pointing of the telescope, is considered astrometrically or photometrically
  invariant.  Every exposure belongs to exactly one epoch.
* A **field** is a region of the sky holding the detections from
  a collection of exposures.  Every exposure is associated with exactly
  one field.
* A **filter** is the name of a the filter used for a given exposure.  Every exposure has exactly one filter.
* An **instrument** is a given configuration of the camera for which we expect
  the instrumental optics to yield an invariant astrometric/photometric solution.
  In our analyses an instrument is specified by a combination of band
  and epoch.  Every exposure is associated with exactly one instrument.
  (This is the same definition as used in `SCAMP`)
* A **map** (**PixelMap** or **PhotoMap**) is a transformation of the coordinates or magnitude of a detection, respectively.  The goal of our programs is to define maps and optimize their parameters so that the output values agree for different detections of the same object.
* A **match**, sometimes called an **object**, comprises all
  the detections that correspond to a common celestial source and are
  therefore expected to have common true sky position and magnitude (the codes allow for rejection of sources that are intrinsically variable or moving.) We only search for matches between objects in the same field.  Every exposure and match belong to exactly one field.
* A **reference catalog** is an extension for which there are no
  free parameters in the astrometric or photometric solution.
  The distinction between devices,
  instruments, etc. is irrelevant for these, and we can consider all sources of
  reference information as belonging to a common catalog.


