# Guidelines for versioning applications and plugins

## Plugin version identifiers

Plugins will follow [Semantic Versioning 2.0.0](https://semver.org/), which is applied to systems and components with a public API. This is a good fit for plugins because they offer a public API to the other plugins and applications, and the changes in that public API may break them.

Each version of a plugin will have an identifier with three numbers `MAJOR.MINOR.PATCH` that will increment following these rules (for more details check the [Semantic Versioning 2.0.0 specification](https://semver.org/)):

* The MAJOR is increased when you make changes to the API that make it incompatible. For plugins this means changes that can make the applications that integrate them to stop working correctly.
* The MINOR is increased when you make changes to the API that are compatible. For plugins this means changes that are considered improvements that will not cause problems with the applications that integrate them.
* The PATCH is increased when you make changes that are both compatible and just bug fixes.

The numbers for MAJOR, MINOR and PATCH must be non-negative integers without leading zeroes. Each element must increase numerically. For instance: `1.9.0` -> `1.10.0` -> `1.11.0` -> `1.11.1` etc.

The initial version starts with MAJOR 0, typically with `0.1.0`. It is common to have a high rate of change in versions with MAJOR 0. Version `1.0.0` defines the first public API. From there, the rate of incompatible changes (those that require changing the MAJOR) should be slower.

Semantic Versioning supports to add pre-release information to the identifier, using only characters in [0-9A-Za-z], and putting them after a dash and separated by dots. For instance, `1.0.0-alpha`, `1.0.0-alpha.1` and `1.0.0-0.3.6` are all valid identifiers for pre-release versions. You can also add build metadata with the same characters and rules, but starting from a `+` right after the PATCH, or after the pre-release identifier. For instance `1.0.0-alpha+001` or `1.0.0+20180406`.

For SITMUN, at least for the initial phases, we will be following a simple scheme, compatible with the conventions of Maven:

* We will use the scheme `MAJOR.MINOR.PATCH-SNAPSHOT` to mark versions which are not for release, and thus subject to change (in fact, in Gradle they are called changing versions). This will be used only for development. For instance, a plugin with version identifier `1.4.1-SNAPSHOT` built today, may be very different from the plugin with version identifier `1.4.1-SNAPSHOT` that was built the previous week.
* During the development of a plugin, and if considered necessary, the numbers can be incremented following the established rules. For instance, after releasing the version `1.0.0` a bug may be found. It may be fixed working in version `1.0.1-SNAPSHOT` until everything is fine again and it is released with version identifier `1.0.1`. However, to work in a bigger set of changes the version identifier could be `2.0.0-SNAPSHOT`, and while these changes are being done the identifier can be changed to `2.0.1-SNAPSHOT`, `2.1.0-SNAPSHOT` etc. This should not be common in an agile environment oriented towards frequent releases. The objective should be publishing versions with the incremental advances being developed. The developers that depend on the plugin will have to decide if they incorporate those advances by depending on the newer versions, or of they stick to a previous one.
* Public versions (i.e. releases) will follow the `MAJOR.MINOR.PATCH` schema. Once an artifact (e.g a JAR or WAR file) is published with a version identifier that follows that schema, it can't be changed. Any change in the artifact will require a change in the identifier (following the rules to increment version numbers described above).

An example should help to understand the process:

1. You create a new plugin. In its `build.gradle` file you give it a version identifier like `0.1.0-SNAPSHOT`.
1. You work in the plugin. While you keep doing small changes, you keep the same version identifier `0.1.0-SNAPSHOT`.
1. If you make a bigger change, you can increase MINOR so the developers that integrate that plugin know that there has been a bigger change. You can go to `0.2.0-SNAPSHOT`, then to `0.3.0-SNAPSHOT`, etc. This is not required.
1. Once you decide that the plugin is almost ready to be released you give it the identifier `1.0.0-SNAPSHOT`.
1. Once it has been thoroughly tested and quality checked, you give it the identifier `1.0.0`. Any further change will require a change in the version identifier. The number `1.0.0` will always identify the plugin in its present state.
1. And when you start working in improvements or fixes, you give it a new number following the rules, for instance `1.1.0-SNAPSHOT`, and you continue with the development.

## Identificadores de versiones para aplicaciones
Asignar identificadores a las aplicaciones para usuarios finales puede ser, en principio, más simple que para los componentes con API públicas, porque las aplicaciones para usuarios finales no son dependencias para otro software. Esto hace que el Semantic Versioning no tenga demasiado sentido para ellas.

Desde la perspectiva de los usuarios finales, el número de versión no importa mucho, sobre todo en aplicaciones que se actualizan con cierta frecuencia y/o sin que ellos tengan que intervenir, como el tipo de aplicaciones web de SITMUN. Tampoco importa mucho para este proyecto el uso de los identificadores de versiones como herramientas publicitarias o de marketing.

El número de versión de una aplicación es más interesante para las personas que realizan las operaciones: administración del sistema, monitorización, respuesta a incidencias, soporte a usuarios etc. También es de interés para los desarrolladores, sobre todo en circunstancias en las que haya desplegadas simultáneamente versiones distintas de las aplicaciones y, por ejemplo, haya que resolver bugs que son específicos de alguna de estas versiones. En cualquier caso lo más importante es que haya identificadores únicos para las versiones, no hace falta que estos sigan un esquema muy complejo o con un significado bien definido como es el caso de Semantic Versioning.

Para las aplicaciones de SITMUN se propone un esquema con números `MAJOR.MINOR.PATCH` (por similitud con Semantic Versioning, y por ser de uso extendido) con los siguientes criterios para incrementar cada número:

* El MAJOR se incrementa cuando el despliegue de esa versión pueda requerir cambios en el entorno, o bien cuando los usuarios finales vayan a percibir un cambio importante.
* El MINOR se incrementa cuando el despliegue de esa versión debería producirse de manera automática y en el mismo entorno en el que esté la versión anterior, y cuando los usuarios finales no vayan a percibir grandes cambios en la aplicación.
* El PATCH se incrementa cuando solo se han corregido errores y no hay necesidad de incrementar el MINOR ni el MAJOR.

Se usarán las mismas reglas para distinguir los SNAPSHOTS de los lanzamientos. Por ejemplo, la versión `1.0.0-SNAPSHOT` de la aplicación “Callejero SITMUN” será una versión de desarrollo que puede cambiar de manera imprevisible, mientras que la `1.0.0` es una versión publicada, que ya no debe cambiar sin incrementar también el número de versión.

# How to create and update version identifiers in the Git repositories
In every repository we will use two different strategies to identify which commits correspond to which versions.

- For SNAPSHOT versions, we will use branches. As SNAPSHOT versions are supposed to change during its development, it is natural to use a mechanism that allows to move them from commit to commit. Tags can be moved, but this should be just to fix mistakes. Branches, on the other hand, are perfect for this.
- For release versions (those which are not SNAPSHOTS), we will use annotated tags. These are not supposed to change (i.e. version 0.1.0 should point to the same commit forever) so tags are the right choice. As lightweight tags are supposed to be just temporary or private, we will be using annotated tags.

## Identifying SNAPSHOTS and release versions
The [workflow of this project](https://github.com/sitmun/community/wiki/git-workflows) is centralized. This means that development is normally done in the master branch of every repository. We will be creating branches to mark the snapshot versions, but **development will still take place in the master branch**. 
Taken this into consideration, this is a common example that illustrates the process to be followed:

- The current version of the repository is, say, `0.1.0-SNAPSHOT`. Someone created a branch named `0.1.0-SNAPSHOT`, pushed it to the GitHub repository, and the latest commit of the master branch is also the latest commit of the `0.1.0-SNAPSHOT` branch.
- A developer works in its local clone of the repository, in the master branch. She creates commits as she needs. Once she decides to push her changes, she will typically update the snapshot branch. To do so, she moves to that branch `git checkout 0.1.0-SNAPSHOT`, merges master with it `git merge master`, returns to master `git checkout master` and finally pushes her changes, both in the master branch `git push origin master` and in the snapshot `git push origin 0.1.0-SNAPSHOT`.
    - Notice that the merge will always be a fast-forward, unless someone broke something.
- When the other developers pull these changes they should be in their master branch. The pull will fetch changes in the origin/master branch and will merge it with the local master. It will also fetch the `origin/0.1.0-SNAPSHOT` branch but it will not attempt to merge with the local one. The developers will have to change to their local `0.1.0-SNAPSHOT` branch with `git checkout 0.1.0-SNAPSHOT` (or create one if they don't have it yet with `git branch 0.1.0-SNAPSHOT`) and then merge with the origin one with `git merge origin/0.1.0-SNAPSHOT`. Typically they will return immediately to master with `git checkout master` to keep working.
- Once a commit is 'good enough' to be released, it should be tagged with a version identifier. If we have been working in the 0.1.0-SNAPSHOT, we will typically create an annotated tag with `git tag -a 0.1.0 -m "Interesting tag message"`. Once created the tag, we push it with `git push origin 0.1.0` so the current commit is tagged as `0.1.0`.
    - Notice that this commit should have a branch `0.1.0-SNAPSHOT` pointing to it. That is fine: the last snapshot commit for a given version should be the release commit for that version.
- After tagging a release version, we will typically make new changes to the code, and some commits to master. In the first new commit after tagging a release version we must create a new snapshot branch with a new version, for instance `git branch 0.2.0-SNAPSHOT`, and keep working in that snapshot until we want to release again.

Following this procedure we can easily get the versions we want. For instance, `git clone --branch 0.1.0 <REPO-URL>` will clone the repository and move `HEAD` to point to the commit tagged 0.1.0 (we will be in *detached HEAD* mode, which may be what we want, or not). Also `git clone --branch 0.1.0-SNAPSHOT <REPO-URL>` will work, and it will leave `HEAD` pointing to the branch `0.1.0-SNAPSHOT` (so no *detached HEAD* mode here). If we clone the repository without choosing a branch (i.e. we will be in master), both `git checkout 0.1.0` and `git checkout 0.1.0-SNAPSHOT` will work (with the same difference regarding the *detached HEAD* mode).
