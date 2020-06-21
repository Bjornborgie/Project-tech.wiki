
JavaScript uses Lexical scoping, which means that inner variables declared outside the function are automatically available inside the function. Inner variables are not accessible outside. Technically every variable that is declared outside the scope and is used inside the scope can be called a closure. A good definition of closure would be a function with preserved data. The exact definition according to NDM is: A closure is the combination of a function and the lexical environment within which that function was declared.(MDN, 2020)(Ram, 2019)(codingame.com, z.d.)

This environment consists of any local variables that were in-scope at the time the closure was created. In JavaScript, closures are created every time a function is called, at function creation time. (codingame.com, z.d.)

According to some sources, the code underneath wouldn’t be a closure because there are is no nested function but according to Google dev tools it is.(Techsith, 2015, 03:15–05:21)

```
var passed = 3;

var addTo = function () {
var inner = 2;
return passed +inner;
};

add() //The functions sees that is missing a variable and it searches for the variable it in your document needs till it finds it.
```

### Variables
A more complex example would be an outer function and an inner function. Variables and arguments outside the inner function would still be accessible to be used inside the inner function through the Lexical scoping principle. Important is that the inner function always will have access to the outer function of its variables, even after the outer function has returned. A local variable its’ lifetime is as long the function runs, when we call the inner function after the outer function already has returned all variables inside the outer function are recreated again so the inner function can use these variable. When the inner function has returned all variables inside the inner function and outer function will be deleted. (Ram, 2019)(codingame.com, z.d.)

```
var addTo = function (passed) {
var add = function (inner){
return passed + inner;
};
return add;
};
console.log(addTo(3)); //When we will run this addTo will return the function add put the value of passed would be 3. when we do after this console. var addThree = new addTo(3);  console.log(addThree(3)) I will get 6 because inner would be 6. 
```


An even more complex example would be: first the outer function will be called which will result in an alert goodbye. After that, the inner function will be assigned to the var something and the inner function will be called which will result in hello Jordan because I overwrite the outer variable name. Even though the outer variable is not declared inside the inner function we still can use it thanks to closures. (Ram, 2019)

```
 function youSayGoodBye ()  {
          let name = "Bjorn";
          alert("goodbye") 
          
        function andIsayHello () {
            name = "Jordan";
            alert("hello" + name);
          }
          return andIsayHello;
          
          }
          var something = youSayGoodBye(); // returns the function andIsayHello youSayGoodbye
          something();
```

(Kirupa Chinnathambi, 2015, 03:15–05:21)
### Sources

codingame.com. (z.d.). Closures in Javascript for beginners. Geraadpleegd op 20 juli 2020, van https://www.codingame.com/playgrounds/6516/closures-in-javascript-for-beginners

Kirupa Chinnathambi. (2015, 13 november). Understanding Closures (In Under 10 Minutes!) [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=rBBwrBRoOOY&t=456s

MDN. (2020, 31 mei). Closures. Geraadpleegd op 20 juli 2020, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures

Ram, P. (2019, 29 augustus). A simple guide to help you understand closures in JavaScript. Geraadpleegd op 20 juli 2020, van https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4

Techsith. (2015, 18 november). Javascript Closure tutorial ( Closures Explained ) [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=71AtaJpJHw0&t=712s