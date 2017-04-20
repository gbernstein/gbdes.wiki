## What are photometric priors?

Optimal photometric calibration exploits two assumptions: first, that the majority of stars have negligible change in flux over the span of observations.  Second, that on a clear ("photometric") night, the extinction properties of the atmosphere are stable, and the sensitivity of the camera to flux changes very little.  The first assumption is enforced by our minimization of the chi^2 produced from the differences between calibrated magnitudes of distinct observations of a common star.  The **photometric prior** is an additional chi^2 term (or probability) that we include in the minimization to embody the stability of the atmosphere.  

The chi^2 minimization in [[PhotoFit]] requires an input file specifying the nature of the constraints on atmospheric stability that we wish to impose.  These files are also in YAML format.  You can easily compose your own (see below), but the easy way is to run the [`nightlyPrior.py`](https://github.com/gbernstein/gbdes/blob/master/src/nightlyPrior.py) code, which uses sensible assumptions to auto-generate your prior.  Before giving the (simple) instructions for auto-generating priors, we provide a mathematical description of the photometric prior.  The format of the YAML files is described at the end.

## Mathematical statement of the prior

The photometric prior has a separate term for each "night" _i_, where a night is a set of exposures expected to hew to a common photometric calibration.  We will index the exposures for a given night with _j_.  The magnitude shift for exposure _j_ is defined as (in pidgin LaTex)

```
dm_j = \Delta m_j = m^{out}_j( m^{in}_j, device_j, x_j, y_j, color_j ) - m^{in}_j
```
In other words this is the magnitude shift or zeropoint that our solution applies to star located at pixel position x_j, y_j on device_j of exposure _j_ with color color_j and instrumental magnitude m^{in}_j (which we can assume to be zero).

Next we have a *parametric model* for the expected shifts of all the exposures on night _i_:

```
m0_j = zeropoint_i + a_i * (airmass_j-1) + b_i * color_j + c_i * apcorr_j
```
This is a typical photometric solution with a (zenith) zeropoint and an extinction coefficient _a_ for each night (we are assuming all exposures in a common filter band).  There is also a color coefficient _b_ for each night.  The additional wrinkle is the include of a coefficient _c_ that multiplies some estimator _apcorr_ of the aperture correction for exposure _j_, since we find that the amount of light leaking outside the photometric aperture is the largest source of apparent stellar magnitude variation at fixed airmass.

Finally we construction a chi-squared value for each night as follows:

```
\chi^2_i = \sum_j [ (dm_j - m0_j) / sigma_i ]^2
```
where _sigma_ is the expected level of constancy of the zenith atmospheric transmission across the night.  [[PhotoFit]] will, if requested, optimize the values of _zeropoint,a,b,c_ for each night along with other parameters of the PhotoMaps in the search for the lowest total chi^2.  Outlier rejection is also executed at the exposure level during this fitting, so that oddball exposures (e.g. brief clouds or the dome blocking the beam) will be excluded from the prior's chi^2 sum given above.

We can see that this prior forces distinct exposures on a common night to converge toward a common extinction law for a given night.  If our chisq contains *two* terms _j_ and _j+1_ for each exposure that have `c_j=0, c_j+1 =1`, then we are also forcing all of the exposures during a night to have the same color term as well as the same magnitude zeropoint.

There is a special case of interest, when we fix _zeropoint=a=b=c=0_ for a "night." This forces all exposures included to have dm=0 (within sigma).  In other words, these exposures become **absolute constraints** in that we are assuming they already have a correct magnitude scale.  This is critical, because our internal calibration is always degenerate under a transformation whereby dm_j -> dm_j + k for every exposure _j_ and some constant _k_.  This is equivalent shifting the resulting magnitudes for all stars in the field by _k_.  Since we do not use external photometric standards, we need to fix the dm for at least one exposure in order to remove this degeneracy.

## Auto-generating priors

The ``nightlyPrior.py`` script will automatically group the exposures in a chosen band by night of observation, and create a YAML file specifying these nights.  Then it will also choose one or more exposures to be the absolute references, under the assumptions that:

* the magnitude shift degeneracy is broken for **all** exposures on a given **night** if **any** of them has this degeneracy broken (because of the photometric prior), and
* the shift degeneracy is broken for **all** exposures in a given **field** and band if **any** exposure in them has the degeneracy broken (because of the internal consistency constraint).

For example if all of your observations are in the same field, you only need (and can only tolerate) one exposure to be absolute, as all others will be tied to its scale.  But if you have disjoint fields observed on disjoint nights, it will take multiple absolute references to resolve the shift degeneracy in all fields.

The output of `nightlyPrior.py --help` gives its usage:
```
positional arguments:
  dbfile                Configuration database filename
  band                  Photometric band to configure
  priorfile             Name of output YAML file with prior specs

optional arguments:
  -h, --help            show this help message and exit
  --sigma SIGMA         Expected RMS zeropoint fluctuation (mmag)
  --extinction EXTINCTION
                        Nominal nightly coefficient of airmass (mag/X)
  --apcorr APCORR       Nominal coefficient of apcorr
  --free FREE           Which nightly coefficients float?
                        (zeropoint,airmass,color,apcorr)
  --absolutes ABSOLUTES
                        Ordered, comma-separated list of exposures to set as
                        absolute references
  --airmass_span AIRMASS_SPAN
                        Minimum span of airmass to have coefficient float
  --apcorr_span APCORR_SPAN
                        Minimum span of apcorr to have coefficient float
  --mjd_noon MJD_NOON   Fraction to add to integral MJD to get start of
                        "night"
  --device DEVICE       Device holding photometric reference point
  --xpix XPIX           x coordinate of photometric reference point
  --ypix YPIX           y coordinate of photometric reference point
```

A further explanation of the arguments:
* `dbfile` is the name of the `.db` file that contains the tables describing all exposures and instruments (or the `.fof` or other downstream FITS files that propagate this information).
* `band` is the band for which the prior will be configured.  Only exposures using instruments in this band will be considered.
* `priorFile` is the output filename that will be the value of `PhotoFit`'s `priorFile` parameter.
* `sigma`, `extinction`, `apcorr` arguments let you specify the _sigma_, _a_, and _c_ values that are given to each night's prior.  If you do not specify an `extinction` value, a default is chosen that is typical for the chosen band.  Enter positive values - sign flips are applied where appropriate.  If `apcorr` is not given, the default is _c=1.5_.  The color coefficient and nightly _zeropoint_ values are always set to zero.
* `free` is a string with any or all of these, separated by commas: `zeropoint,airmass,color,apcorr`.  The ones of these you give in your list will indicate which of _zeropoint,a,b,c_ are set as free parameters during the `PhotoFit`.  The rest are held constant at the input values.
* `airmass_span, apcorr_span` - it doesn't make sense to have the airmass or apcorr coefficients be free parameters if there is no variation in these values among the exposures of a night.  If the (max-min) of these values within a night's data are less than the values of these arguments, then the respective coefficients are removed from the `free` list for that night.
* `absolutes` is a list of comma-separated exposure names which you suggest be used as the absolute references in the prior.  `nightlyPrior.py` will try these first (in order), though it will throw away any in the wrong band or already tied down to another absolute reference because of overlapping nights or fields.  If your suggestions are absent or run out, the code picks its own exposures to use as absolute references until all of the band's exposures are freed of shift degeneracy.
* `mjd_noon` tells how to divide data into "nights."  If you have the (default) value of 0.7, then all exposures taken with 57332.7 < MJD < 57333.7 will be assigned to the night 57332.
* `device, xpix, ypix` - these specify the location on the array that is used to define the dm each exposure.  You can omit them and reasonable defaults (for DECam) will be chosen.

## YAML format for prior files

The root node of the YAML file is a dictionary.  Each key is the name of the prior constraints for a given "night."  The values are dictionaries, with the following keys and values:

* `Sigma`: the _sigma_ RMS transparency fluctuation (in mag - defaults to 0.001)
* `Exposures:` A YAML sequence (list) of exposure names to include in this night.  Each entry on the list is treated as a regular expression, matched against the exposures in the input file.
* `Zeropoint, Airmass, Color, Apcorr` give the starting values for the _zeropoint_ and the _a,b,c_ coefficients for this night's prior.  Each defaults to 0 if not given.  The default values are appropriate to the use of this "night" as a list of absolute reference exposures.
* `Free` is a sequence of strings, which should be zero or more of `zeropoint, airmass, color, apcorr`.  Those on the list will be treated as free parameters for this night in the optimization of chi^2.
* `Device, XPixel, YPixel` specify the device (string) and pixel location (floats) at which the dm value will be assessed for each exposure of the night.  `Device` defaults to `S2`.  Pixel locations <0 will indicate that the center of the device should be used, and these are the defaults.

Here is an example of a very simple prior file, which puts all of the exposures into a single "night," applies a fixed airmass correction typical for _g_ band, and lets the code derive an overall zeropoint shift and aperture correction factor to best homogenize the catalogs.  The reference array position is the center of chip S5.  Note that airmass coefficients are negative according to the formulae given above.

```yaml
Absolute:
  Exposures: D223447
RelativeAll:
  Sigma: 0.002
  Zeropoint: 0.
  Airmass: -0.2
  Color: 0.
  Apcorr: 1.5
  Free: [zeropoint,apcorr]
  Exposures: .*
  Device: S5
```
