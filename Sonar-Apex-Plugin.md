Represents to implementation of sonarqube plugin for Apex language as:

## SonarPlugin
It's an entry-point to declare the list of [extension point](http://javadocs.sonarsource.org/latest/apidocs/org/sonar/api/class-use/ExtensionPoint.html) to be used.
``` java
public class ApexPlugin extends SonarPlugin {

    @Override
    public List getExtensions() {
        return ImmutableList.of(
                Apex.class,
                ApexCpdMapping.class,
                ApexSquidSensor.class,
                ...
    }
}
```

## AbstractLanguage
It allows to define the key, name and type of extension of Apex language.
``` java
public class Apex extends AbstractLanguage {

    public Apex(Settings settings) {
        super(KEY, NAME);
        this.settings = settings;
    }

    @Override
    public String[] getFileSuffixes() {
        String[] suffixes = filterEmptyStrings(settings.getStringArray(FILE_SUFFIXES_KEY));
        return suffixes.length == 0 ? DEFAULT_FILE_SUFFIXES : suffixes;
    }
}
```

## Sensor
It's responsible of the parses a flat file, connect to a web server and save rule measures on the whole tree of resources. Must be defined the methods:
* **shouldExecuteOnProject** to verify if can execute in the determinate project.
* **analyse** to create an [AstScanner](https://github.com/fundacionjala/enforce-sonarqube-plugin/wiki/Scanner#astscanner) and save measures.
``` java
public class ApexSquidSensor implements Sensor {
    @Override
    public boolean shouldExecuteOnProject(Project project) {
        return fileSystem.hasFiles(filePredicate);
    }

    @Override
    public void analyse(Project project, SensorContext context) {
        scanner = ApexAstScanner.create(createConfiguration(), visitors);
        scanner.scanFiles(Lists.newArrayList(fileSystem.files(filePredicate)));
        ...
        context.saveMeasure(sonarFile, CoreMetrics.FILES, squidFile.getDouble(ApexMetric.FILES));
        context.saveMeasure(sonarFile, CoreMetrics.LINES, squidFile.getDouble(ApexMetric.LINES));
        ...
    }
```

## RulesDefinition
It creates a new repository and loads the [checks](https://github.com/fundacionjala/enforce-sonarqube-plugin/wiki/Apex-Checks) for the Apex language by the **define** method.
``` java
public class ApexRulesDefinition implements RulesDefinition {

    @Override
    public void define(Context context) {
        NewRepository repository = context
                .createRepository(CheckList.REPOSITORY_KEY, Apex.KEY)
                .setName(CheckList.REPOSITORY_NAME);

        AnnotationBasedRulesDefinition.load(repository, Apex.KEY, CheckList.getChecks());
        repository.done();
    }
}
```

## ProfileDefinition
It defines a profile which is automatically registered during sonar startup.
``` java
public class ApexProfile extends ProfileDefinition {

    @Override
    public RulesProfile createProfile(ValidationMessages validation) {
        ...
        RulesProfile rules = annotationBasedProfileBuilder.build(
                CheckList.REPOSITORY_KEY,
                CheckList.SONAR_WAY_PROFILE,
                Apex.KEY,
                CheckList.getChecks(),
                validation);
        return rules;
    }
}
```

For more information about how to implement a sonarqube plugin see: [Coding a plugin](http://docs.sonarqube.org/display/DEV/Coding+a+Plugin).