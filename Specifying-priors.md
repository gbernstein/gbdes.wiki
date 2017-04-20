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

