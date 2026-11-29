### Callbacks, Function Types, and Type Aliases
*2026-10-10*

A callback is a function that can be passed around as a value so another piece of code can store it and run it later.

This initially felt strange coming from Java because the function itself is effectively being treated like data rather than simply being called where it is defined.

For example:

```ts
type Callback = () => void;
```

`Callback` is a **type alias**. It gives a reusable name to the function type:

```ts
() => void
```

This means:

> A function that takes no arguments and returns no value.

`Callback` is not a variable containing a function. It is the name of a **type**, similar to how a Java interface such as `Runnable` can describe a kind of behavior.

Also, in this context:

```ts
() => void
```

is describing the **type or shape of a function**. It is not an actual arrow-function implementation.

An actual arrow function would contain behavior:

```ts
() =>
{
    console.log("Something changed");
}
```

The type alias can then be used as a type annotation:

```ts
on(eventName: string, callback: Callback)
```

In this example:

- `Callback` is the type alias.
- `callback` is the parameter variable.
- `: Callback` is the **type annotation**.
- The value passed into `callback` is an actual function matching the `Callback` type.

A type annotation tells TypeScript what type a particular variable, parameter, property, or return value is expected to have.

Using the alias means this:

```ts
callback: Callback
```

can be used instead of repeatedly writing:

```ts
callback: () => void
```

A useful Java comparison is `Runnable`:

```java
void on(String eventName, Runnable callback)
```

An actual callback can be stored in a variable:

```ts
const callback: Callback = () =>
{
    console.log("Something changed");
};
```

A similar Java example would be:

```java
Runnable callback = () ->
{
    System.out.println("Something changed");
};
```

Expanded without Java's lambda shorthand, the same idea would look more like:

```java
Runnable callback = new Runnable()
{
    @Override
    public void run()
    {
        System.out.println("Something changed");
    }
};
```

This makes the important distinction clearer: `callback` is a normal variable or parameter, but the **value stored in it is a function**.

The important mental model is that JavaScript and TypeScript functions are values. They can be:

- stored in variables
- passed into methods
- returned from methods
- stored in arrays or objects
- executed later

This also explains a type such as:

```ts
Callback[]
```

which means an array of functions that match the `Callback` type.

For example, the web framework's event system can conceptually store callbacks like this:

```text
"change" -> [callback1, callback2]
"save"   -> [callback3]
```

The TypeScript structure:

```ts
events: { [key: string]: Callback[] } = {};
```

means that each string event name maps to an array of callback functions.

A rough Java equivalent would be:

```java
Map<String, List<Runnable>>
```

The unfamiliar part is not only the callback syntax. The larger concept is getting used to treating **behavior itself — a function — as a value that can be stored, passed around, and executed later**.