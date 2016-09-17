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

