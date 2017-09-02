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

### A bit of vocabulary
#### Global method
A global method is a method that is callable directly on the lightquery object : 
```javascript
µ.thisIsA_GlobalMethod();
```

They are usually used as singular purpose operations (unlike [instance methods](https://github.com/Voltra/lightquery/wiki/Random-Important-Stuff#instance-method) that are really likely to be chained).
#### Instance method
An instance method is a method that is only callable on a [`lightqueryObject`](#):
```javascript
µ("div").thisIsAnInstanceMethod();
```

They are usually used as "modular operations" that will be probably chained if no specific result has to be given.
They are also the ones that are most likely to constitute a plugin (plugins that gives you global methods are very rare, but they still exist).