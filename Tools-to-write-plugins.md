## The plugin system
The first set of tools to create plugins is : the plugin system.
It is constituted of two main [global methods](https://github.com/Voltra/lightquery/wiki/Random-Important-Stuff#global-method) : 
```javascript
//registers/adds the plugin to the desired lightquery clone
µ.registerPlugin(/* params */);

//removes the plugin from the desired lightquery clon
µ.removePlugin(/* params */);
```

For more informations, consult the documentation pages related to [registerPlugin](#) and [removePlugin]().

## Inner functioning of lightquery
* Inside of a [global method](https://github.com/Voltra/lightquery/wiki/Random-Important-Stuff#global-method)
    * `this` points to the current [lightquery clone](https://github.com/Voltra/lightquery/wiki/Cloning-lightquery-and-independant-instances)
    * use `this(args)` to create a [lightqueryObject](#) from `args`
    * use `this.cssVar()` to call the [global method](https://github.com/Voltra/lightquery/wiki/Random-Important-Stuff#global-method) [`cssVar`](#) on the current [lightquery clone](https://github.com/Voltra/lightquery/wiki/Cloning-lightquery-and-independant-instances)
* Inside of an [instance method](https://github.com/Voltra/lightquery/wiki/Random-Important-Stuff#instance-method)
    * use `this.lightqueryID(data)` to create a [lightqueryObject](#) from `data`
    * use `this.lightqueryID(this.selector)` to get an "updated version" of the current [lightqureyObject](#)
    * using methods from `Array.prototype` on `this` makes really easy the manipulation of the set of matched elements (**WARNING** : I would discourage the use of methods that directly modify the set of matched elements)

## [lqHelpers](#)
`lqHelpers` is a "namespace object" that contains a lot of handy methods and properties to ease your job at writing plugins.

For instance, `lqHelpers.spacedListString.toArray` can turn <code>"I am &nbsp;&nbsp;&nbsp;  parameter  &nbsp;&nbsp; one"</code> into `["I", "am", "parameter", "one"]`