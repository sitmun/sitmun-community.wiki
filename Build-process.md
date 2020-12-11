# Overview
The following figure shows a schematic view of the build infrastructure and its main components:

![](https://www.plantuml.com/plantuml/svg/RPF1JiCm38RlUGgh3r3U04qCQGm9X83RnC5TlJOiJRB4wJJGtfqqxMWxBHVB___5YTrquHaTXqO9mP8LmKEGgeIrtZaapoviEJWIVY-rHOSDAAc9JvR0EAwD4CBHbb5NSMlsI2qfOyd1qZGsCBaCVWN4DO5M3iiObqRlP1KSiZGw0_HG9MCRzM5JjpOzVlmQYUDeljec6Tes4x7gjMgKdh7597wte_XXDBf3A2Wv_Z0wBzYIJchJysUnMKdkxo1PdETjH-if5BTQJGQyapLUid6IV3RKg4DnWuuglE5sZzM5hEtrQPyEM-cNw-HpIcP-QckfJ2WJuRiqLX33y23FxzEyPdarI-CifcaSmZIDC-pAIORSoQhcA6KsA0LtO8EliqjxVO2yD4VTCKLyMGpTnxxSke-fQ8OQrUc7oWJqbvuyYFyYDx2Rd0s5ahwE89iiZN4uxCh95Usw3Y81iQi5wJB-37y0)

# Repositories and packages
The three libraries that can be imported by different applications are published in the [GitHub packages registry](https://github.com/features/packages): [**org.sitmun.plugin.core** package](https://github.com/sitmun/sitmun-backend-core/packages/103504), developed in [this repository](https://github.com/sitmun/sitmun-backend-core), [**@sitmun/frontend-core** package](https://github.com/sitmun/sitmun-frontend-core/packages/105106), developed in [this repository](https://github.com/sitmun/sitmun-frontend-core) and [**@sitmun/frontend-gui** package](https://github.com/sitmun/sitmun-frontend-gui/packages/105517), developed in [this repository](https://github.com/sitmun/sitmun-frontend-gui). Github packages only supports scoped packages in their npm registry. SITMUN npm packages must be scoped as `@sitmun`. Even if you are only importing those packages in an application, you still need a GitHub personal access token, created for your GitHub user and with at least the `read:packages` scope besides read permission on the corresponding GitHub repository.


Every SITMUN repository which library/application publishes, or imports, npm packages from/on the Github registry includes a `.npmrc` file with its URL, `registry=https://npm.pkg.github.com/sitmun`, to make it more difficult to accidentally publish on a different package registry. The `package.json` of those libraries that intend to published to this registry must include a line such as `"repository": "git://github.com/sitmun/REPOSITORY_NAME.git"`. The packages must be public in order to be publishable (e.g., you can add `"private" : "false"` to packages.json). Be careful **because `npm install` will now try to fetch everything from that registry**, so when you want to fetch packages from the public npm registry, you will have to write, for instance, `npm install --registry=https://registry.npmjs.org`.

Applications have their own repositories in the [SITMUN organization](https://github.com/sitmun/) but, of course, they are not published as packages in the registry.

# Build scripts
Currently every plugin/library/application includes in its repository a `/build-scripts` folder with the Bash shell scripts used to build and deploy them. These shell scripts use Gradle tasks, defined in the build.gradle and gradle.properties files in the repositories, and some shell basic commands. In turn, those Gradle tasks use npm and ng (Angular) commands when necessary.

The scripts are used by the Travis CI build process (you can look for the `.travis.yml` file in each repository for the details). You can also use them from a Bash shell to build the project on your computer. Or you can look at the Gradle tasks used in those Bash scripts, the scripts are quite simple, and configure your IDE or environment to use the same tasks (this is probably the best way to get a general understanding of the build process). You can also call manually those Gradle tasks from the command line. You can also use the npm or ng commands directly instead of through the corresponding Gradle tasks, if you know what you are doing.

The scripts require a number of values that are different for each developer / build environment, and other values which are secrets that can't be shared in the repositories. Those values must be in environment variables. Depending on the repository and your needs your environment will need to have defined:

- TRAVIS_BUILD_DIR: Make sure that this points to the root directory of the repository, where the file `.travis.yml` exists. In Travis this is automatically setup for ever build.
- JAVA_HOME: Make sure it points to a proper installation of the required version of Java.
- USERNAME: Your GitHub user. Required to access to the packages in the GitHub registry, and to publish packages there, with the proper access token (see next point).
- GITHUB_API_KEY: A GitHub personal access token, created for USERNAME and [with, at least, the required scopes](https://help.github.com/en/github/managing-packages-with-github-packages/about-github-packages). These scopes are, in a nutshell, `read:packages` to download and install packages from GitHub packages and `write:packages` to upload and publish. Your GitHub user needs also read permissions on the repository to download packages, and write permission to publish them.
- SONAR_TOKEN: A SonarCloud authentication token is required for the sonarqube Gradle task to work on your computer. You can have it added to your local gradle.properties (`$HOME/.gradle/gradle.properties`) as `systemProp.sonar.login=YOUR_TOKEN` instead of using this environment variable.

Generally speaking, the build-scripts are:
- `script.sh`: main build process. Install dependencies, compile, pass tests. It runs in the `script:` stage of Travis CI.
- `after_success.sh`: It runs the static code analyzer. This goes in the `after_sucess` stage of Travis CI.
- `deploy_docs.sh`: It builds the code documentation from the proper code comments and publishes it to <https://sitmun.github.io/>. This also goes in the `after_sucess` stage of Travis CI.
- `deploy.sh`: It publishes the package to the proper Github packages registry. Only used in the libraries that are actually published as packages. It runs in the `deploy` stage of Travis CI, but only for tagged commits. So you can push changes to a library as you like, but if you want that to be published as a package by Travis CI you must tag the commit before (see [Versioning](https://github.com/sitmun/community/wiki/Versioning) for more details). Of course, you can run locally the `deploy.sh` script and then it will deploy to the repository whatever you have built locally, but again, before doing this read the [Versioning](https://github.com/sitmun/community/wiki/Versioning) page.

There is a `build-local.sh` script that runs `script.sh` and, if successful, `after_sucess.sh`. You can use it in your computer if you want to do that and save a few keystrokes. Besides this, it automatically makes TRAVIS_BUILD_DIR=${PWD}, so you can run it from the root directory of the repository.

# Travis CI
[The SITMUN organization in Travis](https://travis-ci.com/sitmun) includes the repositories of the different libraries and applications. Currently all of them are configured to be built, and deployed in case of the packages, in Travis CI. The environment variables which are necessary by the build scripts are established in the Settings of each repository in Travis CI.

# SonarCloud
Each repository has a `sonar-project.properties` file with the proper configuration to make it possible to analyze its code on SonarCloud.

# Programming languages, runtimes and tools
Some repositories use only Java (e.g. the backend-core), others use only Node.js and others use both. In any case you may need:

* Java 1.8 (required both by the code of the application and by the version currently in use of the Gradle Wrapper).
* Node.js 8+.
* Npm.

You also need the Git client.

# Gradle
Each repository in the project includes a version of the [Gradle Wrapper](https://docs.gradle.org/current/userguide/gradle_wrapper.html), and it is recommended to use that version because it is the one that has been tested. The `build.gradle` file in the repository will declare the Gradle plugins which are necessary, that will be installed when needed. So you do not need to have Gradle installed in your computer.

# Tools used for code documentation
The documentation is generated automatically from the proper comments and markup in the code every time that a git push to master is done to the repository. The tools currently used are:
- [Compodoc](https://compodoc.app/) for the Typescript/Angular code.
- [Swagger2markup](https://github.com/Swagger2Markup/swagger2markup) for the REST API.
- [Javadoc](https://docs.oracle.com/javase/8/docs/technotes/tools/windows/javadoc.html) for the Java classes in the server.

# Configuration of an IDE &#x1F534;**TODO: improve and complete this explanation**&#x1F534;:

1. Import each repository as a project in your IDE.
E.g. Eclipse: Import > General > Import from Folder or Archive
1. Obtain the dependencies with Gradle or npm (if Java is not used in that project and you know what you are doing).
E.g. Eclipse: 'Add gradle nature' in the contextual menu of your project. Automatically dependencies will be resolved
1. You can configure your IDE to use `Gradle assemble` or the Gradle task that appears in the `/build-scripts/script.sh` file in your repository to rebuild the project.

# Some potential problems and solutions
## Running build-script.sh fails, saying that it cannot find .gradlew
The error message may include something like `./gradlew: No such file or directory`.
The solution is running `build-script.sh` from the root of the repository, the same directory that contains the `.travis.yml` file, as `./build-scripts/build-local.sh`. Or make sure that TRAVIS_BUILD_DIR points at the root of your repository.

## Fails the execution of the sonarqube task
The error message may include something like `Execution failed for task: ':sonarqube'`.
The build has finished successfully, but it has not been able to make the static code analysis in SonarCloud. Following the instructions above regarding how to configure an user and a security token for SonarCloud should fix this.

## The build fails because a :test failed because of Tomcat
There will be an exception like this one: 
```
org.sitmun.plugin.core.annotation.SitmunApplicationTests > createsSpringApplication FAILED
      org.springframework.boot.context.embedded.tomcat.ConnectorStartFailedException at SitmunApplicationTests.java:10` 
```
The embedded Tomcat fails to start, most probably because there is a server in the machine using the same port. This port is by default the 8080. To prevent this problem, you can set up the `SERVER_PORT` environment variable to another port. 

Spring boot applications can externalize its configuration for the same code to be run in different environments. There are [many ways](https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-external-config.html) to do this. When different ones are used, there is a defined order of preference among them.

## The build process says at some point that a temporary directory cannot be deleted
As far as we know, this only happens in Windows. The build uses Gradle, which creates typically two Java processes: one to run the tasks, and the Gradle daemon to make it faster to launch it later. If any of these processes is alive, the temporary directories can't be deleted. The build should work as expected, but you will have some unnecessary directories kept in your temp directory. You can delete them later (at any moment) with the file explorer. If this fails, it will normally because the Gradle daemon has them locked. In that case, you can stop it with `gradlew.bat --stop` for instance, and then you can delete them normally.

## The build process says at some point that node or npm is is not recognized
The build process (specifically client-side part) uses nodejs and npm. So you need to fulfil these prerequisites. Usually npm is installed with Node.js (https://nodejs.org/en/). Intall both, and then check if you have Node.js installed, runing this command in your terminal:
``` 
node -v
```
To confirm that you have npm installed you can run this command in your terminal:
```
npm -v
```

## The build fails because ERROR in Missing binding 
The specific problem is that Node Sass could not find a binding for your current environment. It's unusual but sometimes node-sass is unable to obtain the proper binding and the build process shows the following error:
```
ERROR in Missing binding ..xxx.../node_modules/node-sass/vendor/..xxx../binding.node 
```
One solution is to obtain manually the binding from the releases repo here: https://github.com/sass/node-sass/releases
Then, rename the binding as binding.node and place it in the proper path (creating the folder needed)