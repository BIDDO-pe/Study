
This chapter introduces collections of data which are indexed by a key; `Map` and `Set` objects contain elements which are iterable in the order of insertion.

# Map

A `Map` object is a key/value map that can iterate its elements in insertion order.

The **`Map`** object holds key-value pairs and remembers the original insertion order of the keys. Any value (both objects and primitive values) may be used as either a key or a value.

```js
const map = new Map();

map.set("a", 1);
map.set("b", 2);
map.set("c", 3);

console.log(map.get("a"));
// Expected output: 1

map.set("a", 97);

console.log(map.get("a"));
// Expected output: 97

console.log(map.size);
// Expected output: 3

map.delete("b");

console.log(map.size);
// Expected output: 2
```

`Map` objects are collections of key-value pairs. A key in the `Map` **may only occur once**; it is unique in the `Map`'s collection. A `Map` object is iterated by key-value pairs — a `for...of` loop returns a 2-member array of `[key, value]` for each iteration. Iteration happens in _insertion order_, which corresponds to the order in which each key-value pair was first inserted into the map by the `set()` method (that is, there wasn't a key with the same value already in the map when `set()` was called).


The specification states that **maps must provide faster-than-linear access on average** — meaning looking up items should be quicker than checking every element one by one. Internally, a map can be implemented using **any structure**that achieves this, such as a **hash table** (≈ O(1) lookup) or a **search tree** (≈ O(log N) lookup), as long as the average access time is **better than O(N)**.

La especificación indica que los **Map** deben ofrecer tiempos de acceso **más rápidos que lineales** en promedio, es decir, que buscar un elemento sea más rápido que recorrer toda la colección. Internamente, pueden implementarse con **cualquier estructura de datos** que cumpla esto, como una **tabla hash** (≈ O(1)) o un **árbol de búsqueda** (≈ O(log N)), siempre que el acceso promedio sea **mejor que O(N)**.

### Key equality 

Value equality is based on the [SameValueZero](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Equality_comparisons_and_sameness#same-value-zero_equality) algorithm. (It used to use [SameValue](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Equality_comparisons_and_sameness#same-value_equality_using_object.is), which treated `0`and `-0` as different. Check [browser compatibility](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map#browser_compatibility).) This means [`NaN`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/NaN) is considered the same as `NaN`(even though `NaN !== NaN`) and all other values are considered equal according to the semantics of the `===` operator. Also, for object keys, equality is based on object identity. They are compared by reference, not by value. See [Using the Map object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map#using_the_map_object) for examples.

## Objects vs Map

[`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) is similar to `Map`—both let you set keys to values, retrieve those values, delete keys, and detect whether something is stored at a key. For this reason (and because there were no built-in alternatives), `Object` has been used as `Map` historically.

However, there are important differences that make `Map` preferable in some cases:

| Característica              | **Map**                                                                                                                                                                                 | **Object**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Accidental Keys**         | Un `Map` **no contiene claves por defecto**; solo las que se añaden explícitamente.                                                                                                     | Un `Object` tiene un **prototipo**, por lo que contiene claves por defecto que pueden **entrar en conflicto** con las tuyas si no tienes cuidado.💡 _Esto puede evitarse usando_ `Object.create(null)`, _aunque es poco común._                                                                                                                                                                                                                                                                                                                                                                     |
| **Seguridad**               | Un `Map` es **seguro para usar con claves y valores proporcionados por el usuario.**                                                                                                    | Asignar pares clave-valor proporcionados por el usuario a un `Object` puede permitir que un atacante **sobrescriba el prototipo del objeto**, provocando ataques de **inyección de objetos o contaminación del prototipo**.🛡️ _Esto también puede mitigarse usando un objeto con prototipo nulo._                                                                                                                                                                                                                                                                                                  |
| **Tipos de Claves**         | Las claves de un `Map`pueden ser **de cualquier tipo**(funciones, objetos o primitivos).                                                                                                | Las claves de un `Object` deben ser **cadenas (`String`) o símbolos (`Symbol`).**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **Orden de las Claves**     | Las claves de un `Map`están **ordenadas según el orden de inserción**.                                                                                                                  | Aunque hoy en día las claves de un `Object` también están ordenadas, **no siempre fue así** y las reglas son más complejas.📜 El orden fue definido para propiedades propias en **ES2015**, y extendido a propiedades heredadas en **ES2020**.Diferentes métodos recorren diferentes subconjuntos de propiedades:• `for...in` → solo propiedades enumerables con clave string• `Object.keys()`→ solo propiedades propias y enumerables con clave string• `Object.getOwnPropertyNames()` → incluye propiedades no enumerables• `Object.getOwnPropertySymbols()` → solo propiedades con clave símbolo |
| **Tamaño (Size)**           | El número de elementos se obtiene fácilmente con la propiedad **`.size`**.                                                                                                              | Contar los elementos requiere más trabajo, normalmente usando:`Object.keys(obj).length`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| **Iteración**               | Un `Map` es **iterable directamente**, por lo que puede usarse en un `for...of`.                                                                                                        | Un `Object` **no es iterable por defecto** con `for...of`.🔹 Se puede obtener un iterable con `Object.keys()`, `Object.values()` o `Object.entries()`.🔹 También puedes recorrerlo con `for...in`, que itera propiedades enumerables.                                                                                                                                                                                                                                                                                                                                                               |
| **Rendimiento**             | 🟢 **Mejor rendimiento** en escenarios donde se agregan o eliminan muchas claves frecuentemente.                                                                                        | 🔴 **Menor rendimiento** en escenarios con muchas adiciones o eliminaciones de claves.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| **Serialización y Parsing** | ❌ Sin soporte nativo para serializar o convertir con `JSON`.💡 _Se puede implementar manualmente usando_`JSON.stringify()`_con un_ **replacer**, _y_`JSON.parse()` _con un_**reviver**. | ✅ **Soporte nativo**:• `JSON.stringify(obj)` → convierte a JSON• `JSON.parse(json)` → convierte desde JSON                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
|                             |                                                                                                                                                                                         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |


| Feature                     | **Map**                                                                                                                                                                             | **Object**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Accidental Keys**         | A `Map` **has no default keys**; it only contains what you explicitly add.                                                                                                          | An `Object` has a **prototype**, so it includes default keys that can **collide** with your own if you’re not careful.💡 _This can be avoided by using_`Object.create(null)`, _though this is rarely done._                                                                                                                                                                                                                                                                                                                                         |
| **Security**                | A `Map` is **safe to use** with user-provided keys and values.                                                                                                                      | Assigning user-provided key-value pairs to an `Object` may let an attacker **override the object’s prototype**, leading to **object injection** or **prototype pollution** attacks.🛡️ _This can also be mitigated by using a null-prototype object._                                                                                                                                                                                                                                                                                               |
| **Key Types**               | A `Map` can use **any value** as a key (including functions, objects, or primitives).                                                                                               | The keys of an `Object` must be either a **string** or a **symbol**.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| **Key Order**               | The keys in a `Map` are **ordered in insertion order**.                                                                                                                             | Although ordinary `Object` keys are ordered today, this was not always the case, and the rules are more complex.📜 Key order was defined for own properties in **ES2015**, and extended to inherited ones in **ES2020**.Different methods iterate different subsets of properties:• `for...in` → enumerable string-keyed properties• `Object.keys()` → own enumerable string-keyed properties• `Object.getOwnPropertyNames()` → own string-keyed properties, even if non-enumerable• `Object.getOwnPropertySymbols()` → own symbol-keyed properties |
| **Size**                    | The number of items is easily retrieved from the **`.size`** property.                                                                                                              | Counting items is more cumbersome — usually done via:`Object.keys(obj).length`                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| **Iteration**               | A `Map` is **directly iterable**, so you can use it in a `for...of` loop.                                                                                                           | An `Object` is **not directly iterable** by default with `for...of`.🔹 You can obtain an iterable using `Object.keys()`, `Object.values()`, or `Object.entries()`.🔹 You can also use `for...in` to iterate over enumerable properties.                                                                                                                                                                                                                                                                                                             |
| **Performance**             | 🟢 **Better performance** for frequent additions and deletions of key-value pairs.                                                                                                  | 🔴 **Not optimized** for frequent key additions or removals.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **Serialization & Parsing** | ❌ No native support for `JSON` serialization or parsing.💡 _You can implement this manually using_`JSON.stringify()` _with a_ **replacer** _and_`JSON.parse()` _with a_**reviver**. | ✅ **Native support**:• `JSON.stringify(obj)` → converts to JSON• `JSON.parse(json)` → parses JSON into an object                                                                                                                                                                                                                                                                                                                                                                                                                                    |

### Setting object properties

Setting Object properties works for Map objects as well, and can cause considerable confusion.
Therefore, this appears to work in a way:

```js
const wrongMap = new Map();
wrongMap["bla"] = "blaa";
wrongMap["bla2"] = "blaaa2";

console.log(wrongMap); // Map { bla: 'blaa', bla2: 'blaaa2' }
```

But that way of setting a property does not interact with the Map data structure. It uses the feature of the generic object. The value of 'bla' is not stored in the Map for queries. Other operations on the data fail:

```js
wrongMap.has("bla"); // false
wrongMap.delete("bla"); // false
console.log(wrongMap); // Map { bla: 'blaa', bla2: 'blaaa2' }
```

The correct usage for storing data in the Map is through the `set(key, value)` method.

```js
const contacts = new Map();
contacts.set("Jessie", { phone: "213-555-1234", address: "123 N 1st Ave" });
contacts.has("Jessie"); // true
contacts.get("Hilary"); // undefined
contacts.set("Hilary", { phone: "617-555-4321", address: "321 S 2nd St" });
contacts.get("Jessie"); // {phone: "213-555-1234", address: "123 N 1st Ave"}
contacts.delete("Raymond"); // false
contacts.delete("Jessie"); // true
console.log(contacts.size); // 1
```

### Map-like browser API's

**Browser `Map`-like objects** (or "maplike objects") are [Web API](https://developer.mozilla.org/en-US/docs/Web/API) interfaces that behave in many ways like a `Map`.

Just like `Map`, entries can be iterated in the same order that they were added to the object. `Map`-like objects and `Map` also have properties and methods that share the same name and behavior. However unlike `Map` they only allow specific predefined types for the keys and values of each entry.

The allowed types are set in the specification **IDL definition**. For example, [`RTCStatsReport`](https://developer.mozilla.org/en-US/docs/Web/API/RTCStatsReport) is a `Map`-like object that must use strings for keys and objects for values. This is defined in the specification IDL below:
```js
interface RTCStatsReport {
  readonly maplike<DOMString, object>;
};
```

`Map`-like objects are either read-only or read-writable (see the `readonly` keyword in the IDL above).

- Read-only `Map`-like objects have the property [`size`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/size), and the methods: [`entries()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/entries), [`forEach()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/forEach), [`get()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/get), [`has()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/has), [`keys()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/keys), [`values()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/values), and [`Symbol.iterator()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/Symbol.iterator).
- Writeable `Map`-like objects additionally have the methods: [`clear()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/clear), [`delete()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/delete), and [`set()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/set).

The methods and properties have the same behavior as the equivalent entities in `Map`, except for the restriction on the types of the keys and values.

The following are examples of read-only `Map`-like browser objects:

- [`AudioParamMap`](https://developer.mozilla.org/en-US/docs/Web/API/AudioParamMap)
- [`RTCStatsReport`](https://developer.mozilla.org/en-US/docs/Web/API/RTCStatsReport)
- [`EventCounts`](https://developer.mozilla.org/en-US/docs/Web/API/EventCounts)
- [`KeyboardLayoutMap`](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardLayoutMap)
- [`MIDIInputMap`](https://developer.mozilla.org/en-US/docs/Web/API/MIDIInputMap)
- [`MIDIOutputMap`](https://developer.mozilla.org/en-US/docs/Web/API/MIDIOutputMap)

## Instance methods

[`Map.prototype.clear()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/clear)

Removes all key-value pairs from the `Map` object.

[`Map.prototype.delete()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/delete)

Removes the entry specified by the key from this `Map`.

[`Map.prototype.entries()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/entries)

Returns a new Iterator object that contains a two-member array of `[key, value]` for each element in the `Map` object in insertion order.

[`Map.prototype.forEach()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/forEach)

Calls `callbackFn` once for each key-value pair present in the `Map` object, in insertion order. If a `thisArg` parameter is provided to `forEach`, it will be used as the `this` value for each callback.

[`Map.prototype.get()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/get)

Returns the value corresponding to the key in this `Map`, or `undefined` if there is none.

[`Map.prototype.getOrInsert()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/getOrInsert) Experimental

Returns the value corresponding to the specified key in this `Map`. If the key is not present, it inserts a new entry with the key and a given default value, and returns the inserted value.

[`Map.prototype.getOrInsertComputed()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/getOrInsertComputed) Experimental

Returns the value corresponding to the specified key in this `Map`. If the key is not present, it inserts a new entry with the key and a default value computed from a given callback, and returns the inserted value.

[`Map.prototype.has()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/has)

Returns a boolean indicating whether an entry with the specified key exists in this `Map` or not.

[`Map.prototype.keys()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/keys)

Returns a new Iterator object that contains the keys for each element in the `Map` object in insertion order.

[`Map.prototype.set()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/set)

Adds a new entry with a specified key and value to this `Map`, or updates an existing entry if the key already exists.

[`Map.prototype.values()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/values)

Returns a new Iterator object that contains the values for each element in the `Map` object in insertion order.

[`Map.prototype[Symbol.iterator]()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/Symbol.iterator)

Returns a new Iterator object that contains a two-member array of `[key, value]` for each element in the `Map` object in insertion order.

```js
const myMap = new Map();

const keyString = "a string";
const keyObj = {};
const keyFunc = () => {};

// setting the values
myMap.set(keyString, "value associated with 'a string'");
myMap.set(keyObj, "value associated with keyObj");
myMap.set(keyFunc, "value associated with keyFunc");

console.log(myMap.size); // 3

// getting the values
console.log(myMap.get(keyString)); // "value associated with 'a string'"
console.log(myMap.get(keyObj)); // "value associated with keyObj"
console.log(myMap.get(keyFunc)); // "value associated with keyFunc"

console.log(myMap.get("a string")); // "value associated with 'a string'", because keyString === 'a string'
console.log(myMap.get({})); // undefined, because keyObj !== {}
console.log(myMap.get(() => {})); // undefined, because keyFunc !== () => {}
```

### Iterating Map with for...of

`for..of` returns an 2 dimensional array [key,value]

```js
const myMap = new Map();
myMap.set(0, "zero");
myMap.set(1, "one");

for (const [key, value] of myMap) {
  console.log(`${key} = ${value}`);
}
// 0 = zero
// 1 = one

for (const key of myMap.keys()) {
  console.log(key);
}
// 0
// 1

for (const value of myMap.values()) {
  console.log(value);
}
// zero
// one

for (const [key, value] of myMap.entries()) {
  console.log(`${key} = ${value}`);
}
// 0 = zero
// 1 = one
```

### Iterating Map with forEach()
```js
myMap.forEach((value, key) => {
  console.log(`${key} = ${value}`);
});
// 0 = zero
// 1 = one
```

### Relation with Arrays objects

```js
const kvArray = [
  ["key1", "value1"],
  ["key2", "value2"],
];

// Use the regular Map constructor to transform a 2D key-value Array into a map
const myMap = new Map(kvArray);

console.log(myMap.get("key1")); // "value1"

// Use Array.from() to transform a map into a 2D key-value Array
console.log(Array.from(myMap)); // Will show you exactly the same Array as kvArray

// A succinct way to do the same, using the spread syntax
console.log([...myMap]);

// Or use the keys() or values() iterators, and convert them to an array
console.log(Array.from(myMap.keys())); // ["key1", "key2"]
```

### Cloning and mergin Maps

Just like `Array`s, `Map`s can be cloned:

```js
const original = new Map([[1, "one"]]);

const clone = new Map(original);

console.log(clone.get(1)); // one
console.log(original === clone); // false (useful for shallow comparison)
```

Maps can be merged, maintaining key uniqueness:

```js
const first = new Map([
  [1, "one"],
  [2, "two"],
  [3, "three"],
]);

const second = new Map([
  [1, "uno"],
  [2, "dos"],
]);

// Merge two maps. The last repeated key wins.
// Spread syntax essentially converts a Map to an Array
const merged = new Map([...first, ...second]);

console.log(merged.get(1)); // uno
console.log(merged.get(2)); // dos
console.log(merged.get(3)); // three
```


# WeakMap

A **WeakMap** is a collection of key/value pairs where _keys must be objects (or unregistered Symbols)_ and values can be any type. What makes it “weak” is that the keys are held _weakly_, meaning the presence of an object as a key in the WeakMap **does not prevent that object from being garbage-collected**. Once a key object is collected, its associated value becomes eligible for collection too.

###  Key characteristics

- Keys: Must be objects (or non-registered Symbols). [MDN Web Docs+1](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WeakMap)

- Weak reference: Doesn’t prevent key objects from being garbage collected. [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WeakMap)

- No enumeration: You **cannot** iterate over a WeakMap’s keys/values because doing so would require exposing which objects still exist (which is non-deterministic). [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WeakMap)

- Use-cases: Useful for associating metadata with objects (for example private data for class instances), or caching results keyed by objects, while avoiding memory leaks. [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WeakMap)


### Main API methods

- `new WeakMap([iterable])` – create a new WeakMap. [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WeakMap)

- `weakmap.set(key, value)` – associates the value with the object key. [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WeakMap)

- `weakmap.get(key)` – returns the value for the key (or `undefined` if none). [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WeakMap)

- `weakmap.has(key)` – returns `true` if an entry with the given key exists. [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WeakMap)

- `weakmap.delete(key)` – removes the entry with the given key. [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WeakMap)


###  When to use WeakMap vs Map

|When you need…|Use `WeakMap`|
|---|---|
|Associate data with objects that can be GC’d|✅ WeakMap (avoids memory leaks)|
|A collection you can iterate or count|❌ WeakMap doesn’t support enumeration or size|

---

###  In simple terms

A WeakMap is like a Map meant for _object keys only_, with built-in support for letting its keys (and their associated values) be cleaned up automatically by the garbage collector. Because you cannot iterate a WeakMap or inspect its contents fully, its usage is suited for “hidden”, internal associations rather than public collections.

# Set

`Set` objects are collections of values. A value in the set **may only occur once**; it is unique in the set's collection. You can iterate through the elements of a set in insertion order. The insertion order_corresponds to the order in which each element was inserted into the set by the [`add()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/add) method successfully (that is, there wasn't an identical element already in the set when `add()` was called).

The specification requires sets to be implemented "that, on average, provide access times that are sublinear on the number of elements in the collection". Therefore, it could be represented internally as a hash table (with O(1) lookup), a search tree (with O(log(N)) lookup), or any other data structure, as long as the complexity is better than O(N).

### Value equality 
Value equality is based on the [SameValueZero](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Equality_comparisons_and_sameness#same-value-zero_equality) algorithm. (It used to use [SameValue](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Equality_comparisons_and_sameness#same-value_equality_using_object.is), which treated `0`and `-0` as different. Check [browser compatibility](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set#browser_compatibility).) This means [`NaN`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/NaN) is considered the same as `NaN`(even though `NaN !== NaN`) and all other values are considered equal according to the semantics of the `===` operator. Also, for object keys, equality is based on object identity. They are compared by reference, not by value. See [Using the Set object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set#using_the_set_object) for examples.

### Performance
The [`has`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/has) method checks if a value is in the set, using an approach that is, on average, quicker than testing most of the elements that have previously been added to the set. In particular, it is, on average, faster than the [`Array.prototype.includes`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes) method when an array has a `length` equal to a set's `size`.

### Set composition

The `Set` object provides some methods that allow you to compose sets like you would with mathematical operations. These methods include:

![[set.png]]

To make them more generalizable, these methods don't just accept `Set` objects, but anything that's [set-like](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set#set-like_objects).

### Set-like objects

All [set composition methods](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set#set_composition) require [`this`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this) to be an actual `Set` instance, but their arguments just need to be set-like. A _set-like object_ is an object that provides the following:

- A [`size`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/size) property that contains a number.
- A [`has()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/has) method that takes an element and returns a boolean.
- A [`keys()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/keys) method that returns an [iterator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols) of the elements in the set.

For example, [`Map`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) objects are set-like because they also have [`size`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/size), [`has()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/has), and [`keys()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/keys), so they behave just like sets of keys when used in set methods:

```js
const a = new Set([1, 2, 3]);
const b = new Map([
  [1, "one"],
  [2, "two"],
  [4, "four"],
]);
console.log(a.union(b)); // Set(4) {1, 2, 3, 4}
```

[Arrays](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) are not set-like because they don't have a `has()` method or the `size` property, and their `keys()` method produces indices instead of elements. [`WeakSet`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WeakSet) objects are also not set-like because they don't have a `keys()` method.

### Set-like browser API's

Browser **`Set`-like objects** (or "setlike objects") are [Web API](https://developer.mozilla.org/en-US/docs/Web/API) interfaces that behave in many ways like a `Set`.

Just like `Set`, elements can be iterated in the same order that they were added to the object. `Set`-like objects and `Set` also have properties and methods that share the same name and behavior. However unlike `Set` they only allow a specific predefined type for each entry.

The allowed types are set in the specification IDL definition. For example, [`GPUSupportedFeatures`](https://developer.mozilla.org/en-US/docs/Web/API/GPUSupportedFeatures) is a `Set`-like object that must use strings as the key/value. This is defined in the specification IDL

```js
interface GPUSupportedFeatures {
  readonly setlike<DOMString>;
};
```

`Set`-like objects are either read-only or read-writable (see the `readonly` keyword in the IDL above).

- Read-only `Set`-like objects have the property [`size`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/size), and the methods: [`entries()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/entries), [`forEach()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/forEach), [`has()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/has), [`keys()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/keys), [`values()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/values), and [`Symbol.iterator()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/Symbol.iterator).
- Writeable `Set`-like objects additionally have the methods: [`clear()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/clear), [`delete()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/delete), and [`add()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/add).

The methods and properties have the same behavior as the equivalent entities in `Set`, except for the restriction on the types of the entry.

The following are examples of read-only `Set`-like browser objects:

- [`GPUSupportedFeatures`](https://developer.mozilla.org/en-US/docs/Web/API/GPUSupportedFeatures)
- [`XRAnchorSet`](https://developer.mozilla.org/en-US/docs/Web/API/XRAnchorSet)

The following are examples of writable `Set`-like browser objects:

- [`CustomStateSet`](https://developer.mozilla.org/en-US/docs/Web/API/CustomStateSet)
- [`FontFaceSet`](https://developer.mozilla.org/en-US/docs/Web/API/FontFaceSet)
- [`Highlight`](https://developer.mozilla.org/en-US/docs/Web/API/Highlight)

### Instance Methods

[`Set.prototype.size`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/size)

Returns the number of values in the `Set` object.

[`Set.prototype.add()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/add)

Inserts the specified value into this set, if it is not already present.

[`Set.prototype.clear()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/clear)

Removes all elements from the `Set` object.

[`Set.prototype.delete()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/delete)

Removes the specified value from this set, if it is in the set.

[`Set.prototype.difference()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/difference)

Takes a set and returns a new set containing elements in this set but not in the given set.

[`Set.prototype.entries()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/entries)

Returns a new iterator object that contains **an array of `[value, value]`** for each element in the `Set` object, in insertion order. This is similar to the [`Map`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) object, so that each entry's _key_ is the same as its _value_ for a `Set`.

[`Set.prototype.forEach()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/forEach)

Calls `callbackFn` once for each value present in the `Set` object, in insertion order. If a `thisArg`parameter is provided, it will be used as the `this` value for each invocation of `callbackFn`.

[`Set.prototype.has()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/has)

Returns a boolean indicating whether the specified value exists in this `Set` or not.

[`Set.prototype.intersection()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/intersection)

Takes a set and returns a new set containing elements in both this set and the given set.

[`Set.prototype.isDisjointFrom()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/isDisjointFrom)

Takes a set and returns a boolean indicating if this set has no elements in common with the given set.

[`Set.prototype.isSubsetOf()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/isSubsetOf)

Takes a set and returns a boolean indicating if all elements of this set are in the given set.

[`Set.prototype.isSupersetOf()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/isSupersetOf)

Takes a set and returns a boolean indicating if all elements of the given set are in this set.

[`Set.prototype.keys()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/keys)

An alias for [`Set.prototype.values()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/values).

[`Set.prototype.symmetricDifference()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/symmetricDifference)

Takes a set and returns a new set containing elements which are in either this set or the given set, but not in both.

[`Set.prototype.union()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/union)

Takes a set and returns a new set containing elements which are in either or both of this set and the given set.

[`Set.prototype.values()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/values)

Returns a new iterator object that yields the **values** for each element in the `Set` object in insertion order.

[`Set.prototype[Symbol.iterator]()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/Symbol.iterator)

Returns a new iterator object that yields the **values** for each element in the `Set` object in insertion order.

### Examples : 
_Using the set object_

```js
const mySet1 = new Set();

mySet1.add(1); // Set(1) { 1 }
mySet1.add(5); // Set(2) { 1, 5 }
mySet1.add(5); // Set(2) { 1, 5 }
mySet1.add("some text"); // Set(3) { 1, 5, 'some text' }
const o = { a: 1, b: 2 };
mySet1.add(o);

mySet1.add({ a: 1, b: 2 }); // o is referencing a different object, so this is okay

mySet1.has(1); // true
mySet1.has(3); // false, since 3 has not been added to the set
mySet1.has(5); // true
mySet1.has(Math.sqrt(25)); // true
mySet1.has("Some Text".toLowerCase()); // true
mySet1.has(o); // true

mySet1.size; // 5

mySet1.delete(5); // removes 5 from the set
mySet1.has(5); // false, 5 has been removed

mySet1.size; // 4, since we just removed one value

mySet1.add(5); // Set(5) { 1, 'some text', {...}, {...}, 5 } - a previously deleted item will be added as a new item, it will not retain its original position before deletion

console.log(mySet1); // Set(5) { 1, "some text", {…}, {…}, 5 }
```

*Iterating sets*

```js
for (const item of mySet1) {
  console.log(item);
}
// 1, "some text", { "a": 1, "b": 2 }, { "a": 1, "b": 2 }, 5

for (const item of mySet1.keys()) {
  console.log(item);
}
// 1, "some text", { "a": 1, "b": 2 }, { "a": 1, "b": 2 }, 5

for (const item of mySet1.values()) {
  console.log(item);
}
// 1, "some text", { "a": 1, "b": 2 }, { "a": 1, "b": 2 }, 5

// key and value are the same here
for (const [key, value] of mySet1.entries()) {
  console.log(key);
}
// 1, "some text", { "a": 1, "b": 2 }, { "a": 1, "b": 2 }, 5

// Convert Set object to an Array object, with Array.from
const myArr = Array.from(mySet1); // [1, "some text", {"a": 1, "b": 2}, {"a": 1, "b": 2}, 5]

// the following will also work if run in an HTML document
mySet1.add(document.body);
mySet1.has(document.querySelector("body")); // true

// converting between Set and Array
const mySet2 = new Set([1, 2, 3, 4]);
console.log(mySet2.size); // 4
console.log([...mySet2]); // [1, 2, 3, 4]

// intersect can be simulated via
const intersection = new Set([...mySet1].filter((x) => mySet2.has(x)));

// difference can be simulated via
const difference = new Set([...mySet1].filter((x) => !mySet2.has(x)));

// Iterate set entries with forEach()
mySet2.forEach((value) => {
  console.log(value);
});
// 1
// 2
// 3
// 4
```

_Basic set Operations_

```js
function isSuperset(set, subset) {
  for (const elem of subset) {
    if (!set.has(elem)) {
      return false;
    }
  }
  return true;
}

function union(setA, setB) {
  const _union = new Set(setA);
  for (const elem of setB) {
    _union.add(elem);
  }
  return _union;
}

function intersection(setA, setB) {
  const _intersection = new Set();
  for (const elem of setB) {
    if (setA.has(elem)) {
      _intersection.add(elem);
    }
  }
  return _intersection;
}

function symmetricDifference(setA, setB) {
  const _difference = new Set(setA);
  for (const elem of setB) {
    if (_difference.has(elem)) {
      _difference.delete(elem);
    } else {
      _difference.add(elem);
    }
  }
  return _difference;
}

function difference(setA, setB) {
  const _difference = new Set(setA);
  for (const elem of setB) {
    _difference.delete(elem);
  }
  return _difference;
}

// Examples
const setA = new Set([1, 2, 3, 4]);
const setB = new Set([2, 3]);
const setC = new Set([3, 4, 5, 6]);

isSuperset(setA, setB); // returns true
union(setA, setC); // returns Set {1, 2, 3, 4, 5, 6}
intersection(setA, setC); // returns Set {3, 4}
symmetricDifference(setA, setC); // returns Set {1, 2, 5, 6}
difference(setA, setC); // returns Set {1, 2}
```

_Relation to arrays_

```js
const myArray = ["value1", "value2", "value3"];

// Use the regular Set constructor to transform an Array into a Set
const mySet = new Set(myArray);

mySet.has("value1"); // returns true

// Use the spread syntax to transform a set into an Array.
console.log([...mySet]); // Will show you exactly the same Array as myArray
```

_Remove duplicate elements from an array_

```js
// Use to remove duplicate elements from an array
const numbers = [2, 13, 4, 4, 2, 13, 13, 4, 4, 5, 5, 6, 6, 7, 5, 32, 13, 4, 5];

console.log([...new Set(numbers)]); // [2, 13, 4, 5, 6, 7, 32]
```

_Relation to strings_

```js
// Case sensitive (set will contain "F" and "f")
new Set("Firefox"); // Set(7) [ "F", "i", "r", "e", "f", "o", "x" ]

// Duplicate omission ("f" occurs twice in the string but set will contain only one)
new Set("firefox"); // Set(6) [ "f", "i", "r", "e", "o", "x" ]
```

_Use a set to ensure the unqueness of a list of values_

```js
const array = Array.from(document.querySelectorAll("[id]")).map((e) => e.id);

const set = new Set(array);
console.assert(set.size === array.length);
```


# WeakSet

A **`WeakSet`** is similar to a `Set`, but it can **only store objects** and holds them **weakly** — meaning if there are no other references to an object, it can be **garbage-collected automatically**.

---

## Key Characteristics

- A `WeakSet` can **only contain objects** (no strings, numbers, or booleans).

- Objects inside are **weakly referenced**, so they don’t prevent garbage collection.

- It is **not iterable** and has **no `.size`** property, because its contents may disappear at any time.

```js
const ws = new WeakSet();

let user1 = { name: "Julio" };
let user2 = { name: "Carmen" };

ws.add(user1);
ws.add(user2);

console.log(ws.has(user1)); // true
ws.delete(user2);
console.log(ws.has(user2)); // false

// Remove the reference
user1 = null;
// The garbage collector will automatically remove that object from the WeakSet

```





