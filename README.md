# Social-Security-Number

Java SSN validator with a small GUI. You type an SSN, click "Validate SSN", and it says if the format `###-##-####` is valid. It also rejects numbers starting with 9, a first group of 666 or 000, a middle group of 00, and input that doesn't have 9 digits.

The code is `SSN1.java` (the NetBeans project is also in `SSN.zip`). It needs the ACM Java library (`acm.jar`) for the window. `Random.java` is an empty class I didn't use.

Known issues: `123-45-0000` is accepted, 11 characters with no dashes crashes it, and "invalid" is misspelled in a couple of messages.

Same program as my [SSN](https://github.com/joekalala880/SSN) repo.
