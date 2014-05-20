## This page is obsolete

The todo list is now in the form of issues; see all issues opened as questions and/or enhancements ([direct link](https://github.com/parboiled1/grappa/issues?labels=planned&state=open))

## First of all...

There is a lot of [[c(h)ore stuff to do]]!

## (nearly) Basic stuff

### More Unicode related rules

Grappa now has the ability to match Unicode code points or code point ranges. Research the possibility of including rules matching code points which are in a given Unicode block.

Note that this would be dependent on what Unicode blocks the JVM supports. See [`Character.UnicodeBlock`](http://docs.oracle.com/javase/8/docs/api/java/lang/Character.UnicodeBlock.html).

### Use Guava's [`TreeTraverser`](http://docs.guava-libraries.googlecode.com/git-history/v17.0/javadoc/com/google/common/collect/TreeTraverser.html)

A lot of static utility methods are just tree walkers; but Guava already has this covered for us, so we might just as well use it. What's more, the code will be cleaner as a result, which is always a bonus.

### Use Guava's [`EventBus`](http://docs.guava-libraries.googlecode.com/git-history/v17.0/javadoc/com/google/common/eventbus/EventBus.html) to help in debugging

Right now, debugging is done using `System.out.println()`; use events instead. You can easily filter nodes etc with an appropriate enough builder, so that fits right in. You can pause etc.

## Advanced stuff

### Eliminate proxies when they are not needed

Example [here](http://users.parboiled.org/CharRange-some-generated-code-looks-bizarre-td4024296.html).

We need to figure out a method visitor to eliminate these dead code paths. This will make for thinner parser.

And also...

### Create caches at construction time, not runtime

From the post above you can see that a `Map` is created _by the rule itself_ if it does not exist:

```java
public class GeneratedParser<V>
{
    private Map<X, Rule> cache$myRule();

    // ...
    Rule myRule(X argument)
    {
        if (cache$myRule == null)
            cache$myRule = new HashMap<X, Rule>();
        // etc
    }
}
```

This is one thing we can very well get rid of by just creating these in the constructor -- and make cache variables `final` while we are at it.

### Get rid of the "action needs to be second rule or more in a sequence"

I am not sure how to approach this one; but it is a very frustrating point, in that it prevents, most of the time, the creation of fluent rule building. I've had the devil's own job creating `join()` for instance.

This requires a deep plunge into bytecode generation to see how all this is done and why this error appears in the first place... Not simple at all.

### An `InputBuffer` over a `Reader`

Yep, there is no such stuff at the moment. Requires waiting for the appropriate number of characters etc; but fortunately [I have prior experience with that](https://github.com/fge/largetext).

### Use [JiteScript](https://github.com/qmx/jitescript) to generate bytecode

Instead of plain ASM, which is hard...

## Very advanced stuff...

### Java 7 and `invokedynamic`

Right now, the generated parser passes through `ProxyMatcher` instances (sometimes recursively so!) to delay rule building; for instance, consider this grammar:

```java
public MyParser<V>
    extends BaseParser<V>
{
    Rule delegating()
    {
        return sequence("hello", delegate());
    }

    Rule delegate()
    {
        return String(" world");
    }
}
```

In this case, when the `delegating` rule byte code is generated, it will first generate a proxy for `delegate`; this proxy will be unwrapped and `delegate` will be replaced with the unwrap only when the time comes.

If I understand indy (`invokedynamic`'s "nickname") correctly, proxies can be replaced with indy.

Great video, with code samples and all: [here](http://www.youtube.com/watch?v=BOOXa06y96A) (by [headius](https://github.com/headius), the author of JRuby)

### Collapse/factorize the rule tree

Basically, if you have:

```java
sequence('a', 'b')
```

this can be collapsed to:

```java
string("ab")
```

Of course, there are actions to think about... But actions are not factorizable.
