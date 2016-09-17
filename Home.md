# Jack-of-All-Decorators (beta)

Is a **TypeScript** library that contains may useful class decorators to help remove some of the tiresome boiler-plate from TypeScript/JavaScript development.
- **Jsonables** adds JSON Serialization/Deserialization to classes.
- **Decorators** wraps class members with convenient transformers, like **lodash** functions and others.

### Contents
- [**Installation and Usage**](#installation-and-usage)
- [**Jsonables Module**](#jsonables-module)
    - [Default Configuration](#default-configuration)
    - [Advanced Configuration Decorators](#advanced-json-serialization-configuration)
    - [Transformers](#transformers)
- [**Decorators Module**](#decorators-module)
    - [Arrays](#arrays) -- `difference, differenceWith, filterTruthy, flatten, fromTuples, intersection, intersectionWith, iterator, mean, reverse, sample, shuffle, sort, sum, takeWhile, union, unionWith, unique, uniqueWith, xor, xorWith, zip, unzip`
    - [Dates](#dates) -- `dateFormat`
    - [Functions](#functions) -- `curry, defensiveCopy, delay, debounce, defer, iterable, lazy, memoize, partial, rearg, throttle, tryCatch`
    - [Objects](#objects) -- `at, defaults, extend, includes,  mapKeys, mapValues, omit, orderBy, toTuples, toValues`
    - [Properties](#properties) -- `getterSetter, setterGetter`
    - [Strings](#strings) -- `cast, escape, pad, padLeft, padRight, repeat, runcate, trim, camelCase, kebabCase, snakeCase, startCase, titleCase, words`

### Jsonables - JSON Serialization/Deserialization of Classes.
Jsonable decorators make classes JSON serializable by adding the `toJSON()` method.

**Example Class with Basic JSON Serialization:**
```ts
@Json.Serializable()
class MyClass {
    
    constructor (
        public foo: string = "",
        private _bar: string = ""
    ) {}
    
    public getBar () {
        return this._bar;
    }
    
    public setBar (v: string) {
        this._bar = v;
    }
}

const myClass = new MyClass ("a", "b");
const json = myClass.toJSON();
console.log(JSON.stringify(myClass));
// Outputs: {"foo": "a", "bar": "b"}

```

**Example JSON Deserialization:**
```ts
const myNewClass = Json.Serializer.deserialize<MyClass>(MyClass, json);
assert.equals(myClass.foo, myNewClass.foo);
assert.equals(myClass.getBar(), myNewClass.getBar());
```

Note: **Jsonables** offers highly customizable JSON serialization options beyond the basic example above. Explore the docs to learn more.

### Decorators - Wrap Class Members with Useful Transformers

The **Decorators** module provides many decorators to augment the input and output of class members. Most deocrators use the amazing **lodash** library. A few others provide features beyond what **lodash** offers.

**Example Decorator Usage:**
```ts
class MyClass {

    private _createdOn = new Date();

    // Returns a copy of the _createdOn Date object.
    @defensiveCopy
    public get createdOn () {
        return this._createdOn;
    }
    
    // Returns the sum of the array: 15.
    @sum
    public getTotal () {
        return [1, 2, 3, 4, 5];
    }
    
    // Returns: &lt;strong&gt;TypeScript &amp; JavaScript&lt;/strong&gt;
    @escape
    pubic getHTMLSafe () {
        return "<strong>TypeScript & JavaScript</strong>";
    }
    
    // Returns: Saturday, June 9, 2007
    @dateFormat("fullDate")
    public getDate() {
        return new Date();
    }
}
```

---

## Installation and Usage

Install via `npm`:

`npm install jack-of-all-decorators`

To import the entire core set of functionality:

```ts
import * as Jack from "jack-of-all-decorators";

@Jack.Json.Serializable()
class MyClass {
    @Jack.repeat(5)
    public getValue() {
        return "value";
    }
}
```
```ts
import { Json, repeat } from "jack-of-all-decorators";

@Json.Serializable()
class MyClass {

    @repeat(5)
    public getValue() {
        return "value";
    }
}
```

To import what you need and use it with ES next function bind (best overall method, if possible):

```ts
import { Json } from "jack-of-all-decorators/jsonables";
import { repeat } from "jack-of-all-decorators/decorators";
import { repeat } from "jack-of-all-decorators/decorators/strings";
```

### TypeScript Compilation
The **TypeScript Compiler** must have the `experimentalDecorators` flag set to `true`.  
FYI, the `emitDecoratorMetadata` flag is not necessary.

