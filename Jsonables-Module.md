# Jsonables Module

- [Default Configuration](#default-configuration)
- [Advanced Configuration Decorators](#advanced-json-serialization-configuration)
- [Transformers](#transformers)

The **Jsonables** decorators make a regular class JSON serializable and deserializable by adding a public `toJSON()` method and a hidden (by `Symbol`) deserialize method.

To mark a class as Jsonable, prefix the decorator `@Json.Serializable()` to the class declaration.

### Default Configuration

Simply adding the `@Json.Serializable()` decorator to a class will apply the basic confguration to the class. Take, for example, this pseudo-class.

```ts
@Json.Serializable()
class MyClass {
    public fooProp: string = ""
    public barProp: string;
    private _fooPrivateProp: string = "";
    
    constructor (
        public fooParam: string,
        public barParam: string = "",
        private _barPrivateParam: string = ""
    ) {}
    
    public get fooBar () { ... }
    public set fooBar () { ... }
    
    public getFoo () { ... }
    public setFoo (v: string) { ... }
    
    public barInterface (v?: string) {
        if (v === undefined) return this._barPrivateParam;
        this._barPrivateParam = v;
    }
}
```
The added `toJSON()` method will produce the following JSON:
```json
{
    "fooProp": "",
    "barParam": "",
    "fooBar": "...",
    "foo": "...",
    "barInterface": ""
}
```

This is how `@Json.Serializable()` handled the class:
- `fooProp` was seen because it has a default value.
- `barProp` was ignored because it has no default value.
- `_fooPrivateProp` was ignored because it begins with the underscore (`_`) character.
- The constructor params `fooParam`, `barParam` and `_barPrivateParam` were similarly handled.
- The getter/setter `fooBar` was seen and handled.
- The methods `getFoo()` and `setFoo()` were identified as related by removing the get/set prefixes. Their JSON property was assigned as `foo`. If the methods `getFooBar2` and `setFooBar2` were added, they would be assigned the `fooBar2` JSON property.
- `barInterface` was assigned as the getter and setter for the `barInterface` JSON property. All non-obviously paired methods will be treated this way.

"So," you ask, "What if these defaults don't work for me?"

"I'm glad you ask," he replied.

### Advanced JSON Serialization Configuration

There will be times when your class and JSON object will not so nicely mirror their properties. The **Jsonables** module provides other decorators to fine-tune your JSON serialization.

**Note: Adding even one Jsonables decorator to a member will stop all of the basic configuration setup. You're either all-in or all-out.**

To customize JSON serialization, you must explicitly add decorators to all class members you want to serialize. Unlike default configuration, class members with decorators will be seen regardless if they have default values or not.

##### `@Json.Serializable ( configs: IClassConfig )`
The `@Json.Serializable` class decorator can be passed a configuration object with the following properties:
- `defaultConstruction: string[]` will pass the given values to a class during deserialization.
- `autoNameGetters: boolean = true` will identify get*/set* methods and pair them. For example `getFoo()` and `setFoo()` from above.
- `undefinedToNull: boolean = true` will change any `undefined` values to `null`.
- `ignoreNulls: boolean = false` will drop JSON properties that are `null`.
- `toCamelCase: boolean = false` will force class members to camelCase in the JSON.
- `toKebabCase: boolean = false` will force class members to kebab-case in the JSON.
- `toSnakeCase: boolean = false` will force class members to snake_case in the JSON.

##### `@serializeMethod ( name?: string, ...transformers: ITransformerResponse[] )`
##### `@deserializeMethod ( name?: string, ...transformers: ITransformerResponse[] )`
Add these decorators to class methods you want to serialize and deserialize respectively.
- `name: string` overrides the default JSON key.
- `...transformers: ITransformerResponse[]` can affect the JSON value. See below.

##### `@serializeParam ( name?: string, ...transformers: ITransformerResponse[] )`
##### `@deserializeParam ( name?: string, ...transformers: ITransformerResponse[] )`
Add these decorators to constructor parameters you want to serialize and deserialize respectively.

##### `@Json.serializeProperty ( name?: string, ...transformers: ITransformerResponse[] )`
##### `@Json.deserializeProperty ( name?: string, ...transformers: ITransformerResponse[] )`
Add these decorators to class properties (variables) you want to serialize and deserialize respectively.

### Transformers
Transformers are simple functions that can affect the values of serializable members.
- `Json.transformers.DefaultValue ( value: any )` will replace `undefined` with the given value.
- `Json.transformers.OverrideValue ( value: any )` will change any value to the given value.
- `Json.transformers.IsRequired` will throw a `ReferenceError` if the value is `undefined`.
- `Json.transformers.ToBoolean` will cast the value as a `boolean`.
    - Strings with these values are `false`: `"false"`, `"0"`, `"no"`, `"off"` and `""`.
    - Arrays with zero length are `false`.
    - Empty objects are `false`.
    - Else, basic JavaScript truthiness will be enforced.
- `Json.transformers.ToNumber` will `parseFloat` the value.
- `Json.transformers.ToString` will cast the value as a string.

**Examples:**
```ts
@Json.Serializable({
    defaultConstruction: [ "fooParam value", "barParam value", "_barPrivateParam value" ],
    ignoreNulls: true,
})
class MyClass {

    @serializeProperty() @deserializeProperty()
    public fooProp: string = ""
    @serializeProperty() @deserializeProperty()
    public barProp: string;
    private _fooPrivateProp: string = "";
    
    constructor (
        @serializeParam() @deserializeParam()
        public fooParam: string,
        @serializeParam() @deserializeParam()
        public barParam: string = "",
        private _barPrivateParam: string = ""
    ) {}
    
    // Only put the decorators on the getter or setter. Not both.
    @Json.serializeMethod()
    @Json.deserializeMethod()
    public get fooBar () { ... }
    public set fooBar () { ... }
    
    // Changes the default key of "foo" to "isFoo".
    // Returns the value as a boolean.
    @Json.serializeMethod ( "isFoo", Json.transformers.ToBoolean )
    public getFoo () {...}
    
    // Changes the default key of "foo" to "isFoo"
    // Changes the JSON boolean to a string.
    @Json.deserializeMethod ( "isFoo", Json.transformers.ToString )
    public setFoo (v: string) { ... }
    
    // Explicitly adds the same behavior as basic config.
    @Json.serializeMethod()
    @Json.deserializeMethod()
    public barInterface (v?: string) { ... }
    
    // This method, with no decorators, will not be serialized.
    public excludedFromJSON () { ... }
}
```
**Note: Any class members without a decorator will not be serialized/deserialized.**

##### Deserialization Notes
- Deserialization does NOT invoke class constructors. Unless, `@Json.Serializable` has been configured with `defaultConstruction` or `Json.Serializer.deserialize()` is passed constructor param values.
- Deserialization DOES invoke setters and methods. This is unavoidable.
