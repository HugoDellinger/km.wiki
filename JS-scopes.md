###Theory

Scope is the set of rules that determines where and how a variable (identifier) can be looked-up. This look-up may be for the purposes of assigning to the variable, which is an LHS (left-hand-side) reference, or it may be for the purposes of retrieving its value, which is an RHS (right-hand-side) reference.

LHS references result from assignment operations. Scope-related assignments can occur either with the = operator or by passing arguments to (assign to) function parameters.

The JavaScript Engine first compiles code before it executes, and in so doing, it splits up statements like var a = 2; into two separate steps:

1. First, var a to declare it in that Scope. This is performed at the beginning, before code execution.

2. Later, a = 2 to look up the variable (LHS reference) and assign to it if found.

Both LHS and RHS reference look-ups start at the currently executing Scope, and if need be (that is, they don't find what they're looking for there), they work their way up the nested Scope, one scope (floor) at a time, looking for the identifier, until they get to the global (top floor) and stop, and either find it, or don't.

Unfulfilled RHS references result in ReferenceErrors being thrown. Unfulfilled LHS references result in an automatic, implicitly-created global of that name (if not in "Strict Mode", or a ReferenceError (if in "Strict Mode").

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