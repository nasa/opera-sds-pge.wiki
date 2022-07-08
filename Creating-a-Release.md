The following are steps to create a release branch for the OPERA PGE repository that triggers the CI/CD pipeline for building, testing and deploying a release.

## Creating the Release Branch
Using a clone of the PGE repository, make sure the local revision history is up to date with the "develop" branch for the current release (currently `develop-R2`):

    git checkout develop-R2
    git pull

Create and checkout a new branch named `release/<semantic version num>`, in this example we'll be using a fictional `release/1.2.3` branch. `<semantic version num>` should follow proper semantic versioning rules (see [here](https://semver.org/)). 

    git branch release/1.2.3
    git checkout release/1.2.3

Note that the branch **must** start with `release/` in order for the CI/CD system to pick up the branch and prepare the delivery.

## Preparing the Release Branch
At this point, the any modifications needed to tailor the release branch prior to deployment should be made. At a minimum, this should entail updating the version number stored by the repository to match what was assigned for `<semantic version num>`.

The version number for the PGE repository is stored within the [_package.py](https://github.com/nasa/opera-sds-pge/blob/main/src/opera/_package.py) module within the `src/opera` directory:

```python
"""
===========
_package.py
===========
Package information for the OPERA PGE repository.
"""

__version__ = "1.2.3"
__title__ = "opera-sds-pge"
__summary__ = "OPERA SDS Product Generation Executable (PGE) Repository"
__uri__ = "https://github.com/nasa/opera-sds-pge"
__author__ = "California Institute of Technology"
__copyright__ = f"2021-2022 {__author__}"
```

Update the `__version__` field, then commit the changes with a message about the version change:

    git add src/opera/_package.py
    git commit -m "Rolled version number to 1.2.3"

Once all required updates have been made to the release branch, create a release tag and push both the branch and the tag to `origin`:

    git push --set-upstream origin release/1.2.3
    git tag 1.2.3
    git push origin refs/tags/1.2.3

Once the branch is pushed to `origin`, the CI system should detect the new release branch and kick off the build-test-deploy pipeline for it within an hour. Consult the dashboard for the OPERA PGE CI/CD system to track the status of the pipeline.

## Create the GitHub release page
After the release branch and tag are created and pushed to `origin`, the next step is to create a release page on GitHub [here](https://github.com/nasa/opera-sds-pge/releases/new).

Select the tag created and pushed earlier from the drop down, and give the release an appropriate title and description. Ensure the **"Auto-generate release notes"** button is selected to add change notes based on commit history for the release. If the release is an Engineering Release (ER), makes sure the **"This is a pre-release"** box is checked.

## Merge the release branch back into the develop or main branch
Once the release page is complete, and the release branch has passed all pipeline steps of the CI/CD system, any changes made to the release branch should be merged back into the develop branch (for Engineering Releases or Release Candidates) or the main branch (for formal releases) . This can be accomplished by opening a Pull Request for the release branch. These PR's are typically merged immediately since the changes are usually trivial. If more complicated updates were made, feel free to request reviews from OPERA PGE developers.

## Updating a released branch
Usually, once a release has been pushed to `origin` and tagged, there should be no further changes to the commit history for that branch. In circumstances where changes or fixes are required, ensure that all commits are pushed to the release branch on `origin`, and that the release tag is reset to the new `HEAD` commit.

    git tag -f -a 1.2.3 HEAD
    git push -f origin refs/tags/1.2.3
