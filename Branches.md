Branches in this repo follow this format (except master):

`<version>-<type>`

or

`<version>-<feature/bugfix>-<name>`

Here is an explanation of them

### `<version>-<type>`

`<version>` is one of the MC versions (e.g. 1.9, 1.8.9, 1.10).

`<type>` is one of:
* stable -- this is released, and is still being developed for
* unstable -- this is not released, or in beta, and is being actively developed on
* legacy -- this is released, but is not worked on any more

### `<version>-<feature/bugfix>-<name>`

`<version>` is the same as above

`<feature/bugfix>` is one of:
* feature -- a new feature, if the feature is small enough, and is done in one commit, this may be done directly to the unstable branch
* bugfix -- a large enough bugfix to warrant a branch, i.e. it needs more than one commit to fix

`<name>` is the name of the feature or bugfix. For features, it is the name of the features, replacing spaces with hyphens, and for bugfixes, it is the number of the bugfix in the issues page.