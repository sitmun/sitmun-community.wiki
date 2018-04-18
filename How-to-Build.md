### Prerrequisites:
* Java 1.8
* GIT
* IDE: Eclipse, IntelliJ, other.
* Gradle

### How to build the project:
1. Get a local clone of each repository (in GitHub) of the SITMUN project. 
Each repository represents one of the project components defined in the Components Diagram (https://github.com/sitmun/community/wiki/Components-Diagram)
So, located in the desired local directory do the following GIT instructions:

```
git clone https://github.com/sitmun/sitmun-plugin-demo.git
git clone https://github.com/sitmun/sitmun-plugin-core.git
git clone https://github.com/sitmun/sitmun-territorial-app.git
git clone https://github.com/sitmun/sitmun-admin-app.git
```
 
Once done this first step you have a local clone of the project repositories.

2. Import each repositories as a project in your IDE.
E.g. Eclipse: Import > General > Import from Folder or Archive

3. Obtain dependencies with Gradle.
E.g. Eclipse: 'Add gradle nature' in the contextual menu of your project. Automatically dependencies will be resolved

4. Run build-local.sh script that builds the project. Do it once for each project respecting dependencies between projects: firstly plugins and then apps.

5. Execute de apps running the /src/main/java/Application.java 
(By default the apps run over the DBMS H2 that is an in-memory database with no infraestructure dependencies) 

