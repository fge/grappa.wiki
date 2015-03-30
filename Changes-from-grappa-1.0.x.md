## Quick summary...

This, I believe, says a lot:

```
$ git diff --shortstat -C -M v1.0.x..
 383 files changed, 8449 insertions(+), 27901 deletions(-)
```

Yes, that's right. Nearly 20,000 lines of code removed!

## Core changes

### `groupId` change

The (maven) `groupId` is now `com.github.fge`; the name is still `grappa`.

### Java 7 required; Java 7 bytecode emitted

Grappa 1.0.x required Java 6 and emitted Java 6 bytecode for parsers; 2.0.x requires Java 7 and emits Java 7 bytecode.

## API changes

### Premilinary note...

Not stabilized yet! But it is for the most part.

### Namespace

The whole project has seen a complete overhaul of its namespace; what was under
`org.parboiled` is now under `com.github.fge.grappa`, and subpackages have
changed too.

### Parser creation

Before:

```java
Parboiled.createParser(MyParser.class);
```

Now:

```java
Grappa.createParser(MyParser.class);
```


## Parsers

### Basics

The `BaseParser` is still there; the `EventBusParser` has been renamed to
`ListeningParser`.

### Rules

All rules which appeared in grappa 1.0.x are there; `UpperCaseNamed`
rules have been **removed**.

### Annotations

The following annotations have been **removed** from parser classes/rules:

* `@BuildParseTree` (obsoleted by the new parsing runner);
* `@MemoMismatches` (no real use);
* `@SuppressNode`, `@SuppressSubNodes`, `@SkipNode` (obsoleted by the new parsing runner).

## Parse runners

### Basics

All other parse runners other than the `ListeningParseRunner` have disappeared.
the latter is a rename of `EventBusParseRunner`.

This new listener obsoletes all other previously existing `ParseRunner`s; those can be easily implemented by writing listeners instead.

Except for error recovery, see below.

### Tracer

The tracer is included. Its name is still `TracingListener`.

### No more error recovery

It had only limited value in real life, and complicated the code way too much.
