## Random Important Stuff
### lightquery and aliases
Lightquery can be used via many of its aliases : 
* `µ`
* `lq`
* `lQuery`
* `lightquery`
* `lightQuery`
* `LightQuery`

### immutableLightquery and why it is so important
`immutableLightquery` is a [clone](#) of `lightquery`, made using the global method `createOtherLightquery` (cf. [cloning lightquery](#)), that is **completely** immutable (cannot be reassigned a value, cannot modify its properties, etc...).

Its sole purpose is to serve as a reference for `cloning` and `plugin management`.