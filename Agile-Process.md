# Roles

It is crucial to have **someone who represents the interest of the clients, users, and other stakeholders**, who is easily accessible and who is able to take decisions. The longer it takes to solve the many small and not so small doubts that the developers may have, the less agile the process will be. This role is called the "product owner" in Scrum and the "customer", or sometimes "on site customer", in extreme programming. For this project we have chosen the term **spokesperson**, to emphasize that the product development is currently funded by, and designed for, a network of participants. There may be several spokespersons, but they should be coordinated and at least one of them should always be accessible. The current spokespersons and the preferred ways to contact them should always be in the [governance and roles](https://github.com/sitmun/community/wiki/Governance) section of this wiki. Besides this, they should also be monitoring regularly the Gitter of the project, both the [lobby](https://gitter.im/Sitmun/Lobby) and the [private](https://gitter.im/Sitmun/Privado) rooms.

The other essential role is the development team (e.g. the Scrum team). In a project like this one, with developers spatially distributed and not many chances that a long-lived development team will ever exist, it is not easy to form and keep proper agile teams. Take thus the next proposal just as an initial way to organize the developers and not as a constraint, and expect changes as soon as the project grows and evolves:

* **Core development team**. Besides contributing to the development and maintenance of the main structures of the system (core architecture and frameworks, data models, APIs...), they must also be responsible for the build infrastructure, quality controls etc. Only developers with at least some experience in the project should be in this team. They have write access to the code repositories. They will review the pull requests made by the development team.

* **Development team**. This is composed by the developers which are being paid for working in the project, as well as for other developers who have made enough contributions in the past. They should be allowed to have a great deal of autonomy as long as they follow the procedures and quality tests established. However, they will not have write access to the respositories, and their contributions will have to be integrated via pull requests which be reviewed by someone in the core development team.

* **Other contributors**. As the project grows, there may be some developers that make some small, not frequent contributions to the project. They will typically contact the project via the issues or the Gitter rooms, and their contributions will be proposed via pull requests and reviewed before they are accepted. Proper procedures may be needed to be defined if this becomes frequent.

The core team and the development team should be kept updated in the [governance and roles](https://github.com/sitmun/community/wiki/Governance) page.

# Backlogs, boards and task management
Task management is described in detail [on its own page](https://github.com/sitmun/community/wiki/Task-Management) in the wiki. As a quick summary, the current process follows a mix of Scrum and Kanban ideas. There is a project board with cross-cutting concerns, and a board for every application and plugin in development. The boards for applications and plugins are automated and connected to the issue tracker, so they are generally managed from there. The project board is essentially not automated, and the cards that represent the tasks will be processed by hand.

# Release planning
At this moment, we lack much of the information required (e.g. budget availability) to take many decisions regarding the release planning. However, we can provide a number of guidelines:

* An **agile release plan** should provide a high level view of the dates of the next releases of the product, and the features that should be done for those releases. The agile principles are usually best applied if there is some flexibility with the features while keeping strict release dates. It is also possible to be more strict with the features and more flexible with the dates, although this is less agile. As a reminder, no flexibility means no agility. 
* The time between releases is something to be decided. Between 3 and 6 months seems a good starting point, although they could be shorter as the project advances.
* **Releases will be divided in several milestones**. Each milestone will be completed in an iteration (sprint) of the project. These iterations will not be strictly timeboxed (i.e. there will not be a strict end date) because the characteristics of the project make it very difficult to enforce this. However, they should have a target date, and adding new issues (tasks) to a milestone in the middle of its sprint should be done with care. Milestones will be named with a code with a correlative number M1, M2... M10, M11... plus a short description of the objectives of that milestone.
    * Milestones in GitHub are associated to repositories. As many milestones will include features that have to be developed in different repositories, the milestones will have to be created in all those repositories (with the same name in each of them).
    * At this point it is not clear how long the sprints for each milestone should be (again, not strictly timeboxed, but there must be a certain target date). A month, or even 6 weeks, may be a good starting point.

# Milestone (sprint) planning


# Inspection, adaption and continuous improvement

# Tools