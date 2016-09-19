
# Dependency Injection Module

From [Wikipedia](https://en.wikipedia.org/wiki/Dependency_injection)...

> In software engineering, dependency injection is a software design pattern that implements inversion of control for resolving dependencies. A dependency is an object that can be used (a service). An injection is the passing of a dependency to a dependent object (a client) that would use it. The service is made part of the client's state. Passing the service to the client, rather than allowing a client to build or find the service, is the fundamental requirement of the pattern.


## Annotations

Use annotations to:
- Mark a class as an injectable dependency with **@Injectable()**.
- Inject the dependency into contructor parameters with **@Inject(Class)**.

### @Injectable()

Place the **@Injectable()** annotations on the classes you want to register as injectable dependencies.

Note: Injectable classes must implement the **IInjectable** interface.

### @Inject(clazz: any)

Place the **@Inject(Class)** before constructor parameters that will be injected with a singleton of the specified classes.

**Example of Annotations:**
```ts
import { DI } from "jack-of-all-decorators";

@DI.Injectable()
class Foo implements DI.IInjectable {

    public guid = Math.random().toString(36).substr(2);

    public destruct() {
        this.guid = null;
    }
}

@DI.Injectable()
class MyClass implements DI.IInjectable {

    constructor (
        @DI.Inject(Foo) public foo: Foo
    ) {}

    public destruct () {
        this.foo = null;
    }
}
```

## Methods

### Modularize <T> (clazz: any, module = "global"): T

This method will instantiate singletons of an IInjectable and all of its dependencies (and all child dependencies, etc.) at the global or module namespace. Singletons are scoped to their module namespaces. So, in the following example, `myClass1.foo` and `myClass2.foo` are differenct instances of the `MyClass` and `Foo` classes.

```ts
const myClass1 = DI.Modularize(MyClass);
const myClass2 = DI.Modularize(MyClass, "path.of.module.namespace");
```


### Destruct (query = "global", clazz?: any): void

This method will invoke the `destruct()` method on all injectable dependencies in the specified module. Optionally, you can restrict this to a Class in the module.

The `module: string` parameter also accepts wildcards for more robust querying of modules.
- Use `*` to query all "sibling" modules: `"path.of.module.*`
- Use `**` to query all children of a module: `"path.of.**`

```ts
DI.Destruct();                           // To cleanup myClass1
DI.Destruct("path.of.module.namespace"); // To cleanup myClass2
DI.Destruct("**");                       // To cleanup both.
```


### numActive (clazz?: any, query?: string): number

This method will return the number of "active" injections of a singleton dependency by module and, optionally, Class. This module query also support wildcards. _This is mostly useful for debugging._

```ts
const numActive = DI.utils.numActive("path.of.module.namespace", Foo);
```

### numRegistered (clazz?: any, query?: string): number

This method is like `numActive()`, except it will return the number of "registered" injectables of a singleton dependency by module and, optionally, Class. This module query also support wildcards. _This is mostly useful for debugging._

```ts
const numActive = DI.utils.numRegistered("path.of.module.namespace", Foo);
```


## Global vs Defined Module Namespaces

Defined module namespaces are useful if you have portions of your application that need to be created and cleaned-up on-demand.

For example, a web app may have a login module that will load resources on log in and need to do some house-keeping on log out. You could, for example, use `DI.Modularize(UserService, "app.user")` to initialize a logged in User and use `DI.Destruct("app.user")` on logout. Further, the UserService module may have sub-modules that could be destroyed with `DI.Destruct("app.user.**")`.


## Class Instantiation and Destruction

As mentioned already, dependencies are instantiated using `DI.Modularize()` as singletons scoped to the specified module namespace. These dependencies can have their `destruct()` methods invoked by using `DI.Destruct()`.

Another way to cleanup dependencies is by directly invoking the `destruct()` method. Note, however, that the `destruct()` method will not actually be invoked unless the instance is the only "active" instance remaining. This library counts the injected instances of the singletons (counting semaphore), but it is on the developer to reduce this count by invoking `destruct()` when done with the instance.

Whether doing cleanup with the module-wide `DI.Destruct()` or direct invocations of `destruct()` is up to the developer. Choose whichever works best with the particular use case.

### Future Features

It will probably be useful for module "children" to inherit the dependencies of "parents", rather than owning their own singletons. You can expect this feature in the near future.
