## IDENTIFIERS 
- A name in java program is called an identifier, which can be used for identification purpose.
- It can be method name, variable name, class name or label name.
#### RULES FOR DEFINING JAVA IDENTIFIERS
1. An identifier can be a combination of letters, digits, underscores and dollar signs.
2. Identifiers cannot begin with a digit. 
3. Java language is case sensitive, so uppercase and lowercase letters are treated as different characters.
4. There is no length limit for identifiers, but it is recommended to keep them reasonably short and meaningful.
5. Identifiers cannot be the same as Java reserved keywords (e.g., `class`, `public`, `if`, etc.).
6. All predefined java classnames and interface names are used as identifiers, but it is not recommended to use them as identifiers. It reduces the readability of the program and can lead to confusion.
#### RESERVED WORDS IN JAVA
- Reserved words are the words that have a predefined meaning in Java and cannot be used as identifiers.
- All reserved words are in lowercase letters.
- In java, we have only new keyword, no delete keyowrd, because java has automatic memory management and garbage collection, so we don't need to manually delete objects from memory. The garbage collector will automatically free up memory that is no longer being used by the program.
- The following are new keywords in Java: strictfp, assert, var, yield, record, sealed, non-sealed, and permits.

![alt text](image.png)

NOTE : Goto and Const are unused reserved words in Java, and if we try to use them as identifiers, we will get a compile-time error.