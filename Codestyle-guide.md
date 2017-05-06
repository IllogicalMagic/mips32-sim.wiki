Project codestyle will be described here. Our simple rules are:

## General
+ C++14.
+ Use header guards, not #pragma once.
+ Use CamelCase for long names.
+ No exceptions. There are no exceptions for this rule.

## Indentation
![](https://www.emacswiki.org/pics/static/TabsSpacesBoth.png)

No tabs. Seriously, use spaces. Indent code with 2 spaces.

Function definitions:

    void exampleFunction(SomeArgument x, SomeReference &r, SomePointer *p) {
      .....
    }

Statements:

    if (cond == someValue) {
      .....
    }
    else {
      .....
    }

In expression all operand and operators are separated by space except unaries.

    assert((i < cats.size()) && "Cats index is too large")
    cats[i].setProperties(CatTypes::BritishShorthair, Color::Black);
    cats[i].setAge(howOld);

## Names
### Class or structure
Name starts with Uppercase.

    class Foo {
      .....
    };

### Type synonyms
For typedef of simple types we use small letter and "_t" suffix.

    typedef int bar_t;

For other typedefs rules are the same as for class or structure names.

    typedef Foo &Bar;

### Functions, variables
Name starts with lowercase.

    void longNameFunction();
    extern int globalVariable;

## Other
Leave special commentary after big namespaces or class definitions.

    namespace Example {
    .....
    } // namespace Example
