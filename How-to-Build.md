# Prerequisites
## Software
* Java 1.8 (required both by the code of the application and by current versions of Gradle).
* Git.
* nodejs 8+.
* npm.

## Environment configuration
You need to make sure that a number of environment variables exist and are properly set, because they will be different for the different developers and thus must not be shared through the GitHub repositories:

* `JAVA_HOME`. Used by Gradle and others.
* `GRADLE_USER_HOME`. This is optional. If it is not defined, Gradle defaults to `$HOME/.gradle`.

Spring boot applications can externalize its configuration for the same code to be run in different environments. There are [many ways](https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-external-config.html) to do this, and when different ones are used, there is a defined order of preference among them. Regarding some useful environment variables:

* `SERVER_PORT`. This is optional.  If this is not set, by default the embedded web server launched by Spring Boot applications will be in the port `8080`.

## Convenient, but not really essential
* IDE: Eclipse, IntelliJ, other.
* Gradle. This should not really be necessary. You should use the Gradle Wrapper in the repositories instead, as [recommended](https://docs.gradle.org/current/userguide/gradle_wrapper.html).

# How to build the project
1. Clone the repositories of SITMUN that you want.
There are repositories for plugins (`plugin` appears in the name) and applications (`app` appears in the name). Applications and plugins have dependencies on each other as shown in the [packages and libraries diagram](https://github.com/sitmun/community/wiki/Architecture-and-Design-Diagrams). If you wanted to clone every repository you could do this:
    ```
    git clone https://github.com/sitmun/sitmun-plugin-demo.git
    git clone https://github.com/sitmun/sitmun-plugin-core.git
    git clone https://github.com/sitmun/sitmun-territorial-app.git
    git clone https://github.com/sitmun/sitmun-admin-app.git
    ```
1. At this point you can build, if you want, any repository in your computer by running its `./build-scripts/build-local.sh` (it is important that you run that script as is shown, from the directory that contains the file `.travis.yml`). You do not need to clone every repository for this to work. The dependencies will be pulled automatically from GitHub and Maven Central as needed. 
1. After a successful build, a SonarQube static analysis will be tried. It will fail unless you have been given permission to use the SonarCloud instance of this project. For this to work, go to [How to Collaborate](https://github.com/sitmun/community/wiki/how-to-collaborate) and follow the instructions related to Sonar Cloud. 
    1. As a quick summary, you need a Sonar Cloud account (you can use your GitHub account) and an owner of the SITMUN organization in Sonar Cloud must add you to that organization. Then you can go to your [Sonar Cloud Account Security Configuration](https://sonarcloud.io/account/security) generate a token, and put that token in a text file in your `gradle.properties` file By default this file is in `$HOME/.gradle/gradle.properties`, but if you have defined the environment variable `GRADLE_USER_HOME` then it is in `$GRADLE_USER_HOME/gradle.properties`. Create the file if it does not exist. You will have to add a line like this one: `systemProp.sonar.login=LONG_CHAR_STRING_THAT_IS_YOUR_SONARCLOUD_TOKEN`.

If you want to develop with an IDE &#x1F534;**TODO: improve and complete this explanation**&#x1F534;:

1. Import each repository as a project in your IDE.
E.g. Eclipse: Import > General > Import from Folder or Archive
1. Obtain dependencies with Gradle.
E.g. Eclipse: 'Add gradle nature' in the contextual menu of your project. Automatically dependencies will be resolved
1. Run build-local.sh script that builds the project. Do it once for each project respecting dependencies between projects: firstly plugins and then apps.
1. Execute the apps running the /src/main/java/Application.java 
(By default the apps run over the DBMS H2 that is an in-memory database with no infrastructure dependencies) 

# Some potential problems and solutions
## Running build-script.sh fails, saying that it cannot find .gradlew
The error message may include something like `./gradlew: No such file or directory`.
The solution is running `build-script.sh` from the root of the repository, the same directory that contains the `.travis.yml` file, as `./build-scripts/build-local.sh`.

## Fails the execution of the sonarqube task
The error message may include something like `Execution failed for task: ':sonarqube'`.
The build has finished successfully, but it has not been able to make the static code analysis in SonarCloud. Following the instructions above regarding how to configure an user and a security token for SonarCloud should fix this.

## The build fails because a :test failed because of Tomcat
There will be an exception like this one: 
```
org.sitmun.plugin.core.annotation.SitmunApplicationTests > createsSpringApplication FAILED
      org.springframework.boot.context.embedded.tomcat.ConnectorStartFailedException at SitmunApplicationTests.java:10` 
```
The embedded Tomcat fails to start, most probably because there is a server in the machine using the same port. This port is by default the 8080. To prevent this problem, you can set up the `SERVER_PORT` environment variable to another port, as explained above.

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