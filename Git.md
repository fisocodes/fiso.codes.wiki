## Workflow


## Branching
The base branch is named `main`. All deployments come from this branch.

All new branches **must** start in `development` and then rebased back to `development`, except for `hotfix/*` branches which must start in `main` and then rebased back to both `main` and `development`.

### Branch naming convention

All branch names except for `main` and `development` **must** have the following structure:

_SCOPE/ISSUE NUMBER_

where _SCOPE_ is always written in **lower case** and can be any of this options only:

* **feature** For new features or functionalities.
* **refactor** When files, variables, constants and/or classes must be renamed.
* **format** Setting code with standard style/format.
* **fix** For fixing not critical bugs.
* **hotfix** For fixing critical bugs.

and _ISSUE NUMBER_ is the number of project's task on GitHub.

## Committing

## Fetching and push

## Pull requests

## Mergin
