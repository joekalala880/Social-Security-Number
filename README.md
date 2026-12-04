# Social-Security-Number

This repo has my SSN validator from fall 2022 (Project 1 in a Java class I took then) in its original form, `SSN1.java`, the version from September 24, 2022. I uploaded it here in January 2025. The [SSN](https://github.com/joekalala880/SSN) repo has the same code as a full NetBeans project, with a longer explanation and test results.

The program opens a window with a text box. You type a Social Security Number, click "Validate SSN", and the answer shows up in the result box. "Reset" clears both boxes.

## What it checks

The number has to look like `###-##-####`, so it must be 11 characters with dashes at positions 3 and 6 and exactly 9 digits. It also rejects numbers that start with 9, a first group of `666` or `000`, and a middle group of `00`. The checks are a chain of `if / else if` statements in `actionPerformed()`, using `substring()`, `indexOf()` and `Character.isDigit()`.

## Running it

You need the ACM Java library (`acm.jar`) for the window (`GraphicsProgram`, `GLabel`). The NetBeans project is in `SSN.zip`. Unzip it, open it in NetBeans, add `acm.jar` under Libraries, and run it. To compile just the file:

```
javac -cp acm.jar SSN1.java
```

(`SSN1.java` starts with `package ssn1;`, so it's easier to run from the NetBeans project.)

## Known problems

When I tested it again in 2026, `123-45-0000` was accepted even though the last group can't be `0000`, because the check compares `-0000` with `0000`. Typing 11 characters with no dashes crashes it with a `StringIndexOutOfBoundsException`, because `substring(0, indexOf("-"))` gets -1. A couple of messages also say "ivalid" instead of "invalid".

`Random.java` is an empty class that I created and never used.
