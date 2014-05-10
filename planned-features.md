## First of all...

There is a lot of [[c(h)ore stuff to do]]!

## (nearly) Basic stuff

### More base rules (DONE)

Right now there are no such basic rules as `digit()`, `asciiLetters()` or `ws()` (for whitespace) defined! This is rather painful since it means you have to write them all each time.

The plan is to add all rules defined by [section 1, appendix B of RFC 5234](https://tools.ietf.org/html/rfc5234#appendix-B.1), since they are very, very widely used (among others in other RFCs). **Implemented**.

And also a `join()` rule (**implemented**):

```java
join(rule()).using(joiningRule()).times(3);
join(rule()).using(joiningRule()).min(3);
join(rule()).using(joiningRule()).times(4, 9);
// etc
```

### More Unicode related rules

Grappa now has the ability to match Unicode code points or code point ranges. Research the possibility of including rules matching code points which are in a given Unicode block.

Note that this would be dependent on what Unicode blocks the JVM supports. See [`Character.UnicodeBlock`](http://docs.oracle.com/javase/8/docs/api/java/lang/Character.UnicodeBlock.html).

### Using a Bloom filter for multiple string matching

The current implementation of the dedicated `FirstOfStringMatcher` is quite unfathomable. Modifying this code would be too long.

There is however a very nice, alternative solution: using Guava's [`BloomFilter`](http://docs.guava-libraries.googlecode.com/git-history/v17.0/javadoc/com/google/common/hash/BloomFilter.html). A Bloom filter is very, very fast at what it does -- telling whether an input is definitely not in the set or might be in the set.

The default probability of a false positive is 3% however; that's quite low. Maybe make that 10, 15%? Will have to be tested.

## Advanced stuff

### "Fluent" rule building; easier to consume values

I have attempted it but have failed so far. It would be nice to be able to do stuff like this:

```java
Rule myRule()
{
    return store(some(), rules(), here()).into(someConsumer);
}
```

But all my attempts so far have failed at sharing the context appropriately...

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
