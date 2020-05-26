### Definition
The definition of a higher order function that it is a function that takes a function as an argument, or returns a function as an output. This can be done because in JavaScript are functions considered as values, this means that they can be assigned to a variable and or passed as a value. Because of this concept functional programming is possible! (MDN Mozilla, 2020) (Elliott, 2019)
But how does it work?
Javascript treats functions as first-class citizens, they have the object type that means that they can be assigned as a value to a variable, and they can be passed and returned just like any other reference value. 

### Composition

A great advantage of using higher order functions is the power of composition, that means that we can write smaller functions that only take care one piece of logic. Then we compose more complex functions by using different smaller functions. The advantage of this technique is that it reduces bugs and makes code easier to read. 


### Function as an argument

Taking a function as an argument is often considered as a callback function. A callback is a function that gets executed at the end of an operation, once all te operations have been completed. JavaScript is single threaded that means that only one thing can happen at the time, a callback function wille be executed after the whole parent element is done running. Callback functions enable asynchronous behaviour, this is very useful for example when you need for example send an request to a server and handle the response when it arrives. (“Map() and reduce() in JavaScript - Stream #121 · The Coding Train”, 2018)

`function sing (callback) {`
    `console.log("lalalala")`
    `callback();`
`}`



`function meow(){`
    `console.log ("meow meow meow")`
`}`


`console.log (sing (meow))`
`//lalalala  meow meow meow`


### Function that returns other functions

Because JavaScript functions are first-class citizens we can also return a function from a function. In the example below you can see we are defining a function in another function. After the defining the function we day in the function multiple that we return the value of the inner function fn.


`function multiple(x) {`

    `function fn(y)`
    `{`
        `return x * y;`
    `}`
    
    `return fn;`
`}`

`var triple = multiple(3);`
`triple(2); // returns 6`
`triple(3); // returns 9`



Then we call the multiple function and assign it with the value of 3. Then we call the multiple function and assign it with the value of 3. When we console log triple it will be:


`    function fn(y)`
    `{`
        `return 3 * y;`
    `}`


Then we call the function with triple(), the function lives inside the variable triple that’s why we are calling triple.( Tutorials teacher, z.d.)


## Built-in Higher-order Functions

Some higher-order functions are built in the language, examples are Array.map, where a new array is made by calling the callback function, provides as an argument. 

We scope this research on map filter and reduce. Before these elements existed we did this kind of thing with a loop. But now they exist it is better to use these methods for readability. Not that these higher order functions are in comparison with a loop less good in performance when you work with large arrays.

Note: these array methods are not usable for novelists

### .map()
The map method will take every returned value from the callback function and creates a new array using these values. The map uses the callback once for every element in the array in the same order as the array is positioned. Keep in mind that the array always the same length will be as the original array. So you will manipulate the items in the array and create a new array, the values in the original array will be the same and the length in the new array will be the same as in the old array. (“Map() and reduce() in JavaScript - Stream #121 · The Coding Train”, 2018)

The map() method accepts 3 arguments, element, index, and array. 


`const arr1 = [1, 2, 3];`
`const arr2 = arr1.map(function(item) {`
  `return item * 2;`
`});`
`console.log(arr2);`


### .filter()
The filter method works in some ways the same as the map method, it will putt all the elements of the array in the callback function and when an element is true it will put the item in the array. But this time the function only will return true or false. When the function returns true the element will be passed in the new array, when it returns false it won’t be passed in the new array. (Steve Griffith, 2017, 03:15–05:21)

The map() method accepts 3 arguments, element, index, and array. 

`const persons = [`
  `{ name: 'Peter', age: 16 },`
  `{ name: 'Mark', age: 18 },`
  `{ name: 'John', age: 27 },`
  `{ name: 'Jane', age: 14 },`
  `{ name: 'Tony', age: 24},`
`];`
`const fullAge = persons.filter(person => person.age >= 18);`
`console.log(fullAge);`


### .reduce()

The filter method has a callback function and works in that way the same as map(), filter(), and reduce().  But the reduce method is in some ways different, it has an additional parameter (initialValue) this initialValue is used by the callback the reason for this is that .reduce() wants to change your array of numbers/strings, etc. So with the reduce method you will take an entire array and make on a single value of it. You can see the initial value as a starting value. (Steve Griffith, 2017b, 03:15–05:21).  If you do not provide an initial value for the array it will be by default the first value in the array. (The Coding Train, 2018, 03:15–05:21)


`var euros = [29.76, 41.85, 46.5]; `

`var sum = euros.reduce( function(total, amount){`
  `return total + amount`
`} 0);`

`sum // 118.11`

(“A Guide To The Reduce Method In Javascript​”, 2019)


### Sources

A Guide To The Reduce Method In Javascript . (2019, 3 oktober). Geraadpleegd op 26 mei 2020, van https://www.freecodecamp.org/news/reduce-f47a7da511a9/


A Guide To The Reduce Method In Javascript . (2019, 3 oktober). Geraadpleegd op 26 mei 2020, van https://www.freecodecamp.org/news/reduce-f47a7da511a9/


Cosset, D. (2019, 16 februari). Higher-order functions in Javascript. Geraadpleegd op 26 mei 2020, van https://dev.to/damcosset/higher-order-functions-in-javascript-4j8b


Elliott, E. (2019, 10 januari). Higher Order Functions (Composing Software). Geraadpleegd op 26 mei 2020, van https://medium.com/javascript-scene/higher-order-functions-composing-software-5365cf2cbe99


Map() and reduce() in JavaScript - Stream #121 · The Coding Train. (2018, 16 februari). Geraadpleegd op 26 mei 2020, van https://thecodingtrain.com/Streams/121-map-reduce-in-javascript.html


MDN Mozilla. (2020, 3 januari). First-class Function. Geraadpleegd op 26 mei 2020, van https://developer.mozilla.org/en-US/docs/Glossary/First-class_Function


Steve Griffith. (2017a). JavaScript Array filter method [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=WrB_--bVbbs


Steve Griffith. (2017b). JavaScript Array reduce method [Videobestand]. YouTube. Geraadpleegd van https://www.youtube.com/watch?v=6_XzV25rkcE


The Coding Train. (2018). 16.7: Array Functions: reduce() - Topics of JavaScript/ES6 [Videobestand]. YouTube. Geraadpleegd van https://www.youtube.com/watch?v=-LFjnY1PEDA


Tutorials teacher. (z.d.). Function in JavaScript. Geraadpleegd op 26 mei 2020, van https://www.tutorialsteacher.com/javascript/javascript-function