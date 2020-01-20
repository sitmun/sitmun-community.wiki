# Prerequisites

* Register on GitHub.
* Register on Travis CI (https://travis-ci.com/). You can use your GitHub credentials.
* Register on SonarCloud (https://sonarcloud.io/). You can use your GitHub credentials.
* Join the [Sitmun organization in Github](https://github.com/sitmun/). You will need help from an administrator of that organization.
* Join to [the Sitmun organization in Travis](https://travis-ci.com/sitmun). You will need help from an administrator of that organization.
* Join to [the Sitmun organization in Sonarcloud](https://sonarcloud.io/organizations/sitmun/projects). You will need help from an administrator of that organization.
* Generate an authentication token in Sonarcloud, if you want to run Sonarcloud analysis from your computer. See: <https://about.sonarcloud.io/get-started/>.
* Generate a GitHub personal access token [with, at least, the required scopes for using the package registry](https://help.github.com/en/github/managing-packages-with-github-packages/about-github-packages). These scopes are, in a nutshell, `read:packages` to download and install packages from GitHub packages and `write:packages` to upload and publish. Your GitHub user needs also read permissions on the repository to download packages, and write permission to publish them.

# Steps
1. Once written your changes rebuild the projects respecting their dependencies: first plugins and then apps. 
1. Test it properly in your local environment.
1. If your changes are susceptible to be share according with the [git workflows guide](https://github.com/sitmun/community/wiki/git-workflows) then do `git commit`.
1. The provided pipeline will run automatically a build in travis. See results in [the travis dashboard](https://travis-ci.org/)
1. In case the build runs properly in travis, then the pipeline will run automatically an analysis in sonarcloud. See results in [the sonarcloud dashboard](https://sonarcloud.io/organizations/sitmun/projects)
