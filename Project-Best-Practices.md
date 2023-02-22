# Contributing to the Project
> This section explains the process to follow when contributing work to the project.

## Rules
* No submitting to main
* All **commits** should track to an **issue**
* **Pull requests** should have reviewers

## Working Branch Conventions
Working branch naming is onely loosely defined.  Generally it should include your initials and a reference to the feature or milestone you're working on. 

**Example:** `jg-refamiliarizaton` or `jg-event-system`

## Issue - Commit - PR - Review - Merge
This is the process we should follow whenever contributing work to the project.
1.  **Issue**: We should start with an issue that outlines what the work is addressing. A good issue should be **assigned**, have an appropriate **label**, tied to the Cat Box **project**, and be assigned to a **milestone**.
1. **Commit**: Commits should reference the issue that they contribut to. This can be done with text like `Fix for issue #3`. Text with the #[IssueNumber] will automatically link in GitHub.
1. **Pull Request**: Once all work commits for a particular issue are in, create a **pull request** to merge your work back into main.  This should also reference the **issue** as outlined above as well as provide any other needed context, potential risks, etc.
1. **Review**:  All **pull requests** require a review before **merge** to main. Don't self reslove your PR unless you're certain there will be no wake, ping the Discord for a reviewer instead.
1. **Merge**: Once a **pull request** is approved by a reviewer, you or the reviewer should merge the **pull request**, close the **issue**, and ping the discord to notify folks of the update to main.

# GitHub Project Structure
> This section explains the project structure in GitHub 

## GitHub Project
This project will be entirely managed from the GitHubs internal Project system.  The project is available [here](https://github.com/orgs/PlayDieRepeat/projects/1).

### Project Views
The project contains a number of views to look at currently backlogged Issues.
- **Milestone Kanban**: Each Milestone has a kanban view with everyones open issues assigned to that milestone.
- **Contributor Issues Table**: Each contributor has a table of issues, opened and closed, sorted by status.
- **Unassigned Issues Table**: This table lists all issues that havent been assigned to a contributor.

Ping the Discord if there's new views that would be useful for keeping tack of work.

## Project Components
Github Projects are split into a number of components for tracking working.

### Wiki
We'll utilize the GitHub wiki, the one you're looking at right now, for the majority of project documentation.  Documentation is done in markdown so should be pretty flexible.  We can reevaluate the need for any outside documentation as it comes up.

### Milestones
These are high level goals for the project and we'll continue to create and update these as we go along.  All milestones should have a due date (*which is flexible, don't worry*).  Any issues should track to a milestone, but multiple milestones can be worked on simultaneously.

**Current Milestones**:
* **Refamiliarization**: This is about taking time to get familiar with the project as it currently exists, the code, and Unity as a whole. This is also a good time to gather documentation about these things and just get the lay of hte land.
* **First Pass Refactor**: There's a lot of code cleanup to do from what was a pretty hacky game jam prototype.  The idea here is to take the existing code and systems and make them more extensible and robust so that we're not building on a shakey foundation.  Ideally, we're not adding new systems here, just making the existing ones better and cleaner.

### Issues
`TODO`


### Pull Requests
`TODO`


# Coding Style & Standards
> A breakdown of our coding style and standards for Unity Scripts
`TODO`


# Project Folder Structure
> Breakdown of the project folder structure I used on a previous project.  We can make changes as necessary throughout development, but I thought it would be useful to start us out with a basic framework.

#### 0_Scenes
 - Scenes are stored in this folder
 - Subfolders exist for each scene for scene specifc resources like terrain
 - A shared subfolder exists for scene specific resources that are used in multiple scenes.
#### 1_Scripts
 - C# Scripts are stored here
 - Subfolders should be used for breaking up code by namespace
#### 2_Game
 - Game Design resources are stored here, primarily prefabs
 - Subfolders should be created for different prefab types (eg. characters, weapons, etc)
 - A Core subfolder exists for things like main Camera, Directional light, etc.
#### 3_UI
 - UI elements are stored here, primarily prefabs
 - Subfolders should be created for different elemtns of UI (eg. menus, healthbars, etc)
#### 4_Art
 - Visual art components are stored here
 - Subfolders exist for textures, materials, shaders, and models
#### 5_Audio
 - All audio components are stored here
 - Subfolders exist for sound FX, music, and voice over.