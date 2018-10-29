# Project Boards
There is a [project board associated to the SITMUN community in GitHub](https://github.com/orgs/sitmun/projects/1) which is used, in general, for cross-cutting concerns. These are things related to policies and tools that affect, or may affect, several repositories. For instance, changes in the configuration in the build tools, developing a new versioning scheme, or configuring a new static code analyzer are tasks that can be managed in this project board.

Applications and plugins will typically have their own project boards too, associated to their repositories.

# Repository boards
Every repository will have its own project board. Create it with the same name as the repository to make it easier to assign issues to the right project.

Repository boards will have four columns: **Backlog**, **To do**, **In progress** and **Done**. The backlog column will be automated so "all newly added issues and pull requests" are moved here. The to do column will not be automated. The automation in the In progress column will move to it "all reopened issues and pull requests". Finally, the Done column automation will move "all closed issues", "all merged pull requests" "all closed, unmerged pull requests" to that column 

This organization is very similar the Kanban template provided by GitHub, with two differences: there is an extra column "Backlog", and it is that column the one which is automated like the "To do" column in the Kanban template. This provides us with the possibility to differentiate tasks which are only proposed (Backlog column) as opposed to tasks that will be done (To do).

# Agile task management
We understand that there is not such a thing as *the* Scrum process (much less *the* Kanban process). Each team and project must develop their own approximations to these agile methods. We will start with the essential elements of Scrum and Kanban (Scrumban if you like), knowing in advance that they will have to be adapted as the project goes on. 

Taking this into consideration, here is how the main Scrum/Kanban artifacts will be implemented with the tools provided by Github for the repository boards:

- **Product Backlog:** issues associated to a project which are open but not assigned neither to a milestone nor to a person are the product backlog items. These items may be estimated and prioritized.
&#x1F534;**TO-DO: decide if and how to express that in the issues**&#x1F534;
* **Create product backlog items**: to add items to the product backlog for new functionalities (e.g. user stories), bug fixes, and other tasks, if you know to which application or plugin they belong, go to the issues of the repository of the application or plugin, and create a new issue. Associate it with the project (it should be named as the repository), but do not assign it to any developer nor to a milestone.
    * If you do not know the right application or plugin, go to the [community repository](https://github.com/sitmun/community), create the issue there and assign it the community project so it appears in the Backlog column of [that project board](https://github.com/orgs/sitmun/projects/1).
    * A responsible should check the Backlog column of the community project board, and move those issues that belong to an application or plugin to those repositories.
- **Sprints / Milestones:** although we will not be having timeboxed and all the same length Scrum sprints (they are too rigid for a project like this, where the rate of development will be variable), it is good to have some short-term (or medium-term) objectives. We will be using milestones for this. Issues which are open and assigned to a milestone can be considered part of that sprint backlog. Milestones will be simply named `Mi`, where i is a correlative number (i.e. M1, M2...).
- **Sprint / Project Board**: we will not be having sprint boards. We will have a project board (the one assigned to the repository in GitHub), which is closer to Kanban than to Scrum. These are the repository boards described above.
* **Sprint / milestone planning**: create a milestone in the application or plugin repository. Give it a due date, unless there is a better way to determine if that milestone is finished. Select items from the product backlog and assign them to the milestone.
* **Sprint execution**: assign open issues with a milestone to some developer and move it to the "In progress" column. When an issue is finished, close it (it will move automatically to the Done column of the board). 
When the sprint is finished, close the milestone. An issue, generally a feature or a bug fix, is finished if, both:
    * It is accepted by one of the spokespersons (see <https://github.com/sitmun/community/wiki/Agile-Process#roles>).
    * It passes the quality checks described in the [definition of done](https://github.com/sitmun/community/wiki/Definition-of-Done).
 
Remember that, generally speaking, the project boards of the repositories provide a view on the issues created for that repository plus, maybe, some additional cards. They are not a totally different artifact, they are just a different way to show the status of the issues.
