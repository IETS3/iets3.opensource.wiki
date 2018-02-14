-----

### IETS3 Source distribution (for developers):

**Install mbeddr and MPS**

* Install MPS from [here](https://www.jetbrains.com/mps/download/)
* Clone mbeddr
```
git clone https://github.com/mbeddr/mbeddr.core.git`
```
and install it by following these [instructions](https://github.com/mbeddr/mbeddr.core/wiki/Building-mbeddr)

* Setup the following path variable in MPS:

```
mbeddr.github.core.home = <path_to_local_mbeddr_clone>
```

and the following global variables in MPS (in the given order):

```
sl-all = <path_to_local_mbeddr_clone>/code/plugins/sl-all

mbeddr.core = <path_to_local_mbeddr_clone>/code/languages
```

**Install IETS3**

* Clone the iets3.opensource repository
```
git clone https://github.com/IETS3/iets3.opensource.git`
```
* Adjust the paths in
```
<path_to_local_iets3.opensource_clone>/projectlibraries.overrides.properties
```
to reflect the location of your local mbeddr clone and of the iets3.opensource repository

* Built iets3.opensource by following [these instructions](https://github.com/IETS3/iets3.opensource/wiki/Building-IETS3)

* Clone the iets3.core repository

```
git clone https://github.com/IETS3/iets3.core.git`
```
* Adjust the paths in
```
<path_to_local_iets3.core_clone>/projectlibraries.overrides.properties
```
to reflect the location of your local mbeddr clone and of the iets3.opensource repository

* Built iets3.core by following [these instructions](https://github.com/IETS3/iets3.core/wiki/How-to-build-IETS3-Core)

* Setup the following path variables in MPS:

```
iets3.github.opensource.home = <path_to_local_iets3.opensource_clone>

iets3.github.core.home = <path_to_local_iets3.core_clone>
```

and the following global variables in MPS:

```
iets3.opensource = <path_to_local_iets3.opensource_clone>/code/languages

iets3.core = <path_to_local_iets3.core_clone>/code/languages
```