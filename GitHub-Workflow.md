## Git Branches 

The following is a summary of the GitHub workflow to be followed during development of panda, it is a slight modification of what is describe [here](http://nvie.com/posts/a-successful-git-branching-model/). 

### Main branches

These branches have an infinite lifetime:

* main
* develop

We consider **origin/master** to be the main branch where the source code of HEAD always reflects a production-ready state.

We consider **origin/develop** to be the main branch where the source code of HEAD always reflects a state with the latest delivered development changes for the next release.

When the source code in the **develop** branch reaches a stable point and is ready to be released, all of the changes should be merged back into **master** somehow and then tagged with a release number. How this is done in detail will be discussed further on.

### Supporting branches

These branches have a limited lifetime. They aid in parallel development between team members, ease tracking of features, prepare for production releases and to assist in quickly fixing live production problems:

* Feature branches - Are used to develop new features for the upcoming or a distant future release.
* Release branches - Support preparation of a new production release.
* Hotfix branches - They arise from the necessity to act immediately upon an undesired state of a live production version.

### Creating a feature branch

When starting work on a new feature, branch off from the develop branch.

`$ git checkout -b myfeature develop`

### Incorporating a finished feature on develop 

Finished features may be merged into the develop branch to definitely add them to the upcoming release:

`$ git checkout develop`
> Switched to branch 'develop'

`$ git merge --no-ff myfeature`
> Updating ea1b82a..05e9557

`$ git branch -d myfeature`
> Deleted branch myfeature (was 05e9557)

`$ git push origin develop`

### Naming conventions

Our branch structure will be as follows:

* master
* develop
* staging

All feature branches should adopt a prefix _feature/_followed by the branch or feature name:

> feature/api-endpoints

All Hot Fix branches should adopt a prefix _hotfix-_ followed by issue number:

> hotfix-`<issues-number>`

### Commit Messeges

You can tag your commits to Tracker stories. The syntax for your commit message is pretty simple. Add the following at the end of your commit message:

> [(Finishes|Fixes|Delivers) #TRACKER_STORY_ID]

So, for example if you just fixed a CSS bug for story `#109683950`, your commit might look like this:
`<The commit message>[...]`

> CSS bug fixed [Finishes #109683950]