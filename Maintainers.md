This section is for maintainers of the project.

### Creating a Release

* Make sure you have a milestone named after the release e.g. `1.0.0`, and all **closed** issues for the release are linked to the github milestone. Furthermore, the issues should have a label on them.
* Checkout a branch with the name of the release `git checkout -b release-1.0.0`.
* Run `.\build.ps1 -Target Pre-Release`.
* Run `git tag -a "1.0.0" -m "1.0.0"`.
* Run `git push origin "1.0.0"`.
* Go to github and publish the release notes.