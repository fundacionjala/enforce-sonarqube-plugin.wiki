# Apex Checks
## Introduction
The apex-checks module represent the rules which are executed on source code and which generate issues in the sonarqube platform as seen in this picture.
![Apex rules](https://github.com/fundacionjala/enforce-sonarqube-plugin/blob/gh-pages/img/apex-rules.png)

Each rule has a number of details that help the user to resolve the error, for example:


## How to create a custom rule
To create a custom rule is necessary extends a class of **SquidCheck<Grammar>**, define its annotations and create a html description page.

> **@Rule** Specifies the rule data such as: key, priority, name, description and tags.

> **@SqaleSubCharacteristic** Specifies the type of characteristic that Squale method used.

> **@SqaleConstantRemediation** Specifies the solution's time of the error.

> **@ActivatedByDefault** Specifies if the rules is activated when running sonarqube.