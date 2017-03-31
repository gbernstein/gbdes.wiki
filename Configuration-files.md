The first step of using `gbdes` codes is to create **configuration tables** that constitute a little relational database about all of the extensions, exposures, instruments, devices, and fields that you are matching together.  The program [configure.py](https://github.com/gbernstein/gbdes/glob/master/src/configure.py) is run first to create this file, which we'll usually give the suffix `<basename>.config`.

You will need to tell `configure.py` where all of your catalogs are, what fields you have defined, and where it should look for all the information that will be needed by the code later.  You do this by giving `configure.py` one or more YAML-format configuration files of your own.  The command line for this step is

```csh
% configure.py input1.yaml [input2.yaml ...] <basename>.config
```

The formats of these input files are described below.  One important thing to remember is that the information in these files is given **increasing priority** as we go through the list - anything defined in input2.yaml will override a definition in input1.yaml, etc.

This program will run straightforwardly but can take a long time because it needs to access the headers of all the extensions of all the FITS files that you are using as input.

YAML format is very simple to read and write by hand, [here](http://docs.ansible.com/ansible/YAMLSyntax.html) is a quick introduction.  `gbdes` does not use any fancy features like cross-references.

The YAML input files each are in the form of maps.  You must supply three kinds of information, corresponding to three keys in the root-level YAML map:
* `Fields`: Each entry describes one field for object matching
* `Files`: Each entry describes where to find one (or more) input catalogs
* `Attributes`: Each entry describes an input characteristic of one or more of the input catalogs, either giving the information outright or saying where to find it in a catalog header or column.

## Field specifications

## File specifications

## Attribute specifications

### Variable substitution

