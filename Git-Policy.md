This page isn't intended to be an exercise in bureaucracy, but it is good to have some base policies that everyone should adhere to. 

Terminology
---
Some is general Git terminology, some is internal team usage.

* HEAD : the current branch and revision of your repository
* Origin / GitHub : the remote Git repository on GitHub
* Pushed up : having your changes (on whatever branch) up on Origin. Ex: "Have you pushed up the new parser stuff?"
* Pulling changes : getting someone else's changes and merging them into your branch,
* Merge : the best thing about Git. 
* Fast-Forward : a special kind of merge where you merge with a branch that is directly upstream of HEAD. In this case, Git simply moves your branch pointer forward. These are the cleanest merges around.

Workflow
---
In general, the typical workflow should be as follows:

1. (If needed) checkout the branch you're working on:
  * `git checkout coolfeature`
* grab the latest changes
 * <code>git fetch origin</code>
* make sure your work branches are synched with the main branches
 * <code>git merge origin/development</code>
* code, code, code...
* push up your work frequently
 * <code>git push origin coolfeature</code>

This seems a bit excessive, but is quite easy to follow. This cycle ensures that you never stray from the main branches. And the less you drift, the easier it is to stay up to date. Another advantage is that this
makes it very easy for a maintainer to pull your changes into the main branches.


Branches
---
It is good to  have a list of what's going in the in the various branches in the project.  If you start a new branch or branch prefix, please record it in this file.

### Basic Naming Philosophy
There should be two groups of things at the "top-level" for branch naming:

* **"Bare" branches**

  These are branches where their names are simple and unstructured.
  There are two use categories for this:

  * The `master`, `release`, `development`, `test` group of branches.  (Note that `release` is intended to be a transient branch, and won't always be present.)
  * Feature branches.

  Please chat with @joey-coleman before creating a bare branch.

* **"Folder" branches**

  These branch names have structure: the first part acts as a prefix to allow for grouping.

  * The personal branch prefixes, which are a person's initials followed by a `/` then some further descriptor.
  * Complex feature or sub-project branches, such as those for `vdmj`, `symphony`, etc.

  Note that you cannot create just the prefix: you actually have to create a branch like `jwc/main` that uses the prefix.

Branches should be named in lowercase with no spaces. Dash (-) is the preferred separator. All branches must adhere to this naming scheme — we will chase cases that break convention. Branches with a personal prefix may use any name after the prefix, however, please avoid transitions such as `jwc/thing` to `jwc/thing/subthing` as this will cause general annoyance.  Git does *not* allow you to have a folder branch and a leaf branch with the same name, so the two branch names mentioned in the last sentence are mutually exclusive. 



### Primary Branches

This is the the main set of branches. These branches are fixed and used for daily builds, releases, etc. You
should NOT commit work to these branches (except `test`). If you have interesting stuff you want pulled into a main branch, contact the owner and he will pull your changes.

| Branch Name        | Owner           | Notes |
|--------------------|-----------------|-------|
| `HEAD`             | @joey-coleman   | Special reference branch, points to `master`
| `master`           | @joey-coleman   | Main Overture branch
| `release`          | @joey-coleman   | Transient branch used for staging releases before moving master forward
| `development`      | @joey-coleman   | Main development branch
| `test`             | (@joey-coleman) | Open branch to allow ad hoc builds; branch must always merge forward; highly unstable



### Feature Branches

These branches track ongoing large projects. These branches should only exists as long as the feature is being actively developed. Afterwards, they are pulled into a main branch and deleted (remember to remove them from the table). Multiple people work on these branches so you should should make sure that you never push up work that breaks the build. It should always compile and pass all tests

| Branch Name         | Owner           | Notes |
|---------------------|-----------------|-------|
| `cpusleep`          | @peter-wvj      | CPU sleep feature in VDM-RT
| `docs`              | @pglvdm         | Documentation for the Overture Tool
| `newpog`            | @ldcouto        | New AST-based POG development



### User Branch Prefixes

A user branch is the playground of its owner. There are no guarantees that a personal branch is stable or even compiling. We record them here only so we so that we know who to get in touch with. Two guidelines:

1. Do not commit to or otherwise make changes to branches with someone else's prefix.
2. Merge from `development` frequently.

| Branch Prefix | Owner |
|---------------|-------|
|`cbn/`         | @clausbn
|`his/`         | @ishihiro
|`jwc/`         | @joey-coleman
|`kel/`         | @lausdahl
|`ldc/`         | @ldcouto
|`ncb/`         | @nickbattle
|`pvj/`         | @peter-wvj
|`swo/`         | @sunewolff
|`mve/`         | @nlmave



## VDMJ Branches

Essentially we're archiving the set of branches based on Nick Battle's VDMJ core; the main Overture codebase has restructured into a new AST (and the visitors over the AST incorporate VDMJ code, but don't use the VDMJ AST).  While we shake out the last bugs in the new codebase, and while Nick transitions, we're using the `vdmj/` branch prefix to track changes in the VDMJ code.  Eventually we exect this to move into the `overturetool/cold-storage` repository.

| Branch Name        | Owner         | Notes |
|--------------------|---------------|-------|
| `vdmj/master`      | @joey-coleman | v1.2.x/VDMJ+Overture master branch
| `vdmj/development` | @nickbattle   | Final development on the VDMJ+Overture codebase



## Project Tracking Branches

These track the precise version of Overture that other platforms –Symphony and Crescendo– are using.

| Branch Prefix | Owner         | Notes |
|---------------|---------------|-------|
| `symphony/`   | @joey-coleman | Tracking branch for COMPASS/Symphony
| `crescendo/`  | @lausdahl     | Tracking branch for DESTECS/Crescendo


Misc.
---
* Do NOT push up your tags
* Branching is great! Branch as often as you want and need.
* Git has a local repository. Take advantage of this by committing frequently. Multiple small commits are easier for others to work with than a single big one.
* Watch out for line endings! Try to avoid committing files with CRLF terminators. In theory, this should be taken care of automatically by our Git settings but it pops up occasionally .
* Once a personal branch is no longer being used for anything, delete it on the remote.
* Once a feature branch is no longer being used for anything, contact the release manger so he can coordinate its removal.
* Be sure to configure your git installation with a name and email so your commits are properly identified.
* The repository history is public. Keep your messages and branch names civil.
* Write meaningful commit messages. "changed method X" is not a meaningful message. Anything that is obvious from the commit diff is not a meaningful message.
* If your commit fixes an issue, reference the issue in the commit with `#[issue number]`
* Remember, commits are local. You need to push up your changes for the rest of us to have access to them.