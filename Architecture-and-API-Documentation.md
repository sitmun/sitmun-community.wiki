# Overview of the architecture
SITMUN design follows a web 3-tier architecture, developed with Angular as the framework on the client side (first tier, client), Spring Boot on the server side offering a REST API (second tier, web/application server) and a relational database as the third tier. The main additional library used is [OpenLayers](https://openlayers.org/)(v4.x), which provides the geographic functionality to the client components.

The following diagram shows a components view of the system, with the apps in the tier 1, the server in the tier 2 and the database in the tier 3:
![](http://www.plantuml.com/plantuml/png/fLJVJzim47xtNs6L5rOfcvZsL2541kK7MaT5YlR0U339DLWuTcPVW0hnl-zoIZA7LHFI8hKwV_VT-UwxImu3AezDPKHuqBPMNbKoTrNjB5ZCS6D0alDpv3NQ0cvgaCxZlHD2e4PY7VL1ij2g9A8G7d9KjYJd92qgRMLQrnEfWbHyUX6oUsu6jpnp5TpA_VtKberH_k20-VT_g2VUMGHRq8N-R-Owty8ylJwFYFAJxAs5Gl1QcIws76BLlKoYN7mkt9DD8XBvPTBK3BsAKRShy5wZQrCFFIDZSTCHwr-jxxs_zxt_QJuAlgp1VbCRyE7BRUjqPezINAX7bULUrqWXEmiTS7Fb0WnXmzh8oT8qfRRo62etULjcNN3443OOL4AlCbquXaVDaIRRaJ96XcHyuVWkmiPy1ZZbgs0i7cS6_X4yJp6mIIqnvcLMUsrBQknbcmnVLVxGZslIAIYJ8OZLo8FSEPcVp8_cKGwUmjKyMr6eHU-C0S-Jy11mp5gu0WpxgjOQEvVUFM_OMRUM6BolWwKjWb-hdFgSJldAT7a-dNAtgjRRUPmt8dBsbDYjV3VpPw9QPMZ5QjaAfNFW8fwgG2fSdXx97ukiz_0oGQ6RAltLg8KYRK0uCuoFWgBZRdJNpJbfeonWVD5FkrGXF3bV9CH4o16AiV-xiydPQhNCnZ1W_f6hr5rMgl6TrGgkIIO6rfZ4yOAUGg6wKu5qE-wjtNOnailrcX9-O06BknV-YCok0_YPcF47KGTAX8xEeeKx1NYrPrGPTKyo0xsD8gP7lBUqTTwhoAEbTPUTIRy-Z5Ui5xa7-InQLuTqsyRu6EB_7fhGcyBRBY-MgKpacRvhLmD9nmarBGx15arbVWC0)

An architectural goal of SITMUN is to develop a plugin-based architecture, where different end-user applications include one or more plugins, and new functionalities can be developed as independently as possible from the rest of the system. The plugins are not intended to be client-side only, and each of them may include some client-side elements, and/or some server-side elements, and/or some database elements even. This is currently still evolving, but it already has guided some basic decisions. A general basic description of how to create a SITMUN application, including the client and server sides, is currently available at <https://sitmun.github.io/doc-angular/additional-documentation/usage.html>.

## Back-end
The back-end requires a relational database as the third tier (PostgreSQL, Oracle...). The second tier, web/application server, is implemented as a [SpringBoot application](https://github.com/sitmun/sitmun-backend-core) in the [**org.sitmun.plugin.core** package](https://github.com/sitmun/sitmun-backend-core/packages/103504). This package provides the model to interact with that database and a REST API to provide HTTP access to the entities in that database as resources. Those entities define the configuration of any SITMUN application: users and roles, and the different tools, data and services that those users with those roles are allowed to use. The model implementation is a straightforward implementation of the data model as defined by previous SITMUN implementations.

- [REST API documentation](https://sitmun.github.io/doc-rest/).
- [Javadocs for the classes in the back-end](https://sitmun.github.io/doc-java/).

### Proxy (planned)
The back-end will include a proxy in order to provide access to password-protected, Intranet-only and other Web Map Services that are not openly available on the Internet and thus not immediately accessible from the end-user applications. This proxy will also facilitate access to services without proper CORS configuration, non-HTTPS services, and possibly other cases too. The proxy may also be used for accessing other kinds of resources, not only Web Map Services.

The diagram suggests that it is deployed along with the rest of the backend core, accessing directly the same model component. However it will be designed in a way that makes it easy to deploy it separately because it is expected that it will need to support a higher load (i.e. many more requests) than the rest of the backend.

## Front-end
SITMUN applications are web applications developed with the Angular framework. Two scoped Angular libraries are provided to facilitate their development: 

- [Front-End Core](https://github.com/sitmun/sitmun-frontend-core) is composed of a number of Angular Services, and a few other elements such as Angular Directives. This [**@sitmun/frontend-core** package](https://github.com/sitmun/sitmun-frontend-core/packages/105106) provides access to the REST API resources without making additional constraints on the GUI of the applications that use it.
- [Front-End Gui](https://github.com/sitmun/sitmun-frontend-gui) is composed of a number of Angular Components and Templates based on [Angular Material](https://material.angular.io/) and [OpenLayers](https://openlayers.org/) among other libraries. This [**@sitmun/frontend-gui** package](https://github.com/sitmun/sitmun-frontend-gui/packages/105517) provides GUI components that use the Front-End Core to access to the REST API resources and configure themselves properly.

- [Front-End Core Documentation](https://sitmun.github.io/doc-frontend-core).
- [Front-End Gui Documentation](https://sitmun.github.io/doc-frontend-gui).

### Applications
Currently there are two prototype applications that integrate all these components, both for testing and as documentation/demonstration of their use. The [Territorial Application](https://github.com/sitmun/sitmun-territorial-app) provides basic GIS functionalty, and the [Administration Application](https://github.com/sitmun/sitmun-admin-app) provides basic Administration capabilities on the database of the system through the REST API.

It is expected that all SITMUN applications will be Angular web Applications that use the REST API through the @sitmun/frontend-core Angular Library. Using the @sitmun/frontend-gui Angular Library is not required at this point. If the Frontend GUI is not used, then the GUI components used must interact with the REST API through the services provided by the Frontend core. This is to ensure that different SITMUN applications can benefit from the fixes and improvements made by others and still be allowed to have a degree of freedom in choosing their GUI.

## Packages view
The following diagram shows the main packages and libraries of the system:
![](https://www.plantuml.com/plantuml/svg/bPJDQkCm4CVlUWgHdkl2qcCnSKwb96GX-m9JML67o2CXomLJ-kuxaXr7kqaMzc96u_d_valskeyGuj1P8VeJaeS0dLIkyuuqnKCShPRyzaVnrYBfE7ejNOWVJeY8aODsW2Gzg1COtKkWbkFU0mJKlH2pNwvwZDr0Zz1so4_lLn8uE9taoqj3Ph0GPEEzHGKH7TMrVDW78AEl8L67WD451BkW2j__0xqT39VLwiwj2lKszp6oaXFuLZviqNp4dqYd0h6U64_7u2XgQX_DWBcY_cXkiYuK-IM-2zBUQzh2g4F_d07xxJC3tk0J3YgWZtLTP8M9-zG1TyvDPyMkkPMH5yobL5MTY8kzQyI_kb0kwBkpw8_gZs5SE7DuhgP9g_t5zsKflmXqmLHJpcgQVZLbP5qoviQlndOuZHixw3GvMT0EFY2Ph6Pp5bz4KMkRP5z2ohyq6-VYMRUvAonrh_Yk0_7Oi-mLxujukRcND6x6S_lbBKrUtrwvU3ytVEhAbyXCd3wXix0ygU8q1VCLFWSkfhhSZeP4MkniBkuSi-OxaVyLlm40)
