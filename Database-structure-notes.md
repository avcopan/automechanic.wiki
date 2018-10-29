# Species

Format for the CSV file:

| `name_` | `conn_` | `spin_` | `stereo_` | `state_` |
| -- | -- | -- | -- | -- |
| `str` | `inchi-main` | `#` | `inchi-stereo` | `sym-#-#` |
| `str` | `inchi-main` | `#` | `inchi-stereo` | `sym-#-#` |

Where `conn_` is the InChI main layer, `stereo_` is the InChI stereochemistry layer, `spin_` is the multiplicity, and `state_` is the symmetry group (`c1-`, `cs-`, ...,`d2h-`) followed by the irrep number (following Molpro's designation) and the number of states within that irrep.  The `stereo_` and `state_` specifications are optional.

The same name can be used for multiple stereoisomers and electronic states when these need to be treated together.

Directory tree structure:

`formula` / `conn_` [hash key] / `spin_` / `stereo_` / 