
JavaScript uses Lexical scoping, which means that inner variables declared outside the function are automatically available inside the function. Inner variables are not accessible outside. Technically every variable that is declared outside the scope and is used inside the scope can be called a closure. A good definition of closure would be a function with preserved data. The exact definition according to NDM is: A closure is the combination of a function and the lexical environment within which that function was declared.

This environment consists of any local variables that were in-scope at the time the closure was created. In JavaScript, closures are created every time a function is called, at function creation time.

According to some sources, the code underneath wouldn’t be a closure because there are is no nested function but according to Google dev tools it is.

```
var passed = 3;

var addTo = function () {
var inner = 2;
return passed +inner;
};

add() //The functions sees that is missing a variable and it searches for the variable it in your document needs till it finds it.
```

### Variables
A more complex example would be an outer function and an inner function. Variables and arguments outside the inner function would still be accessible to be used inside the inner function through the Lexical scoping principle. Important is that the inner function always will have access to the outer function of its variables, even after the outer function has returned. A local variable its’ lifetime is as long the function runs, when we call the inner function after the outer function already has returned all variables inside the outer function are recreated again so the inner function can use these variable. When the inner function has returned all variables inside the inner function and outer function will be deleted

```
var addTo = function (passed) {
var add = function (inner){
return passed + inner;
};
return add;
};
console.log(addTo(3)); //When we will run this addTo will return the function add put the value of passed would be 3. when we do after this console. var addThree = new addTo(3);  console.log(addThree(3)) I will get 6 because inner would be 6. 
```


An even more complex example would be: first the outer function will be called which will result in an alert goodbye. After that, the inner function will be assigned to the var something and the inner function will be called which will result in hello Jordan because I overwrite the outer variable name. Even though the outer variable is not declared inside the inner function we still can use it thanks to closures.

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
### Sources
