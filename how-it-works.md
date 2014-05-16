## Introduction

I am still discovering things as I write this document; this relates my experience so far with what happens and when, and it is by no means an exhaustive explanation.

Still, it may help, so read on...

## Creating a parser

When you write a parser, you basically write a set of `Rule`s, as in:

```java
public class MyParser
{
    Rule rule1()
    {
        return ch('x');
    }

    Rule rule2()
    {
        return sequence('x', "y");
    }
}
```

So, first things first... How do you create a parser?

Like this:

```java
final MyParser parser = Parboiled.createParser(MyParser.class);
```

This single line of code does quite a lot; and this "quite a lot" includes some black magic too.

Before we delve into this black magic, let us filter out what is not black magic. Starting with:

### Why can you insert string literals, char literals etc in certain rules but not others?

This is because some methods producing rules (`sequence()` is one of them, but so is, for instance, `firstOf()`) accept `Object`s as argument; these arguments will, in turn, call the [`.toRule()`](http://parboiled1.github.io/grappa/api/org/parboiled/BaseParser.html#toRule(java.lang.Object)) or [`.toRules()`](http://parboiled1.github.io/grappa/api/org/parboiled/BaseParser.html#toRules(java.lang.Object...)) methods. Both of these method will yield the appropriate matchers depending on the real type of the objects.

### So, for booleans, how does this work? How come I can write `sequence("x", 3 >= 3)`?

Here again it is the `toRule{,s}` method which help. However, for expressions/methods/etc returning booleans there is a further treatment at parser build time; basically, all boolean expressions in your rules will be turned into [`Action`](http://parboiled1.github.io/grappa/api/org/parboiled/Action.html)s.

This particular part of the process is part of the black magic mentioned earlier. So, now, let us delve into that...

### OK, so, what does `Parboiled.createParser()` really do?

What this method does is create a _subclass of your parser class_; for instance, if your parser class has a fully qualified name of `com.mycompany.xx.MyParser`, this method will create a class named `com.mycompany.xx.MyParser$$parboiled`. **Note that this means your parser class cannot be `final`**.

The process by which this class is created is very, very low level: it consists, in its entirety, of **bytecode inspections and transformations**. 

Yes, your eyes didn't deceive you. Now, how is this all done? Well, parboiled wouldn't let you know! However, [Grappa does](http://parboiled1.github.io/grappa/api/org/parboiled/transform/process/package-summary.html)...

Not that it explains much, does it? ;) At this moment, the only relevant advice is to "Use The Source, Luke(tm)", and this also applies to yours truly.

But the fact is: it Just Works(tm). So, let us continue on with...

## Running a parser on an input text