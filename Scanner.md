It's a subprocess to build and define the core to analyze a `file`. which provides an **ASTScanner** and **SourceFile**.

## ASTScanner
This class contains the [AST](https://github.com/fundacionjala/enforce-sonarqube-plugin/wiki/Abstract-Syntax-Tree), **SquidAstVisitors** and respective **Metrics**.

### Implements unit test
To implements unit test first getting a **SourceProject**. to verify the number of scanned files is correct.
``` java
private SourceProject buildProject(AstScanner<Grammar> scanner) {
    return (SourceProject) scanner.getIndex().search(new QueryByType(SourceProject.class)).iterator().next();
}
```

Now it will verify the number of scanned files.
``` java
@Test
public void testTheNumberOfScannedFiles() {
    ...
    scanner.scanFiles(ImmutableList.of(
            new File("src/test/resources/metrics/functions.cls"),
            new File("src/test/resources/metrics/lines.cls")));
    SourceProject project = buildProject(scanner);
    assertThat(project.getInt(ApexMetric.FILES)).isEqualTo(2);
}
```

### How to create a ASTScanner
**ASTScanner** is created from **ASTScanner.Builder**.
``` java
public static AstScanner<Grammar> create(ApexConfiguration config, SquidAstVisitor<Grammar>... visitors) {
    ...
    AstScanner.Builder<Grammar> builder = AstScanner.<Grammar>builder(context).setBaseParser(parser);
}
```
To define **SquidAstVisitors** should create a [SourceCodeBuilderVisitor](https://github.com/fundacionjala/enforce-sonarqube-plugin/wiki/Source-Code-Builder-Visitor) instance. Use **withSquidAstVisitor** method to add the visitor.
``` java
builder.withSquidAstVisitor(sourceCodeBuilderVisitorInstance);
```
**Metrics** are defined by the following methods:
``` java
builder.withMetrics(ApexMetric.values());
builder.setFilesMetric(ApexMetric.FILES);
builder.setCommentAnalyser(new CommentAnalyser() {...});

builder.withSquidAstVisitor(new LinesVisitor<>(ApexMetric.LINES));
builder.withSquidAstVisitor(CounterVisitor.<Grammar>builder();
    .setMetricDef(ApexMetric.STATEMENTS)
    .subscribeTo(TERMINAL_STATEMENT)
    .build());
```
> **withMetrics** defines the metrics that will be used.

> **setFilesMetric** associates the number of files to a specific metric.

> **setCommentAnalyser** analyzes and identifies the commented lines.

> **withSquidAstVisitor** add specific visitor to define metrics such as: _LinesVisitor, LinesOfCodeVisitor, ComplexityVisitor, CommentsVisitor and CounterVisitor_.


## SourceFile
This class contains a numeric value associated with each metric.

### Implements unit test
Creates a **SourceFile** instance from a `file` and verify the associated value of the metric with **getInt** method.
``` java
@Test
public void testTheNumberOfScannedStatements() {
    sourceFile = ApexAstScanner.scanFile(new File("src/test/resources/metrics/statements.cls"));
    assertThat(sourceFile.getInt(ApexMetric.STATEMENTS)).isEqualTo(2);
}
```

### How to get a SourceFile
`AstScanner` and `QueryByType` instances are required to get a **SourceFile**. 
``` java
public static SourceFile scanFile(File file, SquidAstVisitor<Grammar>... visitors) {
    AstScanner<Grammar> scanner = create(new ApexConfiguration(Charsets.UTF_8), visitors);
    scanner.scanFile(file);
    Collection<SourceCode> sources = scanner.getIndex().search(new QueryByType(SourceFile.class));
    if (sources.size() != 1) {
        throw new IllegalStateException(String.format(ONE_SOURCE_FILE, sources.size()));
    }
    return (SourceFile) sources.iterator().next();
}
```