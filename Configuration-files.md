The first step of using `gbdes` codes is to create **configuration tables** that constitute a little relational database about all of the extensions, exposures, instruments, devices, and fields that you are matching together.  The program [configure.py](https://github.com/gbernstein/gbdes/glob/master/src/configure.py) is run first to create this file, which we'll usually give the suffix `<basename>.config`.

You will need to tell `configure.py` where all of your catalogs are, what fields you have defined, and where it should look for all the information that will be needed by the code later.  You do this by giving `configure.py` one or more YAML-format configuration files of your own.  The command line for this step is

```csh
% configure.py input1.yaml [input2.yaml ...] <basename>.config
```

Each argument except the last is the name of an input file in YAML format. The last argument is the output FITS filename.
The formats of these input files are described below.  One important thing to remember is that the information in these files is given **increasing priority** as we go through the list - anything defined in input2.yaml will override a definition in input1.yaml, etc.

This program will run straightforwardly but can take a long time because it needs to access the headers of all the extensions of all the FITS files that you are using as input.

YAML format is very simple to read and write by hand, [here](http://docs.ansible.com/ansible/YAMLSyntax.html) is a quick introduction.  `gbdes` does not use any fancy features like cross-references.

The YAML input files each are in the form of maps.  You must supply three kinds of information, corresponding to three keys in the root-level YAML map:
* `Fields`: Each entry describes one field for object matching
* `Files`: Each entry describes where to find one (or more) input catalogs
* `Attributes`: Each entry describes an input characteristic of one or more of the input catalogs, either giving the information outright or saying where to find it in a catalog header or column.

## Field specifications

Each exposure must be assigned to a field.  Here is where you say what the fields are.  Here's an example:
```yaml
Fields:
- name:  0640-34
  coords:    06:40:00  -34:00:00
  radius: 2.
- name:  0730-50
  coords:    07:30:00 -50:00:00
  radius: 2.
- name:  1327-48
  # Outskirts of Omega Cen:
  coords:    13:27:00 -48:45:00
  radius: 2.
```
As you can see, `Fields` is a key in the root-level YAML map node.  The value associated with this key is a list. Each entry of the list describes one field.  The field description is a map, which must contain these keys:

* **name:** A string name for this field.
* **coords:** ICRS coordinates of the center of the field, in **hours, degrees** for RA, Dec respectively.  Any format that `astropy.coordinates.Coords` can read is good here.  
* **radius:** The half-width of a box that contains all the objects you want to match in this field, in **degrees.**  The matching code in `WCSFoF` needs to know this and will fail if anything falls outside the box, so be generous.

You can have as many fields as you want in the list, and each input YAML file can have its own distinct `Fields` key - they'll be merged. [Note the use of `#` to denote a comment line in YAML.]

## File specifications
Next you need to say where all the input FITS catalogs can be found.  Here is an example:

```yaml
Files:
- glob: CATS/D00*.cat
  expkey: < EXPNUM
  translation: '(.*)=D\1'
# The Gaia catalog extracted for this zone
- glob:  CATS/*.gaia.cat
  expkey: gaia
```
Under the `Files` key of the root node is a list of entries.  Each is a YAML map node, with these keys:

* **glob:** A UNIX-style filename glob (or a single filename) - everything that matches it will be assumed to be a FITS file with valid object catalogs as described in [[Preparing catalogs.]]  As a special bonus, you specify numerical ranges in parentheses such as 
```yaml
- glob: D00453(255-272).*.cat
```
which will be expanded by matching all globs D00453255.*.cat, D00453256.*.cat, ... D00453272.*.cat.  It's ok to have zero matches for a glob.
* **expkey:** Tells how to assign the attribute `EXPOSURE` to the catalogs found in the matching files.  There are multiple ways to specify this:
  * Just give a string-valued name, such as `gaia` that is assigned to the second glob above.
  * If the string begins with `>`, such as in the first example, it means that the value will be read from the specified FITS header keyword.  Recall that the catalog's extension header is searched first, and then the primary header is searched for the keyword.  In the example above, the value under header keyword `EXPNUM` is taken as the value of the `EXPOSURE` attribute.
  * The special value `_FILENAME` means that the name of the FITS file will be taken as the value of `EXPOSURE`
  * Enter nothing: the default value is `expkey: > EXPNUM` since DECam exposures all record a unique serial exposure number in the header (which is treated as a string here).
* **translation:** _(optional)_ specifies a regular expression operation that can be performed on the value retrieved from the specified `expkey.`  The format is _<regex>=<replace>_, where _<regex>_ and _<replace>_ follow the syntax for Python's regular expression module.  In the example above, the `EXPNUM` string will be prefixed by `D` so that we end up with something like `EXPOSURE="D453255"`. [Obviously your regular expression cannot include the `=` character.]

The `Files` lists from your input YAML files will be concatenated.  If an input file matches more than one glob, it will be used multiple times in the subsequent fitting processes, which is probably not what you want.  

## Attribute specifications

The bulk of your configuration inputs will specify **attributes** that are to be associated with each input extension.  Each attribute will end up being a column in the _Extensions_ table of the output config file.  Here's a part of our standard list of attributes, which we'll use to illustrate the ways you can specify attributes.

```yaml
Attributes:
- key:    INSTRUMENT
  value:  < BAND
  translation: '^\s*(.).*$=\g<1>${EPOCH}'
- key:    BAND
  value:  < BAND
  translation: '^\s*(.).*$=\1'
- key:    FIELD
  value:  _NEAREST
- key:    DEVICE
  value:  < DETPOS
- key:    RA
  value:  < RA
- key:    DEC
  value:  < DEC
- key:    EPOCH
  value:  < CALEPOCH
  default: '00000000'
# Now overrides that apply to the Gaia reference fields
- key:  INSTRUMENT
  select: gaia.*
  value: REFERENCE
- key:  BAND
  select: gaia.*
  value: REFERENCE
- key:  WCSIN
  select: gaia.*
  value: _ICRS
- key:  XKEY
  select: gaia.*
  value: RA_ICRS
- key:  YKEY
  select: gaia.*
  value: DE_ICRS
```

As with `Fields` and `Files`, the `Attributes` key at YAML root level has a value that is a list of attributes, and the lists from your multiple input files are concatenated. Each attribute on the list has the following keys:

* **key:** The name of the attribute.
* **value:** The value to be assigned to the attribute.  You can either
  * Specify a constant value directly
  * A value beginning with `<` is followed by the name of a header keyword whose corresponding value will be given to the attribute.  Recall that the extension's header will be searched first, then the primary header.  
  * Certain attribute keys have special values that begin with `_`.  A table of these is below.
* **default:** _(optional)_ When the `value` for an attribute refers to a header keyword, and the keyword is not found in either extension header or the primary header, then the value specified as `default` is used.  If no default is given, an error results.
* **translation:** _(optional)_ The value for the attribute that was given, retrieved from a header, or defaulted can be optionally translated by a regular expression match and replacement.  The format is _<regex>=<replace>_, as above.  Note that all attribute values are treated as strings at this point.
* **vtype:** _(optional)_ The attribute value is assigned the type given here.  It should be a python builtin type, such as `float` or `int`.  The default is `str`.
* **select:** _(optional)_ A regular expression which is applied to the `EXPOSURE` value for each extension.  The value specified here is assigned to the key *only* if the expression matches.  This allows you to specify values that will be used only for particular subsets of the input files.  In the example above, the `select: gaia.*` entries for the `XKEY` and `YKEY` values mean that for the Gaia catalogs, we'll be searching for coordinates under the columns `RA_ICRS` and `DE_ICRS` instead of the values used for the other fields.

### Variable substitution