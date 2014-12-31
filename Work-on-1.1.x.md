## Introduction

This page lists the goals of 1.1.x and the current progress on that work.

Since the work is, right now, in its infant stage, expect this page to change often.

## Goals

### Unify the parse runner API

Right now, instantiation of a parse runner is pretty specific. Get rid of these specificities.

### Rework error recovery

For this, there is a need to get rid of the current error recovering parse runner.

### Rework error reporting

For this, ReportingParseRunner needs to be gone. It performs _two more runs_ needlessly.

### No string-based tests anymore

Obvious. But not obvious to do...

### Specialized primite versions of `Var`

Like `BooleanVar`, etc.

## Work in progress

### Get rid of the current error recovery parse runner

Branch `topic/norecovery`. DONE.

### Get rid of `ReportingParseRunner`

Branch `topic/noreporting`.
