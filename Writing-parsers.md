## Introduction

This page is meant as a quick guide to help you write parsers. It is by no means a complete guide, but it will guide you through the basics of it.

## Brief anatomy of a parser

There are three elements to a parser:

* the parser class itself;
* the rule methods (or rules; however, "rule methods" is more appropriate, see below);
* the context.

### The parser class

This is the class (or classes; more on this later) you create. It must extend either `BaseParser` or (recommended) `EventBusParser`. The difference between those is that the latter provides an event bus to dispatch parsing events to external classes.

A parser class is first and foremost a Java class; therefore, like any other class, it can have different constructors, instance variables, static variables, inner classes (static or not), etc etc. Typically:

```java
// See below for the type parameter
public class MyParser
    extends EventBusParser<Object>
{
    // Constructors, methods, instance variables, rule methods etc
}
```

### The rule methods

A rule method is a method in your parser class returning a `Rule`. `EventBusParser` and `BaseParser` both provide a set of builtin rule methods which you will use for building your own rules (for instance, `digit()` to match an ASCII digit, `unicodeRange()` to match a range of Unicode code points etc).

**Note that you are not limited to rule methods in your parser class**. However, if your method returns a `Rule` then it becomes a rule method.

Note that some rules accepting more than one argument can contain boolean expressions; such expressions however must not appear as the first argument. For instance:

```java
Rule withBooleanTest()
{
    return sequence(oneOrMore(alpha()), match().length() <= 10);
}
```

### The context

The context is what your parser will see at runtime; this context consists of three elements:

* the input text, plus the current offset in the text etc;
* information about the last match;
* and, finally, the value stack.

And this value stack has a type parameter. And this type parameter is also the one of your parser class. Therefore you are limited as to what you can store into/retrieve from the stack. However, this means you can do stuff like this as well:

```java
// Base parser...
public abstract BaseValueParser<T extends MyBaseClass>
    extends EventBusParser<T>
// Parser for one implementation...
public class ConcreteValueParser
    extends BaseValueParser<ConcreteClass>
// etc
```

## Design condiserations

### You have limitations to modifiers and visibility

The rules are the following:

* your parser classes cannot be `final`; inner parser classes cannot be `private`;
* your rule methods cannot be `private` or `final`;
* methods you wish to use as boolean expressions in rules cannot be `private` (but they _can_ be `final`);
* instance variables you wish to use in rules cannot be `private` (but they _can_ be `final`).

The reason is that when you create a parser, what you obtain is a _subclass_ of your original parser. See [[here|how it works]] for more details.

### Keep your parsers small

Parsers are Java classes; you can inherit them, and even use other parsers in parsers. Do not hesitate to split!

This works fine, for instance:

```java
public class OuterParser
    extends EventBusParser<Object>
{
    protected final InnerParser inner
        = Parboiled.createParser(InnerParser.class);

    Rule myRule()
    {
        return sequence("foo", parser.someRule());
    }
}
```

Basically, don't write a 100.000 lines grammar; there's no point! If you have a whole programming language to parse, for instance, you can make one parser for a variable, another for literal values etc etc, and use them in one "main" parser.

### Rule methods are Java methods

Here again, do not hesitate; methods can take arguments, they can have variables, etc etc; this, for instance, while contrieved, works fine:

```java
Rule myRule(final int i)
{
    final int j = System.currentTimeMillis() % 30;
    return nTimes(i + j, digit());
}
```

Also, if you remember, you can use boolean expressions in some rules; the evaluation of a method which returns a boolean is an expression as well, so this works too:

```java
Rule mustBeAnInt()
{
    return sequence(sequence(optional('-'), oneOrMore(digit())), isInt(match()));
}

protected final boolean isInt(final String match)
{
    try {
        Integer.parseInt(match);
        return true;
    } catch (NumberFormatException ignored) {
        return false;
    }
}
```