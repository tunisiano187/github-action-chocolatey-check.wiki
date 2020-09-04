# Welcome to the github-action-chocolatey-check wiki!

### Goals of this project

Create an action that will make most of the checks required before pushing a package on chocolatey

### Ideas

Check the folders for AU to avoid most errors the verifier and the validator are checking, and if possible the errors often detected by reviewers

### List of checks (Currently in mind)

* Check for variables used by ketarin ( {{ }} )
* Check if the required fields are set
* Check urls validity
* Check if the PackageSourceUrl finish by /
* Check if the <file> exists in the nuspec
* ... (To complete)

** The project is running in an ubuntu docker **
It's created as an action to allow it to be shared to other maintainers