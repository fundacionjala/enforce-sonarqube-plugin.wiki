It's a subprocess to describe a formal language in terms of a set of [rules](https://github.com/fundacionjala/enforce-sonarqube-plugin/wiki/Rules) for recognizing strings in Apex language which provides an [AST](https://github.com/fundacionjala/enforce-sonarqube-plugin/wiki/Abstract-Syntax-Tree).

## Implements unit test
To implements a unit test is necessary a `Parser` instance and define its **setRootRule** method.
``` java
public class ApexRuleTest {

    protected Parser<Grammar> parser = ApexParser.create(new ApexConfiguration(Charsets.UTF_8));

    protected void setRootRule(GrammarRuleKey ruleKey) {
        parser.setRootRule(parser.getGrammar().rule(ruleKey));
    }
}
```
Now it will verify a rule with **matches** and **notMatches** methods.
``` java
public class ApexGrammarConstructorDeclaratorTest extends ApexRuleTest {

    @Test
    public void testConstructorWithAnnotation() {
        assertThat(parser)
                .matches("@ReadOnly public Book(int id){}")
                .notMatches("@Rasjkads@Retionpublicint1MyMethod(intmyParameter,intmyParameter2)");
    }
    ...
}
```

## How to define Apex rules
The Apex's rules and root rule are defined with the **LexerfulGrammarBuilder** instance.
``` java
public class ApexGrammar {

    public static Grammar create() {
        LexerfulGrammarBuilder grammarBuilder = LexerfulGrammarBuilder.create();
        ...
        grammarBuilder.rule(APEX_GRAMMAR).is(TYPE_DECLARATION);
        grammarBuilder.setRootRule(APEX_GRAMMAR);
        return grammarBuilder.build();
}
```
## Current rules of Apex
In this section you will find the [current rules Apex](http://fundacionjala.github.io/enforce-sonarqube-plugin/).
  
## Sintax
To understand a parsing expression grammar It'll recapitulate the following concepts.

* **Terminal node** It's an atomic expression represented by a [token](https://github.com/fundacionjala/enforce-sonarqube-plugin/wiki/Tokens).
* **Nonterminal node** It's a recursive expression represented by a [rule](https://github.com/fundacionjala/enforce-sonarqube-plugin/wiki/Rules).

For example consider the expressions.
```
RULE <- TOKEN
NEW_RULE <- NEW_TOKEN RULE
```

It's represented as follows:
``` java
grammarBuilder.rule(RULE).is(TOKEN)
grammarBuilder.rule(NEW_RULE).is(NEW_TOKEN, RULE)
```

The following comparative table shows how to express grammar formal with **LexerfulGrammarBuilder**.

| Operation | Grammar formal | LexerfulGrammarBuilder |
| ----------| :------------: | :--------------------: |
| sequence | e1 e2 | is(...) |
| choice | e1/e2 | firstOf(...) |
| zero-or-more |  e* | zeroOrMore(...) |
| one-or-more | e+ | oneOrMore(...) |
| optional | e? | optional(...) |
| and-predicate | &e | next(...) |
| not-predicate | !e | nextNot(...) |

For example consider the expression `new Book()` that matches with rule:

**CREATING_EXPRESSION** <- "new" **CLASS_NAME** "(" **( IDENTIFIER (** "," **IDENTIFIER )\* )?** ")"

It's equivalent to:
``` java
grammarBuilder.rule(CREATING_EXPRESSION).is(
                NEW,
                CLASS_NAME,
                LPAREN,
                grammarBuilder.optional(
                        IDENTIFIER,
                        grammarBuilder.zeroOrMore(
                                COMMA,
                                IDENTIFIER)),
                RPAREN
        );
```