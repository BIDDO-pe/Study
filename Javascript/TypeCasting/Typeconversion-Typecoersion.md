
Type conversion (or typecasting) means transfer of data from one data type to another. _Implicit conversion_ happens when the compiler (for compiled languages) or runtime (for script languages like [JavaScript](https://developer.mozilla.org/en-US/docs/Glossary/JavaScript)) automatically converts data types. The source code can also _explicitly_ require a conversion to take place.

For example, given the expression `"foo" + 1`, the [Number](https://developer.mozilla.org/en-US/docs/Glossary/Number) `1` is implicitly converted into a [String](https://developer.mozilla.org/en-US/docs/Glossary/String) and the expression returns `"foo1"`. Given the instruction `Number("0x11")`, the string `"0x11"` is explicitly converted to the number `17`.


***


Type coercion is the automatic or implicit conversion of values from one data type to another (such as strings to numbers). Type conversion is similar to _type convercion_ because they both convert values from one data type to another with one key difference — _type coercion_ is implicit whereas _type conversion_ can be either implicit _or_ explicit.

```js
const value1 = "5";
const value2 = 9;
let sum = value1 + value2;

console.log(sum);
```

In the above example, JavaScript has _coerced_ the `9` from a number into a string and then concatenated the two values together, resulting in a string of `59`. JavaScript had a choice between a string or a number and decided to use a string.

The compiler could have coerced the `5` into a number and returned a sum of `14`, but it did not. To return this result, you'd have to explicitly convert the `5` to a number using the [`Number()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) method:

```js
sum = Number(value1) + value2;
```
