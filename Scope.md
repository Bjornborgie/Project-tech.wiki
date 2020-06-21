
Important to know is that and context are not the same thing. Scope means what variables, functions, and objects I have access to(Ahmad, 2017)? When you declare a variable it will by default be made in the root scope.(Pavlutin, 2020) We will call this a global variable. Scope has some serious advantage, it will make your code easier to debug, it will prevent be saver (principle of least access) and it is better for performance.(Ahmad, 2017) (Tsai, 2018)

### Global scope
There is only one global throughout the document. A variable declared outside of its function is the global scope. Global scope lives as long as your application lives. (Pavlutin, 2020)
```
var fruit = 'apple'
console.log(fruit);        //apple

function getFruit(){
    console.log(fruit);    //fruit is accessible here
}

getFruit();                //apple
```
(Tsai, 2018)

### Local scope
Variables defined inside a function are in the local scope. Every function has a different local scope. That means that you can the same variable names declared in (local scope) over and over again. Local Scope lives as long as your functions are called and executed.

```
function getFruit(){
var fruit = 'apple'
    console.log(fruit);    
}

getFruit();                

console.log(fruit);        //fruit is not defined
```
(Tsai, 2018)

### Block scope

Block scope is for example an if-else statement a function or some kind of loop. Before ES6 the block scope was the same scope as the block was already in. But since let and const these blocks will create a new scope. Which means let and const only exist inside this block. We say that var is function scoped and let and const are block scoped.
(Tsai, 2018)

```
function foo(){
    if(true){
        var fruit1 = 'apple';        //exist in function scope
        const fruit2 = 'banana';     //exist in block scope
        let fruit3 = 'strawberry';   //exist in block scope

    }
    console.log(fruit1);
    console.log(fruit2);
    console.log(fruit3);
}

foo();
//result:
//apple
//error: fruit2 is not defined
//error: fruit3 is not defined
```
(Tsai, 2018)

### Parent and child (Lexical scope)

Another point to mention is the lexical scope. Lexical scope means the children's scope have access to the variables defined in the parent scope.(Tsai, 2018) With a function we can make a child scope, in the example underneath we see that b is declared inside a function.  We try te access b from a different scope and that’s why we get undefined. But thanks to lexical scope child scope can access the variables from its parent scope,  its parent and so on till you are at the global scope. You also have global scope and local scope the difference compared to child and parent scope. Is that a function could be a parent scope of another function, the child function has access to its parent scope elements. Compared to the global scope, as sad is only one global scope. The global scope can’t be inside a function as a parent scope does.  An important thing is that a child's note or parents cope doesn’t replace the global and local scope. These terms are here to make it easier to explain that the child scope has access to its parent scope.(Ahmad, 2017)(Tsai, 2018)


```
//parent
var a = 1;

function foo (){
//child
var b = 2;

}


foo()
console.log(b);// undefined
```


```
//parent
var a = 1;

console.log(a); // 1

function foo (){
//child

var a = 2;

console.log(a); // undefined this is called a scope conflict because the same variable gets the a value different value depending on the scope

}

foo()
console.log(a); // 1 JavaScript searches in my current scope if the variable a is assigned and what value it has. If this log was in a child and it couldn’t find a value for its a child it will go to its parent's scope and if it couldn’t find it there it will go to its parent scope etc.

```

```
function foo (){
//child
 b  = 2;

}

foo()
console.log(b);// When we assign a variable without using for or let it will automatically be a global variable. 
```
(LearnCode.academy, 2014, 03:15–05:21)


### Sources
Ahmad, H. (2017, 15 februari). Understanding scope in javascript. Geraadpleegd op 20 juli 2020, van https://scotch.io/tutorials/understanding-scope-in-javascript

Pavlutin, D. (2020, 24 april). JavaScript Scope Explained in Simple Words. Geraadpleegd op 20 juli 2020, van https://dmitripavlutin.com/javascript-scope/

Tsai, M. (2018, 27 november). JavaScript: Introduction to Scope (function scope, block scope). Geraadpleegd op 20 juli 2020, van https://dev.to/sandy8111112004/javascript-introduction-to-scope-function-scope-block-scope-d11#:%7E:text=Block%20Scope,only%20within%20the%20corresponding%20block

LearnCode.academy. (2014, 24 juli). Javascript Scope Tutorial - What Makes Javascript Weird...and Awesome Pt 4 [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=SBwoFkRjZvE