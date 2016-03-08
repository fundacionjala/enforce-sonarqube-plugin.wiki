Generates a list of [tokens](https://github.com/fundacionjala/enforce-sonarqube-plugin/wiki/Tokens) from a file.
## Implement unit test
To implement lexer analysis test first getting the result tokens by a String or File. Then analyze whether tokens contains the specific token with **LexerMatchers.hasToken** method.

``` java
import static com.sonar.sslr.test.lexer.LexerMatchers.hasToken;
import static org.hamcrest.Matchers.not;
...
    @Test
    public void testVerifiesTokensOfTheHeadOfAClass() {
        Lexer lexer = ApexLexer.create(new ApexConfiguration(Charsets.UTF_8));
        List<Token> tokens = lexer.lex("public class Book { }");
        assertThat(tokens, hasToken("public", ApexKeyword.PUBLIC));
        assertThat(tokens, hasToken("class", ApexKeyword.CLASS));
        assertThat(tokens, hasToken("Book", GenericTokenType.IDENTIFIER));
        assertThat(tokens, hasToken("{", ApexPunctuator.LBRACE));
        assertThat(tokens, hasToken("}", ApexPunctuator.RBRACE));
        assertThat(tokens, not(hasToken("extends", ApexKeyword.EXTENDS)));
        assertThat(tokens, not(hasToken("implements", ApexKeyword.IMPLEMENTS)));
    }
```
## How to define a lexer
To create a lexer is necessary a **Lexer.Build** instance and define its channels.
``` java
private static final String KEYWORD = "(_{0,2}[a-zA-Z][a-zA-Z0-9]*)+";
private static final String STRING_PATTERN = "'([^'\\\\]*+(\\\\[\\s\\S])?+)*+'";
private static final String NUMERIC_PATTERN = "(0|[1-9]\\d*)";
private static final String BLACK_HOLE = "[ \t\r\n]+";

public static Lexer create(ApexConfiguration config) {
    return Lexer.builder()
            ...
            .withChannel(regexp(ApexTokenType.NUMERIC, NUMERIC_PATTERN))
            .withChannel(regexp(ApexTokenType.STRING, STRING_PATTERN))
            .withChannel(new IdentifierAndKeywordChannel(KEYWORD, Boolean.TRUE, ApexKeyword.values()))
            .withChannel(new PunctuatorChannel(ApexPunctuator.values()))
            .withChannel(new BlackHoleChannel(BLACK_HOLE))
            .build();
}
```
_**IdentifierAndKeywordChannel:**_ Defines keywords list and tokens are considered identifiers by a regular pattern.

_**PunctuatorChannel:**_ Defines punctuators list.

_**BlackHoleChannel:**_ Defines the characters that are not considered tokens such as: tabs, spaces and line breaks.

_**RegexpChannelBuilder.regexp**_ Defines an association between a token and a regular pattern.