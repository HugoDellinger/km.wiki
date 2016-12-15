###String contains another substring

```js
var string = "foo",
    substring = "oo";
console.log(string.indexOf(substring) !== -1);

// or
var string = "foo",
    expr= "/oo/";
string.match(expr);
```

###Replace
```js
str.replace(regexp|substr, newSubStr|function)
```