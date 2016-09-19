# Jack-of-All-Decorators (beta)

Is a **TypeScript** library that contains may useful class decorators to help remove some of the tiresome boiler-plate from TypeScript/JavaScript development.
- **Jsonables** adds JSON Serialization/Deserialization to classes.
- **Decorators** wraps class members with convenient transformers, like **lodash** functions and others.
- **Dependency Injection** handles instantiation/destruction of class dependencies at the global and/or module level.

### Contents
- [**Installation and Usage**](Installation-and-Usage)
- [**Jsonables Module**](Jsonables-Module)
    - [Default Configuration](Jsonables-Module#default-configuration)
    - [Advanced Configuration Decorators](Jsonables-Module#advanced-json-serialization-configuration)
    - [Transformers](Jsonables-Module#transformers)
- [**Decorators Module**](Decorators-Module)
    - [Arrays](Decorators-Module#arrays) -- `difference, differenceWith, filterTruthy, flatten, fromTuples, intersection, intersectionWith, iterator, mean, reverse, sample, shuffle, sort, sum, takeWhile, union, unionWith, unique, uniqueWith, xor, xorWith, zip, unzip`
    - [Dates](Decorators-Module#dates) -- `dateFormat`
    - [Functions](Decorators-Module#functions) -- `curry, defensiveCopy, delay, debounce, defer, iterable, lazy, memoize, partial, rearg, throttle, tryCatch`
    - [Objects](#objects) -- `at, defaults, extend, includes,  mapKeys, mapValues, omit, orderBy, toTuples, toValues`
    - [Properties](Decorators-Module#properties) -- `getterSetter, setterGetter`
    - [Strings](Decorators-Module#strings) -- `cast, escape, pad, padLeft, padRight, repeat, runcate, trim, camelCase, kebabCase, snakeCase, startCase, titleCase, words`
- [**Dependency Injection Module**](Dependency-Injection-Module)

