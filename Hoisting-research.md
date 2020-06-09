
Hoisting is the principle that the variable declaration gets moved to the top of their scope when you JavaScript compiles at runtime. This doesn’t happen physically but figuratively and relates how the JavaScript compiler reads your code. JavaScript doesn’t hoist variable assignments What actually happens is that your functions and variables are added to memory during the compiling phase. (Sandhu, 2020) (Clanton, z.d.)


```
console.log(myName);
var myName = ‘Sunil’;
```

This will give undefined because JavaScript will read it like this (Sandhu, 2020)


```
var myName;
console.log(myName);
myName = ‘Sunil’;
```


### Undeclared variables 

All undeclared variables do not exist until we assigning hem is executed. Therefore, assigning a value to an undeclared variable implicitly creates a global variable. (Wakio, 2018)

```
function hoist() {
  a = 20;
  var b = 100;
}

hoist();

console.log(a); 
/* 
Accessible as a global variable outside hoist() function
Output: 20
*/

console.log(b); 
/*
Since it was declared, it is confined to the hoist() function scope.
We can't print it out outside the confines of the hoist() function.
Output: ReferenceError: b is not defined
*/
```


### Functions

Functions declarations will also be hoisted but these go to the very top, above the variable declarations.  (Wakio, 2018)

```
function hey() {
console.log('hey ' + myName);
};
hey();
var myName = 'Sunil';
```


The function here will return undefined because it knows there is a variable called myName (the variable is hoisted at the top of its scope) but has not yet assigned a value. (Colagrossi, 2020)


This will work because the JavaScript interpreter will host the function declaration to the top of its scope.  (Sandhu, 2020)

```
hoistFunc(); // "Functions hoist too!"
function hoistFunc() {
    console.log("Functions hoist too!");
}
```



But a function expression won’t work, function expressions won’t be hoisted. Only the variable declaration is hoisted. You won’t be able to call the variable until the value is assigned. When you call a function expression you will get undefined. (Colagrossi, 2020)

```
Bjorn(); // "Undefined"
var Bjorn = function hoistFunc() {
    console.log("Functions hoist too!");
}
```


```
var foo = 1;
(function() {
    console.log( foo );
    var foo = 10;
})();
```


This one is a little bit more complicated the function will return undefined. Var foo inside the function will be hoisted at the top of the function. As seen as in the rewritten part of the function below. (Clanton, z.d.) (2018)



```
var foo = 1;
(function() {
var foo;
    console.log( foo );
    foo = 10;
})();
```







### let and const

The principle of hoisting works also for let and const, but they got declared at the top of their scope but behave differently. As we saw we get a value of undefined if we have a call a variable before we assign a value to it. If we use let or const instead we got a Reference Error stating that the variable is uninitialized.



### Undefined vs reference error

##### Variable
In JavaScript an undeclared variable is assigned the value of undefined, when you execute the undefined variable it will give you the type of undefined. 

##### Reference error
You get a reference error when you try to access a nonexistent variable. 

When can prevent errors or unexpected outcomes as much as possible to declare and assign the variables at the top of their scope (Wakio, 2018)

```
//in order to avoid it  
function fun(){ 
    var name = 'Mukul Latiyan'; 
    console.log(name); // Mukul Latiyan 
} 
fun(); 
```


### Sources

Clanton, J. (z.d.). Variable and Function Hoisting in JavaScript - A Drip of JavaScript. Geraadpleegd op 9 juni 2020, van http://adripofjavascript.com/blog/drips/variable-and-function-hoisting.html


Colagrossi, M. (2020, 6 februari). How Does Function Hoisting Work in JavaScript? Geraadpleegd op 7 juni 2020, van https://www.developintelligence.com/blog/2016/10/how-does-function-hoisting-work-in-javascript/


Grump, J. (2020, 25 februari). How does hoisting work in JavaSript. Geraadpleegd op 9 juni 2020, van https://levelup.gitconnected.com/how-does-hoisting-work-in-javascript-es6-b0e06727e071


J. (2018, 3 april). Function Hoisting: Declarations vs. Expressions - JBallin. Geraadpleegd op 9 juni 2020, van https://medium.com/@PrintSupWorld/function-hoisting-declarations-vs-expressions-7f4d385a5d7f


Sandhu, S. (2020, 5 juni). What is Hoisting in JavaScript? - JavaScript In Plain English. Geraadpleegd op 9 juni 2020, van https://medium.com/javascript-in-plain-english/https-medium-com-javascript-in-plain-english-what-is-hoisting-in-javascript-a63c1b2267a1


Wakio, M. (2018, 18 januari). Understanding hoisting in JavaScript. Geraadpleegd op 9 juni 2020, van https://scotch.io/tutorials/understanding-hoisting-in-javascript
