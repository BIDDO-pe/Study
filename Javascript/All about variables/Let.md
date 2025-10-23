The `let` declaration declares re-assignable, block-scoped local variables, optionally initializing each to a value.
```
let x = 1;

if (x === 1) {
  let x = 2;

  console.log(x);
  // Expected output: 2
}

console.log(x);
// Expected output: 1
```

## Syntax
 ```
let name1;
let name1 = value1;
let name1 = value1, name2 = value2;
let name1, name2 = value2;
let name1 = value1, name2, /* …, */ nameN = valueN;
 ```

Default value is `undefined`

## Description

The scope of a variable declared with `let` is one of the following curly-brace-enclosed syntaxes that mostly contains the `let` declaration:

- Block statement
- `switch` statement
- `try ... catch` statement
- body of one of the `for` statement, if the `let` is in the header of the statement
- function body
- `Static initialization block`

or if none of the above applies:

- the current `module`, for code running in module mode.
- the global scope, for code running in the script mode.

![[let-1.jpg]]

`let` can change its value between different scopes and come back to its originally value depending on the scope you're using it 

Compared with `var` , `let` declarations have the following differences:

- `let` declarations are scoped to blocks as well as functions
- `let` declarations can only be accessed after the place of declaration is reached (meaning first need to declare `let` then you can used it), for this reason, `let` declarations are commonly regarded as *non-hoisted*
- `let` declarations do not create properties on `globalThis` when declared at the top level of a script ( if you try to use : `let b= 2 ,console.log(globalThis.b);` won't work)
- `let` declarations cannot be redeclared by another declaration in the same scope.
- `let` begins *declarations* , not *statements*. That means you cannot use a lone `let` declaration as the body of a block ( which makes sense, since there's no way to access the variable)
```
if (true) let a = 1; // SyntaxError: Lexical declaration cannot appear in a single-statement context
```

note that `let` is allowed as an identifier name when declared with `var` or `function` in *non-strict mode* , but you should avoid using `let` as a identifier name to prevent unexpected syntax ambiguities. 

Many style guides recommend using [`const`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/const) over `let` whenever a variable is not reassigned in its scope. This makes the intent clear that a variable's type (or value, in the case of a primitive) can never change. Others may prefer `let` for non-primitives that are mutated.

## Temporal dead zone (TDZ)

A variable declared with `let`, `const`, or `class` is said to be in a "temporal dead zone" (TDZ) from the start of the block until code execution reaches the place where the variable is declared and initialized.

While inside the TDZ, the variable has not been initialized with a value, and any attempt to access it will result in a `ReferenceError`. The variable is initialized with a value when execution reaches the place in the code where it was declared. If no initial value was specified with the variable declaration, it will be initialized with a value of `undefined`.

This differs from `var` variables, which will return a value of `undefined` if they are accessed before they are declared. The code below demonstrates the different result when `let` and `var` are accessed in code before the place where they are declared.

```
{
  // TDZ starts at beginning of scope
  console.log(bar); // "undefined"
  console.log(foo); // ReferenceError: Cannot access 'foo' before initialization
  var bar = 1;
  let foo = 2; // End of TDZ (for foo)
}
```

The term "temporal" is used because the zone depends on the order of execution (time) rather than the order in which the code is written (position). For example, the code below works because, even though the function that uses the `let` variable appears before the variable is declared, the function is _called_ outside the TDZ.

```
{
  // TDZ starts at beginning of scope
  const func = () => console.log(letVar); // OK

  // Within the TDZ letVar access throws `ReferenceError`

  let letVar = 3; // End of TDZ (for letVar)
  func(); // Called outside TDZ!
}
```

Using the `typeof` operator for a variable in its TDZ will throw a `ReferenceError`:

```
{
  typeof i; // ReferenceError: Cannot access 'i' before initialization
  let i = 10;
}
```

This differs from using `typeof` for undeclared variables, and variables that hold a value of `undefined`:

```
console.log(typeof undeclaredVariable); // "undefined"
```

**Note:** `let` and `const` declarations are only processed when the current script gets processed. If you have two `<script>` elements running in script mode within one HTML, the first script is not subject to the TDZ restrictions for top-level `let` or `const` variables declared in the second script, although if you declare a `let` or `const` variable in the first script, declaring it again in the second script will cause a [redeclaration error](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/let#redeclarations).

```
<script>
  console.log(y); // ❌ Not TDZ — it just doesn’t exist yet
</script>

<script>
  let y = 5;
</script>

```

```
<script>
  let z = 1;
</script>

<script>
  let z = 2; // ❌ SyntaxError: Identifier 'z' has already been declared
</script>

```

## Redeclarations

`let` declarations cannot be in the same scope as any other declaration, including `let` , `const`, `class`, `function`, `var` and `import` declaration.

```
{
  let foo;
  let foo; // SyntaxError: Identifier 'foo' has already been declared
}
```

A `let` declaration within a function's body cannot have the same name as a parameter. A `let`declaration within a `catch` block cannot have the same name as the `catch`-bound identifier.

```
function foo(a) {
  let a = 1; // SyntaxError: Identifier 'a' has already been declared
}
try {
} catch (e) {
  let e; // SyntaxError: Identifier 'e' has already been declared
}
```

You may encounter errors in `switch` statements because there is only one block.

```
let x = 1;

switch (x) {
  case 0:
    let foo;
    break;
  case 1:
    let foo; // SyntaxError: Identifier 'foo' has already been declared
    break;
}
```

To avoid the error, wrap each `case` in a new block statement.

```
let x = 1;

switch (x) {
  case 0: {
    let foo;
    break;
  }
  case 1: {
    let foo;
    break;
  }
}
```

## Examples 
```
function varTest() {
  var x = 1;
  {
    var x = 2; // same variable!
    console.log(x); // 2
  }
  console.log(x); // 2
}

function letTest() {
  let x = 1;
  {
    let x = 2; // different variable
    console.log(x); // 2
  }
  console.log(x); // 1
}
```

```
var x = "global";
let y = "global";
console.log(this.x); // "global"
console.log(this.y); // undefined
```

```
function test() {
  var foo = 33;
  if (foo) {
    let foo = foo + 55; // ReferenceError
  }
}
test();
```

![[let2-3 1.jpg]]