# Overview

The syntax of this language should be easy to read at a glance, reduce the risk of esoteric errors (e.g. RAII errors in C++11), and be concise.


## Functions

Functions will be treated as first class objects and will have a single syntax to define them:

```
fn (a: int, b: float) -> float {
    /* code here. */
    return 3.1415;
}
```

The above snippet defines a function with some code that then returns a floating point number. To give the function a name the following would be appropriate:

```
let foo = fn(a: int, b: int) -> float {
    return 3.1415;
};
```

note the final semi-colon as this is an assign statement.

## Variables

Variables can defined with a simple quick syntax and the type can be committed for automatic determination:
```
let foo = 4;
let bar: float = 42.0;
let func: (int, int) -> float = null;
```

## Scope

A scope is a block of code surrounded by braces. These are used for functions and flow control. Variables are resolved up the stack of scopes and shadowing is allowed.

## Flow control

Conditional if statements are exactly as you would expect, the braces are not optional:

```
if (cond) {
}
```
```
if (cond) {
} else {
}
```
```
if (cond) {
} else if (other) {
} else {
}
```

note that _cond_ must be implicitly convertible to a boolean. 

## Loops

While loops are the simplest:

```
while (cond) {
}
```

For loops are being considered as a range based iteration would be preferred to index interation.
