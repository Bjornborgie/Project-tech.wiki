Context is related to objects. It refers to the object to which the function belongs. When we talk about the context in JavaScript, it gets often referenced with the keyword this because this holds the value of context. Functions in JavaScript often run in a specific context and with the keyword this we have access to it. (chisholm, 2018)By default the function runs within the object it sits in but this can be changed. When for example a function in the global context and it runs and I console.log this I still get the value of the window object. (LearnJS.org, z.d.) (MDN, 2020)

`console.log(this);  //  Window {parent: Window, opener: null, top: Window, length: 0, frames: Window, …} `
(LearnCode.academy, 2014, 03:15–05:21)


By default the function runs within the object it sits in but this can be changed. When for example a function in the global context and it runs and I `console.log` this I still get the value of the window object because the function is created in the window object so a part of it. (MDN, 2020)

```
function foo() {
console.log(this); // The scope has changed but the context is the same 
}
```

a is also part of the window object, a is created in the global context so it is part of `window` object. When can enter a value of a with `this.a`


```
let a = 1;
console.log(this.a); //1
```

(LearnCode.academy, 2014, 03:15–05:21)


### Adding values and objects to the context

We can also put some values inside our context: 
this.table = ‘window table’;
console.log(window.table); // We get window table inside the console because table is added into the window context.

```
let johnsroom = {
table : “johns table”
};
console.log(this.johnsroom.table); // Cannot read property of undefined because the table is inside the johns room context. We can access it with johns room.table
```



### functions inside context

Different functions mean different results because the value of this is different and the value of the table is different.


```
let garagetable = {
table : “garage table”,
cleantable() {
console.log(this.table)//Garage table 
}
};


let johnsroom = {
table : “johns table”,
cleantable() {
console.log(this.table)
}

};
 
johnsroom. cleantable() // johnstable
garagetable.cleantable() //garagetable

```




Now put our function inside an object, this will change its context. If we console.log call our function now we get instead of the window object the obj object. (chisholm, 2018)

```
var obj = {
foo: function (one, two, three) {
console.log(this)
}
obj.foo(); // here we
```




### call, apply, bind 

All standard functions in JavaScript run under the Window context. Functions defined under an object or another function will use the context to the object it was created in. We can do this wit .apply or .call. Important to know is that .call and .apply executes the function in the given context.

#### .call
call method changes the context as the first parameter and as the second argument the parameters for the function.

```
var obj = {
foo: function (one, two, three) {
console.log(this)
}
}
obj.foo.call(window, 1,2,3); //Changes the execution value  of foo to window instead of obj and 123 are the arguments of the function foo.
```

#### .apply
Call and apply are the same thing but the syntax is a little bit different. With apply, you have to put the arguments into an array.

```
var obj = {
foo: function (one, two, three) {
console.log(this)
}
}

obj.foo.apply(window, [1,2,3]);;  //Changes the execution value  of foo to window instead of obj and 123 are the arguments of the function foo.
```


#### .bind
bind is different, it returns a copy of the function with a changed context depending on the parameter which is given. 

```
var obj = {
foo: function (one, two, three) {
console.log(this)
}
}

var myboundfoo = obj.foo.bind(window);
myboundfoo() // it returns the function foo but with a context of the window object. 
```
(LearnCode.academy, 2014, 03:15–05:21)

### Sources

chisholm, K. (2018, 28 februari). What is the difference between scope and context in JavaScript. Geraadpleegd op 20 juli 2020, van https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/

LearnCode.academy. (2014, 25 juli). Javascript Context Tutorial - What makes Javascript Weird...and Awesome Pt5 [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=fjJoX9F_F5g&feature=emb_rel_pause&t=124s

LearnJS.org. (z.d.). Function Context - Learn JavaScript - Free Interactive JavaScript Tutorial. Geraadpleegd op 21 juli 2020, van https://www.learn-js.org/en/Function_Context

MDN. (2020, 2 juni). This. Geraadpleegd op 20 juli 2020, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this
