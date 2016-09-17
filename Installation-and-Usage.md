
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
