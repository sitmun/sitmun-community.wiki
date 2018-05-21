# Project Boards
There is a [project board associated to the SITMUN community in GitHub](https://github.com/orgs/sitmun/projects/1) which is used, in general, for cross-cutting concerns. These are things related to policies and tools that affect, or may affect, several repositories. For instance, changes in the configuration in the build tools, developing a new versioning scheme, or configuring a new static code analyzer are tasks that can be managed in this project board.

Applications and plugins will typically have their own project boards too, associated to their repositories.

## Repository boards
Repository boards will have four columns: **Backlog**, **To do**, **In progress** and **Done**. The backlog column will be automated so "all newly added issues and pull requests" are moved here. The to do column will not be automated. The automation in the In progress column will move to it "all reopened issues and pull requests". Finally, the Done column automation will move "all closed issues", "all merged pull requests" "all closed, unmerged pull requests" to that column 

This organization is very similar the Kanban template provided by GitHub, with two differences: there is an extra column "Backlog", and it is that column the one which is automated like the "To do" column in the Kanban template. This provides us with the possibility to differentiate tasks which are only proposed (Backlog column) as opposed to tasks that will be done (To do).

# Issues

# Agile task management
This project understands that there is not such a thing as *the* Scrum process (much less *the* Kanban process). Each team and project must develop their own approximations to these agile methods. We will start with the essential elements of Scrum and Kanban (Scrumban if you like), knowing in advance that they will have to be adapted as the project goes on. 

Taking this into consideration, here is how the main Scrum/Kanban artifacts will be implemented with the tools provided by Github for the repository boards:

- **Product Backlog:** issues which are not opened and not assigned neither to a milestone nor to a person are the product backlog items. These items may be estimated and prioritized (**TO-DO: decide if and how to express that in the issues**).
- **Sprints / Milestones:** although we will not be having Scrum sprints (they are too rigid for a project like this, where the rate of development will be variable), it is good to have some short-term (or medium-term) objectives. We will be using milestones for this. Issues assigned to a milestone can be considered part of that "sprint" backlog.
- **Sprint/Project Board**: we will not be having sprint boards. We will have a project board (the one assigned to the repository in GitHub), which is closer to Kanban than to Scrum. These are the repository boards described above.


# General process