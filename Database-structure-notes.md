# Species

Format for the CSV file:

| `name_` | `conn_` | `stereo_` | `mult_` | `state_` |
| -- | -- | -- | -- | -- |
| `chemkin-str` | `inchi-main` | `inchi-stereo` | `#` | `sym-#-#` |
| `chemkin-str` | `inchi-main` | `inchi-stereo` | `#` | `sym-#-#` |

Where `name_` is an arbitrary name in CHEMKIN format, `conn_` is the InChI main layer, `stereo_` is the InChI stereochemistry layer, `spin_` is the multiplicity, and `state_` is the symmetry group (`c1-`, `cs-`, ...,`d2h-`) followed by the irrep number (following Molpro's designation) and the number of states within that irrep.  The `state_` specification is optional.

The same name can be used for multiple stereoisomers and electronic states when these need to be treated together in a reaction.

Directory tree structure:

* Each species can be specified as follows:

  * `formula` / `inchi-main-key` / `inchi-stereo-key` / `spin_` / `state_` /

* Within a given species directory you can then have

  * `method` /
    * `conformers` /
    * etc

We should also have somewhere to but named reference data that we didn't compute.

# Reactions

Format for the CSV file:

| `name_` | `spin_` | `state_` | `bonds_` |
| -- | -- | -- | -- |
| `chemkin-str` | `#` | `sym-#-#` | ? |
| `chemkin-str` | `#` | `sym-#-#` | ? |

Where `name_` is a CHEMKIN reaction name composed of species names defined in the species CSV file, `spin_` is the total multiplicity of the reactive system, `state_` is the overall electronic state of the system, and `bonds_` describes the bonds broken and formed in InChI-ER format.

Directory tree structure:

* Each reaction can be specified as follows:

  * `type`? / `formula` / `rinchi-main-key` / `rinchi-direction`? / `stereo combos` / `state_` /

* Each reaction path (?) can be specified as:

* Within a given reaction directory you can then have three pseudo-species directories:

  * `ts` /
  * `pre-complex` /
  * `post-complex` /

* Within a given species directory you can then have
  * `method` /
    * `conformers` /
    * etc
