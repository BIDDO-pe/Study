## Var
- Declares the variable in function-scoped(inside the function) or global-scoped(outside any function , for global use) variables.
- The initial value for any variable is "undefined".
![[var1-1.jpg]]
- Important that other block constructs (Block statemets , try...catch,  switch , headers for the `of` statements) do not create scopes for `var` and the variables declared on those can be used outside also.
## Hoisting
`var` declarations are processed before the actual script runs or is executed . Declaring a variable any place in the code is the same as declaring it on the head of the script.
For that same reason it is recommended to always declare variables at the top of their scope (the top of global code and the top of function code) so it's clear which variables are scoped to the current function.
Only a variable's declaration is hoisted, not its initialization. The initialization happens only when the assignment statement is reached. Until then the variable remains `undefined` (but declared):
![[var1-2.png]]

`var` declarations cannot be in the same scope as a [`let`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/let), [`const`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/const), [`class`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/class), or [`import`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import) declaration.

```
var a = 1
let a = 2; // SyntaxError: Identifier 'a' has already been declared
```

Because `var` declarations are not scoped to blocks, this also applies to the following case:

```
let a = 1;
var a = 1; // SyntaxError: Identifier 'a' has already been declared
```

It does not apply to the following case, where `let` is in a child scope of `var`, not the same scope:

```
var a = 1;
{ let a = 1;
}
```

## Assigning 2 variables with a single string value 

`var a = "A"
`var b = a`

is the same as : 

`var a,b = "A"`

keep in mind the order 

```
var x = y
var y = "A"
```

`x` will be `undefined` : 

Here, `x` and `y` are declared before any code is executed, but the assignments occur later. At the time `x = y` is evaluated, `y` exists so no `ReferenceError` is thrown and its value is `undefined`. So, `x` is assigned the undefined value. Then, `y` is assigned the value `"A"`.

## Initialization of several variables 
When you write :
`var x = y = 1;`
Javascript reads as :
`var x = (y = 1);`
- First `y=1` is executed 
- Since `y` was **never declared**, JavaScript treats it as creating a **new variable on the global object** (in non-strict mode)
- Then, `x` is declared with `var` and gets the value `1`.
So the effect is:
- `x` is properly declared (function-scoped).
- `y` becomes a **global variable by accident**, which is usually dangerous.
```
function test() {
var x = y = 1;
}
test();

console.log(typeof x); // "undefined" (x is local to test)
console.log(typeof y); // "number" (y leaked to global!)
```
In **strict mode** (`"use strict";`), this would throw an error instead of silently creating a global.
If you want to declare both, always use `var` (or `let`/`const`) explicitly:
```
var x = 1, y = 1;  // both declared locally
```

## Implicit globals and outer function scope
Variables that appear to be implicit globals may be references to variables in an outer function scope:
```
var x = 0; // Declares x within file scope, then assigns it a value of 0.

console.log(typeof z); // "undefined", since z doesn't exist yet

function a() {
  var y = 2; // Declares y within scope of function a ( because you are using "var",                 //then assigns it a value of 2.

  console.log(x, y); // 0 2

  function b() {
    x = 3; // Assigns 3 to existing file scoped x.
    y = 4; // Assigns 4 to existing outer y.
    z = 5; // Creates a new global variable z (read previous section), and assigns it a            //value of 5 because you never used var,let,or const.
           // (Throws a ReferenceError in strict mode.)
  }

  b(); // Creates z as a global variable.
  console.log(x, y, z); // 3 4 5
}

a(); // Also calls b.
console.log(x, z); // 3 5
console.log(typeof y); // "undefined", as y is local to function a
```


