### Hoisting

La déclaration de scope d'une fonction peut intervenir après sa première utilisation

```javascript
var a = 2;
foo();                  // works because `foo()` declaration is "hoisted"                   
function foo() {
    a = 3;
    console.log( a );   // 3
    var a;              // declaration is "hoisted" to the top of `foo()`
}
console.log( a );   // 2 
```
### ES6 let

```js
function foo() {
    var a = 1;

    if (a >= 1) {
        let b = 2;

        while (b < 5) {
            let c = b * 2;
            b++;

            console.log( a + c );
        }
    }
}

foo(); // 5 7 9
```
Because of using let instead of var, b will belong only to the if statement and thus not to the whole foo() function's scope. Similarly, c belongs only to the while loop. Block scoping is very useful for managing your variable scopes in a more fine-grained fashion, which can make your code much easier to maintain over time.

### IIFE function

```js
var a = 42;
(function IIFE(){
    var a = 10;
    console.log( a );   // 10
})();
console.log( a );       // 42

var x = (function IIFE(){
    return 42;
})();
x;  // 42
```

Use this to call a function immediatly. It can also be used to use variables that won't affect the surrounding scope.  

###Modules
```js
function User(){
    var username, password;
    function doLogin(user,pw) {
        username = user;
        password = pw;
        // do the rest of the login work
    }
    var publicAPI = {
        login: doLogin
    };
    return publicAPI;
}
// create a `User` module instance
var fred = User();
fred.login( "fred", "12Battery34!" );
```