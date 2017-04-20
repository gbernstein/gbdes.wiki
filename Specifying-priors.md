## What are photometric priors?

Optimal photometric calibration exploits two assumptions: first, that the majority of stars have negligible change in flux over the span of observations.  Second, that on a clear ("photometric") night, the extinction properties of the atmosphere are stable, and the sensitivity of the camera to flux changes very little.  The first assumption is enforced by our minimization of the chi^2 produced from the differences between calibrated magnitudes of distinct observations of a common star.  The **photometric prior** is an additional chi^2 term (or probability) that we include in the minimization to embody the stability of the atmosphere.  

The chi^2 minimization in [[PhotoFit]] requires an input file specifying the nature of the constraints on atmospheric stability that we wish to impose.  These files are also in YAML format.  You can easily compose your own (see below), but the easy way is to run the [`nightlyPrior.py`](https://github.com/gbernstein/gbdes/blob/master/src/nightlyPrior.py) code, which uses sensible assumptions to auto-generate your prior.  Before giving the (simple) instructions for auto-generating priors, we provide a mathematical description of the photometric prior.  The format of the YAML files is described at the end.

## Mathematical statement of the prior

The photometric prior has a separate term for each "night" _i_, where a night is a set of exposures expected to hew to a common photometric calibration.  We will index the exposures for a given night with _j_.  The magnitude shift for exposure _j_ is defined as


