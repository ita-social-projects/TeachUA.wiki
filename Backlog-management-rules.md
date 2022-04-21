# Definitions

## Project boards
[BA board](https://github.com/ita-social-projects/TeachUA/projects/5) is a board for BAs. The purpose is to conduct work flow, understand which user stories the team is working on, track its completeness and status.

[Backlog board](https://github.com/ita-social-projects/TeachUA/projects/2) is a board for the development team. Allows to track development process

## Issue Entities

[Epic list](https://github.com/ita-social-projects/TeachUA/issues/1349#issue-1199902236)   is a general epic which comprise the list of epics to be implemented. Already has been created, added to the ‘BA board’ on the top of the desk ‘To Do’. Shouldn’t be moved and deleted. BA of the project or another responsible person should update the epic list: add new epics, mark as completed once the epic has been implemented.

[Epics](https://github.com/ita-social-projects/TeachUA/issues?q=is%3Aissue+is%3Aopen+label%3AEpic++NOT+%22Epic+list%22+) contain combination of related features for requested functionality. Epic should be tagged with the "Epic" label. BA of the project or another responsible person should update the feature list: add new features, mark as completed once the feature has been implemented.

In scope of the current project, [Milestone](https://github.com/ita-social-projects/TeachUA/milestones) are used to group all issues related to the feature. Each feature has its own milestone which should be created once a new feature has been added to the project. Milestones grouping helps to track completeness of implementation of the feature.  BA of the project or another responsible person create new milestone. Each issue should be tagged with the related milestone. 

# Process flow

## Functionality request

1. Create new issue with Features listed (if needed). Epic label should be added.
2. Update [Epic list](https://github.com/ita-social-projects/TeachUA/issues/1349) with new checkbox items for Each feature.

## Features request

1. Create Milestones per features requested.
1. Create issues to implement changes as following:
* "User Story" label should be added.
* Milestone of corresponding feature should be added.
* Provide Epic link in Issue description.
* Provide Jira Link if applicable.
1. Add issue to "Elaboration" column of "BA board" project if additional design specification is required. When design details are provided move issue to "To Do" column of "BA board" project.
1. Add issue to "To Do" column of "Backlog" project when it is ready and approved for development. 

## Bug found

1. Create an issue as following:
1.1. "bug" label should be added
1.2. Milestone of related feature should be added.
1.3. Provide User story link in Issue description.
1.4. Provide Jira Link if applicable.
2. Add issue to "To Do" column of "Backlog" project.

## Issue implemented

1. Close issue.
2. Move issue to Done columns of "BA board" and "Backlog" boards.

## Feature implemented

1. Make sure that issues related to functionality are closed. This can be done through milestone tracking.
2. Mark feature in corresponding Epic.

# Issue creation rules

1. User story can't be present in two or more epics. Each user story is present only in one epic.
2. Each user story should be linked to one of the epics by providing Epic link in description (according to issue template). If there is no epic related to user story, new epic should be created and added to the common [Epic list](https://github.com/ita-social-projects/TeachUA/issues/1349).
3. Label related to issue type should be provided, e.g.: bug/User Story/Epic. Only one of the listed can be assigned to the issue.
4. Corresponding to feature Milestone should be set to issue.
5. Issue title should be defined according to name convention rules.
6. Issue should be closed when it is moved to Done.
7. Add Jira link in applicable. 
 
## Name convention rules
 
* Epic: "Epic: {Title}"
* User Story: "[{Epic Title}] - {Feature Title} - {User Story Summary}"
* Bug: "{Feature Title} - {Problem description}"

# Tips

## To create a milestone

1. Go to Issues tab and select Milestone.
![image](https://user-images.githubusercontent.com/51957186/163563442-e0ca3eeb-9fde-4c75-9fe5-76329791f254.png)

2. Select "New milestone".
![image](https://user-images.githubusercontent.com/51957186/163563720-fc569ed6-7e4a-49c1-a6b9-5146ec09f718.png)
3. In opened "New milestone" window set feature name in "Title field" and select "Create Milestone".

## Track Progress

Feature status can be tracked through corresponding Milestone:
![image](https://user-images.githubusercontent.com/51957186/163564889-0a293409-f033-47c5-83d5-4043d68545c7.png)
Also, all issues for selected milestone can be viewed:
![image](https://user-images.githubusercontent.com/51957186/163564960-c7717cbb-0ef7-4dcf-896d-2b56f0e1fc03.png)




 
