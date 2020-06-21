
Important to know is that and context are not the same thing. Scope means what variables, functions, and objects I have access to? When you declare a variable it will by default be made in the root scope. We will call this a global variable. Scope has some serious advantage, it will make your code easier to debug, it will prevent be saver (principle of least access) and it is better for performance.

### Global scope
There is only one global throughout the document. A variable declared outside of its function is the global scope. Global scope lives as long as your application lives.

```
var fruit = 'apple'
console.log(fruit);        //apple

function getFruit(){
    console.log(fruit);    //fruit is accessible here
}

getFruit();                //apple
```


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


### Block scope

Block scope is for example an if-else statement a function or some kind of loop. Before ES6 the block scope was the same scope as the block was already in. But since let and const these blocks will create a new scope. Which means let and const only exist inside this block. We say that var is function scoped and let and const are block scoped.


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


### Parent and child (Lexical scope)

Another point to mention is the lexical scope. Lexical scope means the children's scope have access to the variables defined in the parent scope. With a function we can make a child scope, in the example underneath we see that b is declared inside a function.  We try te access b from a different scope and that’s why we get undefined. But thanks to lexical scope child scope can access the variables from its parent scope,  its parent and so on till you are at the global scope. You also have global scope and local scope the difference compared to child and parent scope. Is that a function could be a parent scope of another function, the child function has access to its parent scope elements. Compared to the global scope, as sad is only one global scope. The global scope can’t be inside a function as a parent scope does.  An important thing is that a child's note or parents cope doesn’t replace the global and local scope. These terms are here to make it easier to explain that the child scope has access to its parent scope.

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

console.log(a); // undefined this is called a scope conflict because the same variable get’s the a value different value depending on the scope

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


### Sources
