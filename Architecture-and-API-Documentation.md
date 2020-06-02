# Overview of the architecture
SITMUN design follows a web 3-tier architecture, developed with Angular as the framework on the client side (first tier, client), Spring Boot on the server side offering a REST API (second tier, web/application server) and a relational database as the third tier. The main additional library used is [OpenLayers](https://openlayers.org/)(v4.x), which provides the geographic functionality to the client components.

The following diagram shows a components view of the system, with the apps in the tier 1, the server in the tier 2 and the database in the tier 3:
![](https://www.plantuml.com/plantuml/svg/ZLHHQzim47xNhn3kInS88sDFeOHwQTAcp2JKBNieVRZOYYDgIveijmkX_tsdI-pONWODn4XttvtqVP-awzA1TLMHCrQ-IcN0Gi4JNHYjX7Ans-M2O_PRAvjB9TpE2Awjssh6c9CEKTEwYASICWGoPaNYG6MO3CAqa8g7nWGSIWuqspD-_3qtQNwd2_72hwv2bLKvsCc4yDiJT6wrSaAbkA3z5xb9pY1ldnOj8F_Awr44JbW9-R4sQsfXouVjNdwUwdSrR8Cs2HzMXa8VhCFsKLWhdVQj6ywEOctIFTJ_g8y-p_qSzDFaMyLB8zHFs0bRVd_nIPsFiCKzl46SM6aSbbn4idIx1rsAfgmvDZnOvLM6Xjw8GWVzRPgKAfgoavxPg5OP5-o6E-HGa_EHh1SvD3iks5dBf3ty8O0jqKf2jkoCXNqJbbmiQOYK3Z4U6ojLXiJsvsJu0SbhRLTmL12NQOgy6ad9B-Qp-MmwQ_KW5nvcyIEMAcTrdWjBJbXHkYugqgd8ALVuKPFyQ4OI3uBTG89C1WDg6guMWy7X9Xh9FENdsHy4AJo94HZkoSb4KDVteiITBs-d_5SKrnaw02ALLH7-hY02v2EOFoL7oR48RqGA3jPGuhetzUZIIp9SRZROv0lj85tlwVgCdr3RCHlJKu1dom9UZJ5ZFbotzQQESJSBpmXVeSc4TU0dN1_cxohbBeao6jsPux-k9ONzfmuSPALl7GhGV_AGtwz2DFHEhhru3dK9a12okKRRwLLbVm40)

An architectural goal of SITMUN is to develop a plugin-based architecture, where different end-user applications include one or more plugins, and new functionalities can be developed as independently as possible from the rest of the system. The plugins are not intended to be client-side only, and each of them may include some client-side elements, and/or some server-side elements, and/or some database elements even. This is currently still evolving, but it already has guided some basic decisions. A general basic description of how to create a SITMUN application, including the client and server sides, is currently available at <https://sitmun.github.io/doc-angular/additional-documentation/usage.html>.

## Back-end
The back-end requires a relational database as the third tier (PostgreSQL, Oracle...). The second tier, web/application server, is implemented as a [SpringBoot application](https://github.com/sitmun/sitmun-backend-core) in the [**org.sitmun.plugin.core** package](https://github.com/sitmun/sitmun-backend-core/packages/103504). This package provides the model to interact with that database and a REST API to provide HTTP access to the entities in that database as resources. Those entities define the configuration of any SITMUN application: users and roles, and the different tools, data and services that those users with those roles are allowed to use. The model implementation is a straightforward implementation of the data model as defined by previous SITMUN implementations.

- [REST API documentation](https://sitmun.github.io/doc-rest/).
- [Javadocs for the classes in the back-end](https://sitmun.github.io/doc-java/).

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