### lightquery and aliases
Lightquery can be used via many of its aliases : 
* `µ`
* `lq`
* `lQuery`
* `lightquery`
* `lightQuery`
* `LightQuery`

### immutableLightquery and why it is so important
`immutableLightquery` is a [clone](https://github.com/Voltra/lightquery/wiki/Cloning-lightquery-and-independant-instances) of `lightquery`, made using the global method `createOtherLightquery` (cf. [cloning lightquery](https://github.com/Voltra/lightquery/wiki/Cloning-lightquery-and-independant-instances)), that is **completely** immutable (cannot be reassigned a value, cannot modify its properties, etc...).

Its sole purpose is to serve as a reference for `cloning` and `plugin management`.