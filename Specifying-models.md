The [`PhotoFit`](https://github.com/gbernstein/gbdes/blob/master/src/PhotoFit.cpp) and [`WCSFit`](https://github.com/gbernstein/gbdes/blob/master/src/WCSFit.cpp) programs optimize the parameters of mappings from cataloged magnitudes and coordinates, respectively, into calibrated magnitudes or sky positions that are consistent across exposures and across array positions.  We need to tell these programs what functions and parameters define the maps the are optimizing.

## PixelMaps and PhotoMaps

An astrometric (photometric) transformation is embodied as an instance of the class `PixelMap` (`PhotoMap`) defined in the [`astrometry`](https://github.com/gbernstein/astrometry) ([`photometry`](https://github.com/gbernstein/photometry)) repository.  There are LaTeX documents defining these classes in detail in the `doc/` directories of each repository.  A quick summary is given here.

`PixelMap` is a base class representing any parameterized transformation from an input 2d position _(xpix,ypix)_ to an output pair _(xworld,yworld)_.  Derived from this are the **atomic** transformations such as the `Identity` map, a `LinearMap`, `PolyMap`, etc.  Each has some number of free parameters (0 in the case of `Identity`).

The `ColorTerm` is a `PixelMap` which defines its transformation by being given a reference color and some other `PixelMap* pm`.  Its transformation is defined by scaling `pm`'s transformation linearly with the object's `color`:
```C++
      double c = color-reference; 
      pm->toWorld(xpix,ypix,xworld,yworld);
      xworld = xpix + c*(xworld-xpix);
      yworld = ypix + c*(yworld-ypix);
```
Its free parameters are those of the `PixelMap` being scaled.

Most important is the **composite map**, which represents the serial application of any number of other `PixelMaps,` known as its _elements._ Its free parameters are the union of those of its elements.  This allows `WCSFit` to fit models that are assembled from building blocks that may be shared by other catalogs using the same device, or by other devices in the same exposure, etc.  The `PixelMapCollection` class allows us to treat as a unit all of the atomic maps that are involved in the astrometric solution, and the definitions of all the composite combinations that yield the final transformation for each input catalog.  Every atomic or composite member of the collection has a unique name.

The `PhotoMap` system is completely analogous, with the slight difference that a `PhotoMap` takes as arguments not just the input magnitude, but also a `PhotoArguments` object holding all the variables upon which the transformation might depend:
```C++
  class PhotoArguments {
  public:
    double xDevice;
    double yDevice;
    double xExposure;
    double yExposure;
    double color;
  };
```

There is one class in the astrometric system, `WCS`, which has no photometric counterpart.  A world coordinate system (`WCS`) is a `PixelMap` which includes an association of the output _(xworld,yworld)_ coordinates to a definitive location on the celestial sphere.  To do this, each `WCS` supplements its `PixelMap` with a `Projection` object which defines the applicable map between the ICRS celestial sphere and the _(xworld,yworld)_ system.  Most commonly we will use the `Gnomonic` projection about a pole on the telescope axis or at the center of the field.  See the documentation in the `astrometry` repository.

## Pixel/PhotoMap serialized formats
Every `PhotoMap`, `PixelMap`, and `WCS` can be (de)serialized to (from) YAML format.  The `PixelMapCollection` and `PhotoMapCollection` classes know how to read and write themselves to/from these files, which we usually suffix with `.astro` and `.photo`, respectively.

The root node of an `.astro` YAML file is a dictionary (map, in YAML parlance, but I will use "dict" instead to avoid confusion with our pixel maps).  Each key in the dict is the name of one atomic or composite `PixelMap`.  The value associated with the key is another dict.  The value at the **type** key says which kind of `PixelMap` this is, and further key/value pairs give the specifications and parameters of this transformation.  Here is an example of part of an astrometric model file:


### Default values

## Variable substitution

## Examples

### Standard DECam photometric functions

### Standard DECam astrometric functions

## Reuse and recycle