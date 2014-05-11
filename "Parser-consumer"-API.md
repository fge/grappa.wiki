## Motivation

Right now, if you want to have actual productions out of a parser instance, you have to use either of these three mechanisms:

* the `ValueStack`;
* `Var`s;
* (twisted) `Action`s.

All of these are unfortunately pretty hard to use -- the stack in particular since you have to remind to `push()`, `pop()`, `swap()` etc when appropriate.

This proposal aims at designing a new API to facilitate the consuming of your parser's (rules) productions.

## Summary

The proposal is based around three annotations: `@Consumer`, `@Consumes` and `@ConsumedBy`. Yes, I know that JAX-RS has `@Consumes` but this is not the same one -- and I cannot think of another name at the moment...

The `@Consumer` annotation would be meant to be used on an instance field of the parser class; this instance field is of a class of yours, which would have methods in it annotated with `@Consumes`. The `@ConsumedBy` annotation would be meant to be used by `Rule`s inside your parser.

The idea is that grappa would automatically generate calls to the appropriately annotated method of your `@Consumer` when it sees that a rule is `@ConsumedBy` a method of this consumer which is declared to `@Consumes` the production of the rule.

## Example

Let us say you have this class (note that despite the matching names, there will be **no obligation** that names used in annotations match method/field names etc):

```java
@ParametersAreNonNullByDefault // when there is a match, guaranteed that it will never be null!
public final class MyBuildingClass
{
    private String someValue;

    @Consumes("someValue")
    public void setSomeValue(final String someValue)
    {
        this.someValue = someValue;
    }

    // etc
}
```

Now, you declare your parser like this:

```java
public class MyParser
    extends BaseParser<Object>
{
    // Your consumer!
    @Consumer("myConsumer")
    protected final MyBuildingClass consumer;

    public MyParser(final MyBuildingClass consumer)
    {
        this.consumer = consumer;
    }


    /*
     * There is a ConsumedBy annotation; grappa will therefore generate a call to:
     *
     * consumer.setMyValue(match);
     *
     * where "match" is the result of "someRule"
     */
    @ConsumedBy(consumer = "myConsumer", name = "someValue")
    Rule someRule()
    {
        return sequence(rule1(), rule2());
    }

    // etc etc, rule1() and rule2() defined afterwards
}
```
