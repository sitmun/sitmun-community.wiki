### Prerequisites
* Java 1.8 (required both by the code of the application and by current versions of Gradle)
* Git

#### Convenient, but not really essential
* IDE: Eclipse, IntelliJ, other.
* Gradle

### How to build the project
1. Clone the repositories of SITMUN that you want.
There are repositories for plugins (`plugin` appears in the name) and applications (`app` appears in the name). Applications and plugins have dependencies on each other as shown in the [components diagram](https://github.com/sitmun/community/wiki/Components-Diagram).
If you wanted to clone every repository you could do this:
```
git clone https://github.com/sitmun/sitmun-plugin-demo.git
git clone https://github.com/sitmun/sitmun-plugin-core.git
git clone https://github.com/sitmun/sitmun-territorial-app.git
git clone https://github.com/sitmun/sitmun-admin-app.git
```
2. At this point you can build any repository in your computer by running its `./build-scripts/build-local.sh` (it is important that you run that script as is shown, from the directory that contains the file `.travis.yml`). You do not need to clone every repository for this to work. The dependencies will be pulled automatically from GitHub and Maven Central as needed. After a successful build, a SonarQube static analysis will be tried. It will fail unless you have been given permission to use the SonarCloud instance of this project. **TODO: Explain how to configure this to work**
1. Import each repositories as a project in your IDE.
E.g. Eclipse: Import > General > Import from Folder or Archive
1. Obtain dependencies with Gradle.
E.g. Eclipse: 'Add gradle nature' in the contextual menu of your project. Automatically dependencies will be resolved
1. Run build-local.sh script that builds the project. Do it once for each project respecting dependencies between projects: firstly plugins and then apps.
1. Execute the apps running the /src/main/java/Application.java 
(By default the apps run over the DBMS H2 that is an in-memory database with no infrastructure dependencies) 

