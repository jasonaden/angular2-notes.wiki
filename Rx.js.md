### Introduction 

This page will have data related to Rx.js as it is currently used with A2. 

### References
1. Very nice, simple introduction to Observables: https://egghead.io/lessons/javascript-introducing-the-observable

1. What is RX.js: https://egghead.io/lessons/rxjs-what-is-rxjs

### Example

Simple example showing how to create an Observable. 

```
console.clear();

var ob;
var source = Rx.Observable.create(function(observer) {
  ob = observer;
  var c = 1;
  var i = setInterval( function() {
    observer.onNext(c++);
    if( c > 4 ) clearInterval(i)    
  }, 1000)

})

var sub = source.subscribe(function(x) {
  console.log("next", x)
}, 
function() {
  console.log('error', arguments); 
}, 
function() {
  console.log('done', arguments); 
})

console.log("same?", sub === ob);  // true
```