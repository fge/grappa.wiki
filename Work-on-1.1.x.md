## Introduction

This page lists the goals of 1.1.x and the current progress on that work.

Since the work is, right now, in its infant stage, expect this page to change often.

## Goals

### Null not allowed in Vars, or ValueStack

Obvious.

### Complete rework of parsing even reports

The fact that three different ParseRunner classes exist, and that one of them does not even collect errors, is a royal pain. It makes the code messy and the API usage far from being obvious.

Rework all that part.
