# SSN Validator

This is a small Java GUI program I made in one of my first programming classes. You type a Social Security Number in the box, click "Validate SSN", and it tells you if the format is valid. "Reset" clears the boxes.

It's one of the first programs I wrote, so the code is simple: one class with a long chain of `if / else if` checks.

## The rules it checks

1. The box can't be empty
2. It has to be 11 characters long (`###-##-####`)
3. It can't start with 9
4. The first group can't be `666` or `000`
5. The middle group can't be `00`
6. The dashes have to be in position 3 and 6
7. There have to be exactly 9 digits

## How to run it

The window is built with the ACM graphics library (`GraphicsProgram`, `GLabel`) plus Swing text fields and buttons, so you need `acm.jar`. In NetBeans, add `acm.jar` under Project Properties > Libraries and run `SSN1.java`. The NetBeans project is also in `SSN.zip`.

## What happens with different inputs

I copied the checking code into a small test so I could try a lot of inputs without clicking. These are the real results:

```text
"123-45-6789"  -> valid
""             -> error no input
"123456789"    -> Wrong length
"923-45-6789"  -> invalid
"666-45-6789"  -> invalid
"000-45-6789"  -> invalid
"123-00-6789"  -> ivalid
"123-45-0000"  -> valid
"12-345-6789"  -> ivalid
"abc-de-fghi"  -> invalid format
"123456789ab"  -> crashes (StringIndexOutOfBoundsException)
```

## Bugs I found

- `123-45-0000` says valid, but the last group can't be `0000`. My check takes the text starting at the last dash, so it compares `-0000` to `0000` and they never match.
- If you type 11 characters with no dashes, the program crashes, because `indexOf("-")` returns -1 and then `substring(0, -1)` fails. The dash check should happen before the other checks.
- Some messages are misspelled ("ivalid").
- There's a second length check near the end ("missing work") that can never run, because the length was already checked at the start.

## What I learned

- How to make a window with labels, text boxes and buttons, and react to a click with `actionPerformed()`
- Working with strings: `length()`, `substring()`, `indexOf()`, `lastIndexOf()` and `Character.isDigit()`
- The order of the checks matters. One check in the wrong place can crash the whole program.
- Testing with bad input, not just good input, is how you find these problems

## Credits

Written by me, Joel Kalala. The ACM Java library is from the ACM Java Task Force.

Note: `Random.java` in this repo is an empty class that I didn't end up using. The same program is also in my [SSN](https://github.com/joekalala880/SSN) repo.
