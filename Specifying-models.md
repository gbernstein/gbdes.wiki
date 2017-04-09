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

```yaml
Y/N10:
  Type: Composite
  Elements:
    - Y/N10/rings
    - Y/N10/lowedge
    - Y/N10/highedge
    - Y/N10/poly
    - Y/N10/color
Y/N10/color:
  Type: Color
  Reference: 0.61
  Function:
    Type: Linear
    Coefficients: [-2.008252062591854e-05, 0.9999740470268519, 1.701381720487465e-06, -2.694100229930706e-06, -3.356349311374476e-06, 0.9999901630314523]
Y/N10/highedge:
  Type: Template
  HasSplit: false
  Filename: astroedges1.yaml
  LowTable: N10/high
  Parameter: 0.5633780401990416
Y/N10/lowedge:
  Type: Template
  HasSplit: false
  Filename: astroedges1.yaml
  LowTable: N10/low
  Parameter: 0.6481938934129615
Y/N10/poly:
  Type: Poly
  XMin: 0
  XMax: 2048
  YMin: 0
  YMax: 4096
  XPoly:
    SumOrder: true
    OrderX: 4
    Coefficients: [-0.1558206509818649, 4.168502331327966e-05, 0.1499827617412307, 3.638945627239186e-06, -2.272610751735557e-05, 4.516582229678883e-05, 3.22288388233415e-07, -3.107921789445971e-06, -2.928767631434694e-07, -1.224585288812819e-05, 5.552970056629137e-08, 3.586154123589477e-07, -1.231460667404401e-06, 3.348128795994819e-07, -2.221665894590155e-06]
  YPoly:
    SumOrder: true
    OrderX: 4
    Coefficients: [-0.2470774629040613, -0.07496679592088366, -1.145523849385519e-05, 1.649850381987998e-05, -1.513763009659413e-05, 2.305987859413278e-05, 8.673768555875327e-07, 6.095134121341583e-07, 5.046683868891156e-06, 5.890847923904075e-08, 3.29613841691984e-07, 1.249286266200388e-06, -7.765236502772289e-07, 7.381100665336743e-07, -8.099278208994903e-08]
```
We see that this snippet defines a composite map named _Y/N10_ (for the N10 device in the Y filter) which contains a color term (linear in coordinates) and then templated functional forms for tree rings and edge distortions, and finally a 4th-order polynomial map from the pixel coordinates (which will leave us in an array-wide coordinate system).

The output of a typical `WCSFit` or `PhotoFit` run will be a file containing hundreds or thousands of such specifications.

### Default values


## Variable substitution

## Examples

### Standard DECam photometric functions

### Standard DECam astrometric functions

## Reuse and recycle