It is possible to have multiple independent "instances" of `lightquery`, I'll refer to those as `clone` (to avoid confusion with "real" instances like `µ("*")`).

These clones are created using the [global method](#) [`createOtherLightquery`](#). In fact you might have already encountered one : [immutableLightquery](https://github.com/Voltra/lightquery/wiki/Random-Important-Stuff#immutablelightquery-and-why-it-is-so-important). It is a special clone that was made from the original `lightquery`.

Here is an example of how (and why) to clone `lightquery`:
```javascript
/*some code, already uses lightquery via lq*/
//You are about to require in a plugin that is crucial
//to your application but is infamous for causing
//interferences with other plugins
//therefore you clone your lightquery prior to requiring it
const backupLQ = lq.createOtherLightquery("backupLQ");
require("mydangerous-light_query-plugin")(lq);
/*use backupLQ except if needs this plugin, then use lq*/
```

***

One nice feature is that you can totally cleanse your clone of lightquery, letting the garbage collector clean the plugins it had prior to the cleanse:

```javascript
let x = µ.createOtherLightquery("x");
//some plugins
//some code
x = immutableLightquery.createOtherLightquery("x");
//x is cleansed of all non-core functionalities !
```