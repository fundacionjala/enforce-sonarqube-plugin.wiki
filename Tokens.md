The tokens represent terminal nodes. To create custom tokens is necessary to implement **TokenType** interface.

## Apex tokens
They are grouped as follows:

* _Keyword of Apex language._
``` java
public enum ApexKeyword implements TokenType {

    /**
     * RESERVED WORDS AND LITERALS.
     */
    ABSTRACT("abstract"),
    ANOTATION("anotation"),
    BOOLEAN("boolean"),
    BYTE("byte"),
    CATCH("catch"),
    CHAR("char"),
    CLASS("class"),
    DELETE("delete"),
    DOUBLE("double"),
    ELSE("else"),
    EXTENDS("extends"),
    ...
}
```

* _All Apex punctuators._
``` java
public enum ApexPunctuator implements TokenType {

    /**
     * SEPARATORS.
     */
    LPAREN("("),
    RPAREN(")"),
    LBRACE("{"),
    RBRACE("}"),
    ...

    /**
     * OPERATORS.
     */
    ASSIGN("="),
    DIV("/"),
    UNDERSCORE("_"),
    MINUS("-"),
    ...
}
```
* _And the Apex own token type._
``` java
public enum ApexTokenType implements TokenType {

    NEW_LINE,
    STRING,
    NUMERIC,
    ...
}
```