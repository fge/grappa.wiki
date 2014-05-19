## Introduction

Being able to parse very complex inputs is fine, but if you parse such inputs in the first place, it is not only to ensure their validity! You also want to extract results from it.

And grappa makes this very easy; not only are raw parsing results directly available, but helper classes and mechanisms allow you to build Java objects directly out of those results, in pure Java.

This page will start with the basics: the parsing context. It will then explain how grappa can help you getting values out of the parser into real Java objects.

## The parsing context

### What is it

The context is what your parser instance, and therefore your rules will see at runtime; this context consists of three elements:

* the input text, plus the current offset in the text etc;
* information about the last match;
* and, finally, the value stack.

Note that the value stack has a type parameter. And this type parameter is also the one of your parser class. Therefore you are limited as to what you can store into/retrieve from the stack. 

The stack has all classical operations available on a stack, except that the pure manipulation operations all return boolean `true`; therefore, you can do that in a rule:

```java
Rule stackOp()
{
    return sequence("xx", swap(3));
}
```

From the context itself you can extract:

* the text matched by the immediately preceding rule, and the index range of this match;
* the current character of the input text; the current index;
* etc etc.

In short, this is the "assembly or parser productions".
