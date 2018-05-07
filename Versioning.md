# Reglas para establecer versiones de aplicaciones y plugins en SITMUN

## Identificadores de versiones para plugins

Los plugins seguirán un esquema de versiones basado en [Semantic Versioning 2.0.0](https://semver.org/) que se aplica en sistemas y componentes que tienen una API pública y encaja bien con la idea de los plugins. Al fin y al cabo los plugins ofrecen una API a los otros plugins y a la aplicación, y los cambios en esta API pueden hacer que los otros dejen de funcionar correctamente.

Cada versión de un plugin tendrá un identificador con tres números, `MAJOR.MINOR.PATCH` que se incrementarán así:

* El MAJOR cuando se hacen cambios en la API que con incompatibles. Aplicado a los plugins, cuando se hagan cambios que puedan hacer que las aplicaciones que los integran puedan dejar de funcionar correctamente.
* El MINOR cuando se hacen cambios que son compatibles con las versiones anteriores. Aplicado a los plugins, cuando se hagan cambios que se consideren mejoras y que no deberían hacer que las aplicaciones que los integren dejen de funcionar.
* El PATCH cuando se hacen cambios que son compatibles con las versiones anteriores y solo son correcciones de errores.

Los números para MAJOR, MINOR  y PATCH deben ser enteros no negativos y no pueden tener ceros a la izquierda. Cada elemento debe incrementarse numéricamente. Por ejemplo `1.9.0` -> `1.10.0` -> `1.11.0` -> `1.11.1` etc.

La versión inicial comienza con MAJOR 0, típicamente con `0.1.0`. Es habitual mantener un ritmo rápido de cambios en la versión `0.x.y`. La versión `1.0.0` define la primera API pública y a partir de ahí el ritmo de cambios incompatibles (es decir que requieran incrementar MAJOR) debería ser más contenido.

Semantic Versioning permite que se añada información de pre-release al identificador de versión usando solo los caracteres [0-9A-Za-z-] y poniéndolos tras un guion y separados por puntos. Por ejemplo, `1.0.0-alpha`, `1.0.0-alpha.1`, `1.0.0-0.3.6` son todos identificadores válidos de versiones pre-release. También se pueden añadir metadatos del build con los mismos caracteres y reglas, pero a partir de un carácter `+` directamente después del número PATCH o bien después del identificador de pre-release, por ejemplo `1.0.0-alpha+001` o `1.0.0+20180406`.

Para SITMUN, al menos para las fases iniciales, seguiremos un esquema muy simple, y compatible con las convenciones de Maven:

* Usaremos el esquema `MAJOR.MINOR.PATCH-SNAPSHOT` para indicar versiones que no son para lanzamiento –en Gradle se les llama _changing versions_– y, por tanto, que pueden cambiar. Se usa solo para desarrollo. Por ejemplo, el plugin con versión `1.4.1-SNAPSHOT` que se construye hoy puede haber cambiado bastante desde el plugin con versión `1.4.1-SNAPSHOT` que se construyó la semana pasada.
* Durante el desarrollo de un plugin, y si se considera necesario, se pueden incrementar los números que componen el id de versión con las reglas establecidas. Por ejemplo, si se ha lanzado la versión `1.0.0` y se detecta un error, normalmente se trabajará en su corrección usando por ejemplo el identificador `1.0.1-SNAPSHOT` hasta que se arregle y se publique con el identificador `1.0.1`. Sin embargo para trabajar en un cambio más importante, se puede usar por ejemplo el identificador de versión `2.0.0-SNAPSHOT` y, conforme se vayan solucionando cosas, ir incrementando a `2.0.1-SNAPSHOT`, `2.1.0-SNAPSHOT`, etc. Esto no debería ser lo habitual en un entorno ágil y orientado hacia despliegues frecuentes. Hay que intentar ir publicando versiones conforme se hacen avances, y que estos sean incrementales. Ya decidirán los que usen el plugin si incorporan esas nuevas versiones publicadas o se esperan a que haya unos cuantos cambios juntos antes de hacerlo.
* Usaremos el esquema `MAJOR.MINOR.PATCH` para las versiones que se hagan públicas. Una vez se publica un artefacto (p.ej. un fichero JAR o WAR) con una versión así, ese ya no se puede cambiar. Cualquier cambio en el mismo requerirá cambiar el identificador de versión de manera compatible con las reglas establecidas.

Un ejemplo típico ayudará a entender el proceso:
1. Se crea un nuevo plugin. Se configura su fichero `build.gradle` para que se le asigne el identificador de versión `0.1.0-SNAPSHOT` al publicar el/los artefacto/s generado/s.
1. Se trabaja en el plugin. Si se van haciendo pequeños cambios al mismo, se sigue usando el identificador `0.1.0-SNAPSHOT`.
1. Si se hace algún cambio más significativo, se puede incrementar `MINOR` para que los desarrolladores que están integrando el plugin sean conscientes, por ejemplo se pude pasar a `0.2.0-SNAPSHOT`, luego a `0.3.0-SNAPSHOT`, etc. Esto no es imprescindible.
1. En algún momento se decide que hay una versión del plugin cuya funcionalidad está lo bastante madura para su lanzamiento a falta quizás de algunas pruebas. Se le asigna como identificador `1.0.0-SNAPSHOT`. 
1. Una vez totalmente probado, integrado en alguna aplicación, pasando los criterios de calidad establecidos etc., se le asigna como id `1.0.0`. A partir de ahí ya no se pueden introducir y publicar cambios sin cambiar el número de versión. La versión `1.0.0` de ese plugin siempre será como está en ese momento.
1. Luego conforme se comience a trabajar en mejoras más o menos pequeñas o correcciones de errores, se van asignando nuevos identificadores siguiendo las reglas, por ejemplo `1.1.0-SNAPSHOT` o `1.0.1-SNAPSHOT`, y se continúa con el desarrollo.

## Identificadores de versiones para aplicaciones
Asignar identificadores a las aplicaciones para usuarios finales puede ser, en principio, más simple que para los componentes con API públicas, porque las aplicaciones para usuarios finales no son dependencias para otro software. Esto hace que el Semantic Versioning no tenga demasiado sentido para ellas.

Desde la perspectiva de los usuarios finales, el número de versión no importa mucho, sobre todo en aplicaciones que se actualizan con cierta frecuencia y/o sin que ellos tengan que intervenir, como el tipo de aplicaciones web de SITMUN. Tampoco importa mucho para este proyecto el uso de los identificadores de versiones como herramientas publicitarias o de marketing.

El número de versión de una aplicación es más interesante para las personas que realizan las operaciones: administración del sistema, monitorización, respuesta a incidencias, soporte a usuarios etc. También es de interés para los desarrolladores, sobre todo en circunstancias en las que haya desplegadas simultáneamente versiones distintas de las aplicaciones y, por ejemplo, haya que resolver bugs que son específicos de alguna de estas versiones. En cualquier caso lo más importante es que haya identificadores únicos para las versiones, no hace falta que estos sigan un esquema muy complejo o con un significado bien definido como es el caso de Semantic Versioning.

Para las aplicaciones de SITMUN se propone un esquema con números `MAJOR.MINOR.PATCH` (por similitud con Semantic Versioning, y por ser de uso extendido) con los siguientes criterios para incrementar cada número:

* El MAJOR se incrementa cuando el despliegue de esa versión pueda requerir cambios en el entorno, o bien cuando los usuarios finales vayan a percibir un cambio importante.
* El MINOR se incrementa cuando el despliegue de esa versión debería producirse de manera automática y en el mismo entorno en el que esté la versión anterior, y cuando los usuarios finales no vayan a percibir grandes cambios en la aplicación.
* El PATCH se incrementa cuando solo se han corregido errores y no hay necesidad de incrementar el MINOR ni el MAJOR.

Se usarán las mismas reglas para distinguir los SNAPSHOTS de los lanzamientos. Por ejemplo, la versión `1.0.0-SNAPSHOT` de la aplicación “Callejero SITMUN” será una versión de desarrollo que puede cambiar de manera imprevisible, mientras que la `1.0.0` es una versión publicada, que ya no debe cambiar sin incrementar también el número de versión.

# How to identify and update version identifiers in the Git repositories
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
    - Notice that this commit should have a branch `0.1.0-SNAPSHOT` pointing to it. That is fine: the latest snapshot commit for a given version should be the release commit for that version.
- After tagging a release version, we will typically make new changes to the code, and some commits to master. In the first new commit after tagging a release version we must create a new snapshot branch with a new version, for instance `git branch 0.2.0-SNAPSHOT`, and keep working in that snapshot until we want to release again.

Following this procedure we can easily get the versions we want. For instance, `git clone --branch 0.1.0 <REPO-URL>` will clone the repository and move `HEAD` to point to the commit tagged 0.1.0 (we will be in *detached HEAD* mode, which may be what we want, or not). Also `git clone --branch 0.1.0-SNAPSHOT <REPO-URL>` will work, and it will leave `HEAD` pointing to the branch `0.1.0-SNAPSHOT` (so no *detached HEAD* mode here). If we clone the repository without choosing a branch (i.e. we will be in master), both `git checkout 0.1.0` and `git checkout 0.1.0-SNAPSHOT` will work (with the same difference regarding the *detached HEAD* mode).
