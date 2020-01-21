# Guidelines for versioning applications and plugins

## Plugins and libraries

Plugins and libraries will follow [Semantic Versioning 2.0.0](https://semver.org/), which is applied to systems and components with a public API. This is a good fit for plugins because they offer a public API to the other plugins and applications, and the changes in that public API may break them.

Each version of a plugin will have an identifier with three numbers `MAJOR.MINOR.PATCH` that will increment following these rules (for more details check the [Semantic Versioning 2.0.0 specification](https://semver.org/)):

* The MAJOR is increased when you make changes to the API that make it incompatible. For plugins this means changes that can make the applications that integrate them to stop working correctly.
* The MINOR is increased when you make changes to the API that are compatible. For plugins this means changes that are considered improvements that will not cause problems with the applications that integrate them.
* The PATCH is increased when you make changes that are both compatible and just bug fixes.

The numbers for MAJOR, MINOR and PATCH must be non-negative integers without leading zeroes. Each element must increase numerically. For instance: `1.9.0` -> `1.10.0` -> `1.11.0` -> `1.11.1` etc.

The initial version starts with MAJOR 0, typically with `0.1.0`. It is common to have a high rate of change in versions with MAJOR 0. Version `1.0.0` defines the first public API. From there, the rate of incompatible changes (those that require changing the MAJOR) should be slower.

Semantic Versioning supports to add pre-release information to the identifier, using only characters in [0-9A-Za-z], and putting them after a dash and separated by dots.

For SITMUN we will be following a simple scheme:

* We will use the scheme `MAJOR.MINOR.PATCH` for versioning plugins and libraries. Every time they are published as packages, they must be published with a unique version. In general terms, once published with a version, a package cannot be unpublished (or you could affect some of its users).
* Every time that this plugin or library needs to be published as a package for others to import, there must be an increment in the version number following the established rules. For instance, after releasing the version `1.0.0` a bug may be found. It may be fixed and the result published as version `1.0.1`. To publish a bigger set of changes the version identifier could be `1.1.0`, or even `2.0.0` if the changes break compatibility with the current version. The developers that depend on the plugin will have to decide if they incorporate those advances by depending on the newer versions, or of they stick to a previous one.

During the development of the first prototype of SITMUN, SNAPSHOT versions following Maven conventions were used. Snapshot versions allowed to have different packages with the same version identifier, making it easier to develop different components in parallel. Now that the project has a set up a foundation, and given the current constraints in Github packages, where SNAPSHOT versions are not supported, this is not used anymore.

## Applications

Giving version numbers to end-user applications can be simpler than giving them to components with public APIs, because the end-user applications are not dependencies for other software components. This is the reason why Semantic Versioning does not make much sense for them.

From the end-user perspective, the version number does not matter much. This is specially so in applications which are updated frequently, possibly without the direct intervention of the end-user. Web applications, like those in SITMUN, are a common example of this situation. For this project, the use of version identifiers as marketing tools is not important either.

The version number of an application is more interesting for the people in operations: system administration, monitoring, incident response, user support etc. It is also interesting for the developers, specially in circumstances where different versions are deployed simultaneously in different organizations, and there are some bugs which are specific in some of these versions. In any case, the most important thing is to have unique identifiers for the versions. These identifiers do not need to follow a complex or well-known numbering scheme.

For the SITMUN applications we will follow a scheme with numbers `MAJOR.MINOR.PATCH` with the same criteria to increase each number:

* MAJOR is increased when the deployment of that version may require changes in its environment, or when the final users will perceive an important change.
* MINOR is increased when the deployment of that version should be automatic and in the same environment that the previous version, and when the final users will not perceive important changes.
* PATCH is increased if only some bugs have been fixed and there is no need to increase the MINOR or the MAJOR.

# Manage versions in GitHub repositories and packages
So far, the Git workflow in SITMUN is centralized, so every commit that needs to be shared with others goes to the master branch in the GitHub repositories, although developers may create as many branches as they want in their local Git repositories.

Release versions (i.e. versions for packages that are going to published in Github packages) will use annotated tags in GitHub (lightweight tags are supposed to be just temporary or private, so we will be using annotated tags).

The latest version published corresponds to the latest annotated commit. The changes in later commits are considered to be part of the version in development. These changes are developed locally and pushed, when it makes sense, to GitHub, to the master branch.

To publish a given commit as a public versioned package, so this is for libraries/plugins, not applications, it must be tagged with a version identifier. To do this:

* For Angular libraries, go to the `package.json` corresponding to the library (there may be other package.json files in the repository), and update the line with the version number. For example:
```
... 
"name": "@sitmun/frontend-gui",
"version": "0.7.0",
...
```
* For Java libraries, go to the file `gradle.properties` in the root of the repository and change the line with the `sitmun_version` number. For example:
```
# Project version
sitmun_version=0.7.3
...
```
* Commit the change to the version number: For example, `git commit -a -m "Updated version number to X.Y.Z"`.
* Create an annotated tag: `git tag -a X.Y.Z -m "Interesting tag message"`.
* Push the tag to GitHub with `git push origin X.Y.Z`. Either you push the tag explicitly, like in the previous example, or you use `--tags` (but in the later, you may push accidentally some tags that you do not want to share).
* The tagged push will trigger a Travis CI build that will end up, if everything goes fine, with the package published to Github packages with the new version number.

If we need to do something on a specific version, it is simple: for instance, `git clone --branch 0.1.0 <REPO-URL>` will clone the repository and move `HEAD` to point to the commit tagged 0.1.0 (we will be in *detached HEAD* mode, which may be what we want, or not). If we clone the repository without choosing a branch (i.e. we will be in master), `git checkout 0.1.0` will work.

In case of applications, we have not defined yet a proper release process as no applications are ready to be released yet. In any case they will not be published to Github packages (they are not libraries intended to be reused by other applications), and we will tag commits with the proper version numbers the same as for libraries/plugins.