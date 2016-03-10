The rules represent nonterminal nodes or recursion expressions.

## Implements custom rules
To create custom rules is necessary to implement **GrammarRuleKey** interface.
``` java
public enum ApexGrammarRuleKey implements GrammarRuleKey {

    ARGUMENTS,
    ANNOTATION,
    APEX_GRAMMAR,
    ASSIGN_VARIABLE_INITILIZER,
    BODY_IDENTIFIER,
    BRACKETS,
    INVOKE_EXPRESSION,
    CASTING_EXPRESSION,
    CREATING_EXPRESSION,
    DML_STATEMENT,
    EQUAL,
    FIELD_DECLARATION,
    FOR_STATEMENT,
    CLASS_DECLARATION,
    ...
}
```

## Current rules of Apex
In this section you will find the [current rules Apex](http://fundacionjala.github.io/enforce-sonarqube-plugin/).