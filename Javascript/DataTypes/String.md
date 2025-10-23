
The **`String`** object is used to represent and manipulate a sequence of characters.

Strings are useful for holding data that can be represented in text form. Some of the most-used operations on strings are to check their [`length`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/length), to build and concatenate them using the [`+` and `+=`string operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Expressions_and_operators#string_operators), checking for the existence or location of substrings with the [`indexOf()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/indexOf) method, or extracting substrings with the [`substring()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/substring) method.

### Creating a String

Strings can be created as primitives, from string literals, or as objects, using the [`String()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/String)constructor:

```js
const string1 = "A string primitive";
const string2 = 'Also a string primitive';
const string3 = `Yet another string primitive`;
const string4 = new String("A String object");
```

String primitives and string objects **share** many behaviors, but have other important differences and caveats. See *"String primitives and String objects"* below.

String literals can be specified using single or double quotes, which are treated identically, or using the backtick character ` `` ` . This last form specifies a [template literal](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals): with this form you can interpolate expressions.

### Character Access

There are two ways to access an individual character in a string. The first is the [`charAt()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/charAt) method:

```
"cat".charAt(1); // gives value "a"
```

The other way is to treat the string as an array-like object, where individual characters correspond to a numerical index:

```
"cat"[1]; // gives value "a"
```

When using bracket notation for character access, attempting to delete or assign a value to these properties will not succeed. The properties involved are neither writable nor configurable.

### Comparing strings

Use the [less-than and greater-than operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators) to compare strings:

```js
const a = "a";
const b = "b";
if (a < b) {
  // true
  console.log(`${a} is less than ${b}`);
} else if (a > b) {
  console.log(`${a} is greater than ${b}`);
} else {
  console.log(`${a} and ${b} are equal.`);
}
```

In JavaScript, when you compare strings, it compares them **lexicographically** — that means **alphabetically**, using the Unicode (or ASCII) code of each character.

- `"a"` has Unicode value **97**
- `"b"` has Unicode value **98**
- Since 97 < 98, the condition `a < b` is **true**

Note that all comparison operators, including [`===`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Strict_equality) and [`==`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Equality), compare strings case-sensitively. A common way to compare strings case-insensitively is to convert both to the same case (upper or lower) before comparing them.

```js
function areEqualCaseInsensitive(str1, str2) {
  return str1.toUpperCase() === str2.toUpperCase();
}
```

The choice of whether to transform by [`toUpperCase()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/toUpperCase) or [`toLowerCase()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/toLowerCase) is mostly arbitrary, and neither one is fully robust when extending beyond the Latin alphabet. For example, the German lowercase letter `ß` and `ss` are both transformed to `SS` by `toUpperCase()`, while the Turkish letter `ı` would be falsely reported as unequal to `I` by `toLowerCase()` unless specifically using [`toLocaleLowerCase("tr")`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/toLocaleLowerCase).

```js
const areEqualInUpperCase = (str1, str2) =>
  str1.toUpperCase() === str2.toUpperCase();
const areEqualInLowerCase = (str1, str2) =>
  str1.toLowerCase() === str2.toLowerCase();

areEqualInUpperCase("ß", "ss"); // true; should be false
areEqualInLowerCase("ı", "I"); // false; should be true
```

## String primitives and String objects

Note that JavaScript distinguishes between `String` objects and [primitive string](https://developer.mozilla.org/en-US/docs/Glossary/Primitive) values. (The same is true of [`Boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) and [`Numbers`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number).)

String literals (denoted by double or single quotes) and strings returned from `String` calls in a non-constructor context (that is, called without using the [`new`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/new) keyword) are primitive strings.

```js
const strPrim = "foo"; // A literal is a string primitive 
const strPrim2 = String(1); // Coerced into the string primitive "1" 
const strPrim3 = String(true); // Coerced into the string primitive "true"

console.log(typeof strPrim); // "string" 
console.log(typeof strPrim2); // "string" 
console.log(typeof strPrim3); // "string"
```

In contexts where a method is to be invoked on a primitive string or a property lookup occurs, JavaScript will automatically wrap the string primitive and call the method or perform the property lookup on the wrapper object instead.

```
const strObj = new String(strPrim); // String with new returns a string wrapper object.
console.log(typeof strObj); // "object"
```

***Warning: You should rarely find yourself using `String` as a constructor.***

*String primitives* and *String objects* also give different results when using [`eval()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/eval). *Primitives* passed to `eval` are treated as source code; *String objects* are treated as all other objects are, by returning the object. For example:

```
const s1 = "2 + 2"; // creates a string primitive
const s2 = new String("2 + 2"); // creates a String object
console.log(eval(s1)); // returns the number 4 , actually makes the math and gives 4 
console.log(eval(s2)); // returns the string "2 + 2" , takes the string and doesnt                             //change it 
```

For these reasons, the code may break when it encounters `String` objects when it expects a primitive string instead, although generally, authors need not worry about the distinction.

A `String` object can always be converted to its primitive counterpart with the [`valueOf()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/valueOf) method.

```
console.log(eval(s2.valueOf())); // returns the number 4
```

### String coercion

Many built-in operations that expect strings first coerce their arguments to strings (which is largely why `String` objects behave similarly to string primitives). [The operation](https://tc39.es/ecma262/multipage/abstract-operations.html#sec-tostring) can be summarized as follows:

- Strings are returned as-is.
- [`undefined`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined) turns into `"undefined"`.
- [`null`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/null) turns into `"null"`.
- `true` turns into `"true"`; `false` turns into `"false"`.
- Numbers are converted with the same algorithm as [`toString(10)`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/toString).
- [BigInts](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt) are converted with the same algorithm as [`toString(10)`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt/toString).
- [Symbols](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol) throw a [`TypeError`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/TypeError).
- Objects are first [converted to a primitive](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Data_structures#primitive_coercion) by calling its [`[Symbol.toPrimitive]()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol/toPrimitive) (with `"string"` as hint), `toString()`, and `valueOf()` methods, in that order. The resulting primitive is then converted to a string.

There are several ways to achieve nearly the same effect in JavaScript.

- [Template literal](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals): `` `${x}` `` does exactly the string coercion steps explained above for the embedded expression.

```
let x = 123;
console.log(`Value: ${x}`);
let obj = { toString: () => "object!" };
console.log(`${obj}`); // "object!"
```

- The [`String()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/String) function: `String(x)` uses the same algorithm to convert `x`, except that [Symbols](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol) don't throw a [`TypeError`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/TypeError), but return `"Symbol(description)"`, where `description`is the [description](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol/description) of the Symbol.

```
let s = Symbol("id");
console.log(String(s)); // "Symbol(id)"
let s = Symbol("id");
console.log(`${s}`);   // ❌ TypeError: Cannot convert a Symbol value to a string
```

- Using the [`+` operator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Addition): `"" + x` coerces its operand to a _primitive_ instead of a _string_, and, for some objects, has entirely different behaviors from normal string coercion. See its [reference page](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Addition) for more details.

```
"" + 123;      // "123"
"" + true;     // "true"
"" + null;     // "null"
```

Depending on your use case, you may want to use `` `${x}` `` (to mimic built-in behavior) or `String(x)`(to handle symbol values without throwing an error), but you should not use `"" + x`.

## UTF-16 characters, Unicode code points, and grapheme clusters

In JavaScript, strings are stored using UTF-16 encoding, which means each basic unit of text, called a code unit, is exactly 16 bits (2 bytes) long. This allows for 65,536 possible single-unit characters, covering what’s known as the Basic Multilingual Plane (BMP). The BMP includes most of the world’s common scripts and symbols, such as Latin, Greek, Cyrillic, and many East Asian characters. 
Each of these characters can be represented in a string using the escape sequence `\u` followed by four hexadecimal digits (for example, `\u0041` for “A”). However, Unicode contains far more characters than can fit in 65,536 code units, such as emojis and ancient scripts. To handle these, UTF-16 uses surrogate pairs—two 16-bit code units that together represent one character outside the BMP. 
The first part of the pair, called the high surrogate, falls within the range 0xD800–0xDBFF, and the second part, the low surrogate, falls within 0xDC00–0xDFFF. Each full character, whether it’s one or two code units, represents a Unicode code point, which can also be written using the syntax `\u{xxxxxx}` with one to six hexadecimal digits. In short, JavaScript strings are sequences of UTF-16 code units, where most characters use one unit, but some—like emojis—require two.

```
console.log("\u{0041}");   // A
console.log("\u{1F604}");  // 😄
```

A **lone surrogate** in JavaScript is a 16-bit UTF-16 code unit that appears without its matching partner. In UTF-16, most characters fit into a single 16-bit unit, but characters outside the Basic Multilingual Plane (like emojis) use two units: a _high surrogate_ (0xD800–0xDBFF) followed by a _low surrogate_ (0xDC00–0xDFFF). When a high surrogate is not followed by a low surrogate, or a low surrogate appears without a preceding high surrogate, it becomes a **lone surrogate**, which does not represent any valid Unicode character. JavaScript can still store lone surrogates, since strings are just sequences of UTF-16 code units, but they are not valid in systems that rely on UTF-8 encoding — for example, `encodeURI()` throws an error if it encounters one. Strings that contain no lone surrogates are called **well-formed strings**, and you can check or fix them using `.isWellFormed()` and `.toWellFormed()`. Beyond individual code points, some characters are actually combinations of multiple code points known as **grapheme clusters** (like family emojis joined with the zero-width joiner `U+200D`). Regular string operations in JavaScript (`split("")`, indexing, `length`) work on UTF-16 code units and may split surrogate pairs, while iterating with `[Symbol.iterator]()` works by Unicode code points, properly treating surrogate pairs as single characters.

```
// Lone surrogate example (invalid Unicode)
const lone = "\uD83D"; // High surrogate only
console.log(lone.isWellFormed()); // false
// Well-formed example (valid emoji)
const smile = "\uD83D\uDE04"; // 😄 (high + low surrogate)
console.log(smile.isWellFormed()); // true
// Encoding check
try {
  encodeURI(lone); // ❌ Throws URIError (invalid UTF-8)
} catch (e) {
  console.log("Error:", e.message);
}
// Iteration difference
console.log(smile.length); // 2 (two UTF-16 units)
for (const ch of smile) console.log(ch); // 😄 (iterates by code point)

```