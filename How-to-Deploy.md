### How to generate local changes and manage local deploys
1. Once written your changes rebuild the projects respecting their dependencies: firstly plugins and then apps. 
   1. Plugins: Do gradle build and gradle install
   1. Apps: Do gradle build in order to resolve dependencies and build each project. 
E.g. Eclipse: "Refresh Gradle Project" in the contextual menu instead of do it manually.
1. Execute de apps running the /src/main/java/Application.java 
(By default the apps run over the DBMS H2 that is an in-memory database with no infraestructure dependencies)
1. (Optional) As mentioned in the previous step an H2 instance is launched by default while running each app. However, other DBMS are available.
DBMS configuration should be defined in `/src/main/resources/application.yml`. Each app provides several configuration profiles as examples in order to configure differents DBMS integrations (`application.yml.h2`, `application.yml.oracle` and `application.yml.postgresql`). If you wish to configure a deployment based on oracle, rename the "application.yml.oracle" to "application.yml" and fill the configuration properties.
1. (Optional) We recommend a deployment policy based on a docker container. According to this point each app provides a docker configuration file (/src/main/docker/Dockerfile). The Dockerfile define important configution parameters for docker.
The Dockerfile configuration must be coherent with the docker installation.
   1. Prerrequisite: Docker installation. See the guide: https://docs.docker.com/install/
   1. Generate the app package running 'gradle bootRepackage'. Then, You obtain the app jar in /build/libs/
   1. Copy the jar and the dockerfile to the directory of your container
   1. Once you have a docker installation running, you are able to build the images and run the containers. For instance (according to the current dockerfiles):
      ```
      sudo docker build -t sitmun-admin-app .
      sudo docker run -d --name sitmun-admin-app -p 8080:8080 --net="host" sitmun-admin-app
      sudo docker build -t sitmun-territorial-app .
      sudo docker run -d --name sitmun-territorial-app -p 8088:8088 --net="host" sitmun-territorial-app
      ```
Now you have the apps running in port 8080 and 8088.
