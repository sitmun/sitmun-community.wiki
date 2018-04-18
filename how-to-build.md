### Prerrequisites:
* Java 1.8
* GIT
* IDE: Eclipse, IntelliJ, other.
* Gradle

### How to build the project:
1. Get a local clone of each repository (in GitHub) of the SITMUN project. 
Each repository represents one of the project components defined in the Components Diagram (https://github.com/sitmun/community/wiki/Components-Diagram)
So, located in the desired local directory do the following GIT instructions:

`git init`

`git clone https://github.com/sitmun/sitmun-plugin-demo.git`

`git clone https://github.com/sitmun/sitmun-plugin-core.git`

`git clone https://github.com/sitmun/sitmun-territorial-app.git`

`git clone https://github.com/sitmun/sitmun-admin-app.git`
 
Once done this first step you have a local clone of the project repositories.

2. Import each repositories as a project in your IDE.
E.g. Eclipse: Import > General > Import from Folder or Archive

3. Obtain dependencies with Gradle.
E.g. Eclipse: 'Add gradle nature' in the contextual menu of your project. Automatically dependencies will be resolved

4. Run build-local.sh script that builds the project. Do it once for each project respecting dependencies between projects: firstly plugins and then apps.

5. Execute de apps running the /src/main/java/Application.java 
(By default the apps run over the DBMS H2 that is an in-memory database with no infraestructure dependencies) 

### How to generate local changes and manage local deploys
1. Once written your changes rebuild the projects respecting their dependencies: firstly plugins and then apps. 

1.1. Plugins: Do gradle build and gradle install

1.2. Apps: Do gradle build in order to resolve dependencies and build each project. 
E.g. Eclipse: "Refresh Gradle Project" in the contextual menu instead of do it manually.

2. Execute de apps running the /src/main/java/Application.java 
(By default the apps run over the DBMS H2 that is an in-memory database with no infraestructure dependencies)

3. (Optional) As mentioned in the previous step an H2 instance is launched by default while running each app. However, other DBMS are available.
DBMS configuration should be defined in /src/main/resources/application.yml. Each app provides several configuration file templates as examples in order to configure differents DBMS integrations (application.yml.h2, application.yml.oracle and application.yml.postgresql)
In order to configure a deployment based on oracle, for instance, rename the "application.yml.oracle" to "application.yml" and fill the configuration properties.

4. (Optional) We recommend a deployment policy based on a docker container. According to this point each app provides a docker configuration file (/src/main/docker/Dockerfile). The Dockerfile define important configution parameters for docker.
The Dockerfile configuration must be coherent with the docker installation.

4.1. Prerrequisite: Docker installation. See the guide: https://docs.docker.com/install/

4.2. Generate the app package running 'gradle bootRepackage'. Then, You obtain the app jar in /build/libs/

4.3. Copy the jar and the dockerfile to the directory of your container

4.4. Once you have a docker installation running, you are able to build the images and run the containers. For instance (according to the current dockerfiles):

`sudo docker build -t sitmun-admin-app .`

`sudo docker run -d --name sitmun-admin-app -p 8080:8080 --net="host" sitmun-admin-app`

`sudo docker build -t sitmun-territorial-app .`

`sudo docker run -d --name sitmun-territorial-app -p 8088:8088 --net="host" sitmun-territorial-app`

Now you have the apps running in port 8080 and 8088.


### How to collaborate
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