## What It Means

**Hoisting** is how JavaScript appears to “move” declarations (variables, functions, classes, etc.) to the top of their scope **before executing the code**.  
In reality, the JavaScript engine _sets up_ these declarations during a **creation phase**, before running your code.

>  MDN note: “Hoisting” is an informal term — the ECMAScript specification doesn’t literally move code; it just describes how declarations are initialized before execution.

---

##  Types of Hoisting

### 1. `var` — Classic Hoisting
```
console.log(a); // undefined
var a = 5;
console.log(a); // 5

```

- `var` declarations are hoisted **and initialized to `undefined`**.
- The declaration happens at the top, but the assignment stays in place.
- That’s why you can access `a` before it’s defined — it just returns `undefined`.

---

### 2. Function Declarations — Fully Hoisted

```
sayHello(); // "Hello!"

function sayHello() {
  console.log("Hello!");
}

```

- Entire function declarations are hoisted.
- You can call the function **before** its definition appears in the code.


---

### 3. `let`, `const`, and `class` — Hoisted but in a TDZ

```
{
  console.log(x); // ❌ ReferenceError
  let x = 10;
}

```

- These are **block-scoped** and hoisted in a weaker sense.
- They exist in memory from the start of the block, but are **not initialized** until the declaration line.
- Accessing them before that line triggers a **Temporal Dead Zone (TDZ)** error.

>  Think: they’re “known” but “unusable” until their declaration executes.

---

### 4. What’s _Not_ Hoisting
```
{
  var y = 1;
}
console.log(y); // 1

```
- This is not hoisting — it’s because `var` is **function-scoped**, not block-scoped.
- `y` leaks out of the block into the outer scope.