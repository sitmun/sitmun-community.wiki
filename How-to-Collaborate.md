# Prerrequisites

* A travis account (https://travis-ci.org/)
* A sonarcloud account (https://sonarcloud.io/)
* Join to the sitmun organization in travis
* Join to the sitmun organization in sonarcloud
* Generate an authentication token in sonarcloud. See: https://about.sonarcloud.io/get-started/
* Add your token in `$HOME/.gradle/gradle.properties` with this line: 
```
systemProp.sonar.login=LONG_CHAR_STRING_THAT_IS_YOUR_SONARCLOUD_TOKEN
```

# Steps
1. Once written your changes rebuild the projects respecting their dependencies: first plugins and then apps. 
1. Test it properly in your local environment.
1. If your changes are susceptible to be share according with the [git workflows guide](https://github.com/sitmun/community/wiki/git-workflows) then do `git commit`.
1. The provided pipeline will run automatically a build in travis. See results in [the travis dashboard](https://travis-ci.org/)
1. In case the build runs properly in travis, then the pipeline will run automatically an analysis in sonarcloud. See results in [the sonarcloud dashboard](https://sonarcloud.io/organizations/sitmun/projects)
