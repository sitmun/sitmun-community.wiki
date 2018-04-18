Prerrequisites:
* A travis account (https://travis-ci.org/)
* Join the sitmun organization in travis
* A sonarclud account (https://sonarcloud.io/)
* Join the sitmun organization in sonarcloud
* Generate an authentication token in sonarcloud. See: https://about.sonarcloud.io/get-started/
* Add your token in $HOME/.gradle/gradle.properties with this line: systemProp.sonar.login=LONG_CHAR_STRING_THAT_IS_YOUR_SONARCLOUD_TOKEN

1. Once written your changes rebuild the projects respecting their dependencies: firstly plugins and then apps. Test it properly in your local environment.

2. If your changes are susceptible to be share -according with the GIT workflows guide (https://github.com/sitmun/community/wiki/git-workflows)- then do git commit.

3. Then, the provided pipeline will run automacatically a build in travis. See results in travis dashboard (https://travis-ci.org/)

4. In case the build runs properly in travis, then the provided pipeline will run automacatically an analisys in sonarcloud. See results in sonarcloud dashboard (https://sonarcloud.io/organizations/sitmun/projects)
