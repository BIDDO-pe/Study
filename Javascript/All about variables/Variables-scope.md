What is scope? Scope answers the question *"where are my variables and functions available to me?"*

## Global Scope

Variables declared **Globally** (outside any block or function) have **Global Scope** .**Global** variables can be accessed from anywhere in a JavaScript program. Variables declared with `var`, `let` and `const` are quite similar when declared outside a block.

They all have **Global Scope**:

```
var x = 1;    // Global scope  
  
let y = 2;    // Global scope  
  
const z = 3;  // Global scope
```

## Function Scope

Each JavaScript function have their own scope. Variables defined inside a function are not accessible (visible) from outside the function. Variables declared with `var`, `let` and `const` are quite similar when declared inside a function.

They all have **Function Scope**:

```
function myFunction1() {  
  var carName = "Volvo";  // Function Scope  
}  
  
function myFunction2() {  
  let carName = "Volvo";  // Function Scope  
}  
  
function myFunction3() {  
  const carName = "Volvo";  // Function Scope  
}
```

### Local Variables has Function Scope

- They can only be accessed from within the function
- No scripts or functions outside the function can access them
- Variables with the same name can be used outside the function
- Variables with the same name can be used in different functions
- Local variables are created when a function starts
- Local variables are deleted when the function is completed
- Arguments (parameters) work as local variables inside functions

## Block scope

Before ES6, JavaScript variables could only have **Global Scope** or **Function Scope**. ES6 introduced two important new JavaScript keywords: `let` and `const`. These two keywords provide **Block Scope** in JavaScript. Variables declared with `let` and `const` inside a code block are "block-scoped," meaning they are only accessible within that block.

This helps prevent unintended variable overwrites and promotes better code organization:

```
{   
  let x = 2;  
}  
// x can NOT be used here
```

Variables declared with the `var` keyword can NOT have block scope. Variables declared with the `var` keyword, inside a { } block; can be accessed from outside the block.

## Automatically Global

If you assign a value to a variable that has **not been declared**, it will become a **GLOBAL** variable. This code example will declare a global variable `carName`, even if the value is assigned inside a function.

```
myFunction();  
  
// code here can use carName  
  
function myFunction() {  
  carName = "Volvo";  // not declaring with var,let or const
}
```

