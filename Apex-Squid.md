The apex-squid module represents the entire process of perform a static code analysis.
![Squid diagram](https://github.com/fundacionjala/enforce-sonarqube-plugin/blob/gh-pages/img/squid.png)

As seen in that image apex-squid has three subprocess.

1. [Scanner.](https://github.com/fundacionjala/enforce-sonarqube-plugin/wiki/Scanner) Builds and defines the core to analyze a `file`.
1. [Lexical analysis.](https://github.com/fundacionjala/enforce-sonarqube-plugin/wiki/Lexical-Analysis) Generates a `list of tokens` from a file
1. [Parsing expression grammar.](https://github.com/fundacionjala/enforce-sonarqube-plugin/wiki/Parsing-Expression-Grammar) Generates an `AST` from a list of tokens.

