

## Types of conversions

The type casting is of two types in JavaScript. They are the implicit type conversions and the explicit type conversions.

### Implicit type casting

The implicit type casting is the conversion of data type done due to the internal requirement or automatic conversion by the compiler or the interpreter.

To understand the implicit conversion let us consider the example of the boolean values (primitive).

JavaScript expects a boolean value in a conditional expression. So JavaScript will temporarily convert the value in parentheses to a boolean to evaluate the if expression ?

```js
val = 45;
val = 2; 
if (val) { // val = true
console.log( 'yes, val exists' ); }
```

The values 0, -0, '' (empty string), NaN, undefined, and null, evaluate to false and all other values evaluate to true, even empty arrays and objects.

### Implicit conversion with == operator

Type conversion is also performed when comparing values using the equal (== ) and not equal (!=) operators. So when you compare the number 125 with a string '125' using the equals (== ) operator, the expression evaluates to true ?

```js
console.log( 125 == '125' ); //true
```

Type conversion is not performed when using the identical (=== )  and not identical (!== ) operators.

