Here I will show you how to write simple [global plugins](https://github.com/Voltra/lightquery/wiki/Random-Important-Stuff#global-method) and [instance plugins](https://github.com/Voltra/lightquery/wiki/Random-Important-Stuff#instance-method). But first, I suggest you check out the [tools to write a lightquery plugin](https://github.com/Voltra/lightquery/wiki/Random-Important-Stuff#);


## Global plugin
```javascript
µ.registerPlugin("compose", function(...fn){
  return function(...args){
    const init_hash = "notComposed_hash_donotcopy"
    let r = init_hash;
    for(let f of fn)
      r = (r===init_hash ? f(...args) : f(r));
    return (r===init_hash ? null : r);    
  }
}, "global");

const alertHello = µ.compose(()=>"Hello", alert.bind(window));
alertHello(); //alerts "Hello"
```

## Instance plugin
```javascript
µ.registerPlugin("myFilter", function(predicate){
  if(this.length){
    let data = [];
    for(let i = 0 ; i < this.length ; i+=1)
      if(predicate(this[i], i, this))
        data.push(this[i]);
    return this.lightqueryID(data);
  }
  return null;
});// the plugin-mode specifier is defaulted to "instance"

µ([1,2,3]).myFilter(elem=>elem===2); //returns µ([2])
```