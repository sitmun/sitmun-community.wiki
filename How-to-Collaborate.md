# Requirements

* Register on GitHub.
* Register on Travis CI (https://travis-ci.com/). You can use your GitHub credentials.
* Register on SonarCloud (https://sonarcloud.io/). You can use your GitHub credentials.
* Join the [Sitmun organization in Github](https://github.com/sitmun/). You will need help from an administrator of that organization.
* Join to [the Sitmun organization in Travis](https://travis-ci.com/sitmun). You will need help from an administrator of that organization.
* Join to [the Sitmun organization in Sonarcloud](https://sonarcloud.io/organizations/sitmun/projects). You will need help from an administrator of that organization.
* Generate an authentication token in Sonarcloud, if you want to run Sonarcloud analysis from your computer. See: <https://about.sonarcloud.io/get-started/>.
* Generate a GitHub personal access token [with, at least, the required scopes for using the package registry](https://help.github.com/en/github/managing-packages-with-github-packages/about-github-packages). These scopes are, in a nutshell, `read:packages` to download and install packages from GitHub packages and `write:packages` to upload and publish. Your GitHub user needs also read permissions on the repository to download packages, and write permission to publish them.
* Read the page on the [Build Process](https://github.com/sitmun/community/wiki/Build-process) to install and configure everything you need on your computer (in an nutshell: Git, Java, Node.js and some environment variables).

# Get started: how to build the frontend core library
This section will help you get started by building the @sitmun/frontend-core library on your own.

1. Clone the repository:
    ```
    git clone https://github.com/sitmun/sitmun-frontend-core.git
    ```
1. Change to that directory and run `./build-scripts/build-local.sh` (it is important that you run that script as shown, from the same directory that contains the file `.travis.yml`). If that fails, most probably it is because you do not have properly configured some of the environment variables, or development tools, described on the [Build Process](https://github.com/sitmun/community/wiki/Build-process), or because you have not fulfilled the requirements (see previous section).
1. If the build has been successful, a static analysis of the code will have been tried on SonarCloud. Again this step may fail if you have not properly configured everything. You can see the results on the [SonarCloud dashboard](https://sonarcloud.io/dashboard?id=org.sitmun%3Asitmun-frontend-core).
1. If you want to build the project on Travis CI without making any changes, you can go to the [Travis CI dashboard](https://travis-ci.com/sitmun/sitmun-frontend-core) and click on `Restart build`.
1. If you have some changes that you can share with other developers, a git add + git commit + git push to the master branch on GitHub will also make Travis CI to rebuild the project.
1. If you have a version that you can publish as package, you will need to create a tagged commit and then push that commit to GitHub. This will make Travis CI build the project and publish the package to the GitHub packages registry.

