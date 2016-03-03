# Introduction
It's the result of running the lexical and semantic analysis. The [grammar rules](https://github.com/fundacionjala/enforce-sonarqube-plugin/wiki/Grammar-Rules) represents a non-terminal node and the [tokens](https://github.com/fundacionjala/enforce-sonarqube-plugin/wiki/Tokens) represents a terminal node.
See the following example:
``` java
public class Book {
}
```
Generates the following expression tree:

![AST Node](https://github.com/fundacionjala/enforce-sonarqube-plugin/blob/gh-pages/img/ast.png)

Note that each node has the value of the first child node.