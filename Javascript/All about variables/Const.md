The **`const`** declaration declares block-scoped local variables. The value of a constant can't be changed through reassignment using the assignment operator, but if a constant is an object, its properties can be added, updated, or removed.

```
const number = 42;

try {
  number = 99;
} catch (err) {
  console.log(err);
  // Expected output: TypeError: invalid assignment to const 'number'
  // (Note: the exact output may be browser-dependent)
}

console.log(number);
// Expected output: 42
```

## Syntax
```
const name1 = value1;
const name1 = value1, name2 = value2;
const name1 = value1, name2 = value2, /* …, */ nameN = valueN;
```

## Description
The `const` is very similar to `let`:

- `const` declarations are scoped to blocks as well as functions
- `const` declarations can only be accessed after the place of declaration is reached. 
- `const` declarations do not create properties on `globalThis` when declared at the top level of a script
- `const` declaration cannot be *redeclared* by another declaration in the same scope.
- `const` begins *declarations* , not *statements*. That means you cannot use a lone `const` declaration as the body of a block ( which makes sense, since there's no way to access the variable)
```
if (true) const a = 1; // SyntaxError: Lexical declaration cannot appear in a single-statement context
```

An initializer for a constant is required. You must specify its value in the same declaration. (This makes sense, given that it can't be changed later.)

```
const FOO; // SyntaxError: Missing initializer in const declaration
```

The `const` declaration creates an immutable reference to a value. It does _not_ mean the value it holds is immutable — just that the variable identifier cannot be reassigned. For instance, in the case where the content is an object, this means the object's contents (e.g., its properties) can be altered. You should understand `const` declarations as "create a variable whose _identity_ remains constant", not "whose _value_ remains constant" — or, "create immutable bindings", not "immutable values".

Many style guides recommend using `const` over `let` whenever a variable is not reassigned in its scope. This makes the intent clear that a variable's type (or value, in the case of a primitive) can never change. Others may prefer `let` for non-primitives that are mutated.

## Examples

```
const MY_FAV = 7;

if (MY_FAV === 7) {
  // This is fine because it's in a new block scope
  const MY_FAV = 20;
  console.log(MY_FAV); // 20

  // var declarations are not scoped to blocks so this throws an error
  var MY_FAV = 20; // SyntaxError: Identifier 'MY_FAV' has already been declared
}

console.log(MY_FAV); // 7
```

`const` also works on objects and arrays. Attempting to overwrite the object throws an error "Assignment to constant variable".

```
const MY_OBJECT = { key: "value" };
MY_OBJECT = { OTHER_KEY: "value" };
```

However, object keys are not protected, so the following statement is executed without problem.

```
MY_OBJECT.key = "otherValue";
```

You would need to use `Object.freeze()` to make an object immutable. The same applies to arrays. Assigning a new array to the variable throws an error "Assignment to constant variable".

```
const MY_ARRAY = [];
MY_ARRAY = ["B"];
```

Still, it's possible to push items into the array and thus mutate it.

```
MY_ARRAY.push("A"); // ["A"]
```



