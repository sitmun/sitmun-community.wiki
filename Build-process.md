# Overview
The following figure shows a schematic view of the build infrastructure and its main components:

![](http://www.plantuml.com/plantuml/png/XPBTRfn038NlUGgB1o1lKANTIcagDQgQooWN1hmmoVnCF1vMQPLtBvYiPfTk5TyWd_CnFdYuJe8isTbAZ5Y2BzdO7cxzdf6ISEuaCrNfsVY8Z0wiyIIlaI2mZA6gAgPEq0-MeFvA4zaGYM4NNCn2NCEV2kOwWMuO--ESL0Cc65JfWj-ljDR3oXqU2t4evdUSK9sdgOZtmIE_v9RKII_5-O4JULNTohzjKttsGxR8LtUX9sXBDZ_tssHtqJsg5zs9EApQyFyy_dtqmuqHbGOZrTlv2cVhMsutQoi6_A8Oaf70XfQ0UiQOstzeLU4dTiyu7CanRgVjRk6UU29Me3DdfiRVsP1xTTFILdEzNmOqpQTboQUjcyxQfqbv8z2m6KQPfJfcQ-4AOavZVGo_Fg3fmy4lpB9_WU1hZTGPFQn6Z_RrD_Lgh6dAdrDUle1Tv69khKdZ34geTJbwrnymdTcgZQNz_6NgNfFlixD_0G00)

# Repositories and packages
The three libraries that can be imported by different applications are published in the [GitHub packages registry](https://github.com/features/packages): [**org.sitmun.plugin.core** package](https://github.com/sitmun/sitmun-backend-core/packages/103504), developed in [this repository](https://github.com/sitmun/sitmun-backend-core), [**@sitmun/frontend-core** package](https://github.com/sitmun/sitmun-frontend-core/packages/105106), developed in [this repository](https://github.com/sitmun/sitmun-frontend-core) and [**@sitmun/frontend-gui** package](https://github.com/sitmun/sitmun-frontend-gui/packages/105517), developed in [this repository](https://github.com/sitmun/sitmun-frontend-gui). Github packages only supports scoped packages in their npm registry. SITMUN npm packages must be scoped as `@sitmun`. Even if you are only importing those packages in an application, you still need a GitHub personal access token, created for your GitHub user and with at least the `read:packages` scope besides read permission on the corresponding GitHub repository.


Every SITMUN repository which library/application publishes, or imports, npm packages from/on the Github registry includes a `.npmrc` file with its URL, `registry=https://npm.pkg.github.com/sitmun`, to make it more difficult to accidentally publish on a different package registry. The `package.json` of those libraries that intend to published to this registry must include a line such as `"repository": "git://github.com/sitmun/REPOSITORY_NAME.git"`. The packages must be public in order to be publishable (e.g., you can add `"private" : "false"` to packages.json). Be careful **because `npm install` will now try to fetch everything from that registry**, so when you want to fetch packages from the public npm registry, you may have to write, for instance, `npm install --registry=https://registry.npmjs.org`.

Applications have their own repositories in the [SITMUN organization](https://github.com/sitmun/) but, of course, they are not published as packages in the registry.

# Build scripts
Currently every plugin/library/application includes in its repository a `/build-scripts` folder with some Bash shell scripts that help to build and deploy them. However, the canonical definition of the build process in each repository is in the configuration file for the CI server. The CI server used to be Travis CI, but after changes to their policy towards open source projects, we migrated to Github Actions. These configuration files are thus currently the GitHub Actions workflows in the .github/workflows directory in each repository. These files will generally use npm and ng for the front-end libraries and applications, and gradle for the back-end components. They use sonarcloud for static code analysis, compodoc to create the angular libraries documentation (accessible then in <https://sitmun.github.io/>) etc. They also deploy some applications and components (currently to GitHub pages and Heroku) for testing.

The scripts require a number of values that are different for each developer / build environment, and other values which are secrets that can't be shared in the repositories. If you want to build locally, those values generally must be in environment variables. Depending on the repository and your needs your environment will need to have defined:

- JAVA_HOME: Make sure it points to a proper installation of the required version of Java.
- USERNAME: Your GitHub user. Required to access to the packages in the GitHub registry, and to publish packages there, with the proper access token (see next point).
- GITHUB_API_KEY: A GitHub personal access token, created for USERNAME and [with, at least, the required scopes](https://help.github.com/en/github/managing-packages-with-github-packages/about-github-packages). These scopes are, in a nutshell, `read:packages` to download and install packages from GitHub packages and `write:packages` to upload and publish. Your GitHub user needs also read permissions on the repository to download packages, and write permission to publish them.
- SONAR_TOKEN: A SonarCloud authentication token is required for the sonarqube Gradle task to work on your computer.

The CI build scripts need values for these too. Those are stored as secrets associated to the sitmun organization in GitHub and currently are: SONAR_TOKEN, TOKEN_FOR_WORKFLOWS (the GITHUB_API_KEY), USERNAME_FOR_WORKFLOWS (USERNAME),  HEROKU_TOKEN and HEROKU_EMAIL (currently used for the automatic deployment of the back-end to Heroku for testing purposes).

Regarding the libraries which are published to the Github packages registry, they are published only on tagged commits. So you can push changes to a library as you like, but if you want that to be published as a package by the CI server, you must tag the commit before (see [Versioning](https://github.com/sitmun/community/wiki/Versioning) for more details). Of course, you can run locally the deployment steps (see the CI server configuration files) and then it will deploy to the repository whatever you have built locally, but again, before doing this read the [Versioning](https://github.com/sitmun/community/wiki/Versioning) page.

# Travis CI
[The SITMUN organization in Travis](https://travis-ci.com/sitmun) is kept for now, but we are not using it anymore, because of their new policy regarding open source projects. We fulfill every requirement except for one: if there are developers being paid for the project, then you can't use Travis CI for free.

# SonarCloud
Each repository has a `sonar-project.properties` file with the proper configuration to make it possible to analyze its code on SonarCloud.

# Programming languages, runtimes and tools
Some repositories use only Java (e.g. the backend-core), others use only Node.js and others use both. For the required versions, again the CI server configuration files should be taken as the canonical ones.

You also need the Git client.

# Tools used for code documentation
The documentation is generated automatically from the proper comments and markup in the code every time that a git push to master is done to the repository. The tools currently used are:
- [Compodoc](https://compodoc.app/) for the Typescript/Angular code.
- [Swagger2markup](https://github.com/Swagger2Markup/swagger2markup) for the REST API.
- [Javadoc](https://docs.oracle.com/javase/8/docs/technotes/tools/windows/javadoc.html) for the Java classes in the server.

# Configuration of an IDE
&#x1F534;**TO BE DONE**&#x1F534;