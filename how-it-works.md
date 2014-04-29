## WORK IN PROGRESS

I am still discovering the code...

## Creating a parser

When you write a parser, in order to use it, you _must_ go through `Parboiled.createParser()` to create a new parser; what this method will do is copy this class' bytecode, modify it and return a new instance.

You then submit this new class to a `ParseRunner` by calling the rule you want to test on it. Therefore you need to do:

    // For some V...
    final MyParserClass<V> parser = Parboiled.createParser(MyParserClass.class);
    // BasicParseRunner is one of the existing runners; there are others
    final ParseRunner<V> runner = new BasicParseRunner<V>(parser.myRule());

You then use your runner to `.run()` your parser on the given input, which will then give a `ParsingResult`:

    final ParsingResult<V> result = runner.run(someInput);

The possible inputs are `CharSequence`s (not in parboiled), `char` arrays and `String`s (note that since `String` implements `CharSequence`, the method to run a parser on a string is deprecated; it will be removed in 1.1). More will be added in the future.

Note that grappa can use a parser on large text files by using [largetext](https://github.com/fge/largetext).