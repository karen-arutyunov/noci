# noci - An executable

The `noci` executable is a <SUMMARY-OF-FUNCTIONALITY>.

Note that the `noci` executable in this package provides `build2` metadata.


## Usage

To start using `noci` in your project, add the following build-time
`depends` value to your `manifest`, adjusting the version constraint as
appropriate:

```
depends: * noci ^<VERSION>
```

Then import the executable in your `buildfile`:

```
import! [metadata] <TARGET> = noci%exe{<TARGET>}
```


## Importable targets

This package provides the following importable targets:

```
exe{<TARGET>}
```

<DESCRIPTION-OF-IMPORTABLE-TARGETS>


## Configuration variables

This package provides the following configuration variables:

```
[bool] config.noci.<VARIABLE> ?= false
```

<DESCRIPTION-OF-CONFIG-VARIABLES>
