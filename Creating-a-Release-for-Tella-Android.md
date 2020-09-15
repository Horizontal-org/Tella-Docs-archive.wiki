# Release Management


## Pre-Release

1. Open a **Release Tella-Android <major#>.<minor#>.<patch#>** project to track release-related activity.
   This is to ensure transparency throughout the process. 

1. Work with the Communications team to prepare a pre-release announcement that will be shared on social media platform 
   (website, Twitter, etc.) 

1. Create a release branch.

   For a regular release, create a release branch off of `develop`:

     ```
     git checkout develop
     git checkout -b release/<major>.<minor>.0
     ```

1. For each release candidate, update the version and log.

   a. Collect a list of important changes for the release, including
      GitHub issues or Pull Requests for changes. 

 
   b. Add, commit, and push the branch::
 
     ```
      git push origin release/<major>.<minor>.<patch>
     ```
   
1. Write a test plan that focuses on the new functionality introduced in the release. Post for feedback and make changes based on suggestions from the community. Once ready, publish the test plan in the `wiki` and link to it in the **Release Tella-Android <major#>.<minor#>.<patch#>** project.



## Release Process
---------------

1. Prepare the final release commit and tag. Do not push the tag file.

1. Make the signed tag:
    
    ```
    git tag < 1.x.y.tag > .git/refs/tags/1.x.y
    ```

1. Verify the signed tag:
 
   ```
   git tag -v 1.x.y
   ```

1. Push the signed tag::
   
   ```   
   git push origin 1.x.y
   ```
1. Create a `release` on GitHub with a brief summary of the changes in this release.
1. Make sure that release notes are written and posted in GitHub.
1. Ensure that the release is announced from the Tella website and Twitter account.



### Resources
* https://docs.github.com/en/github/administering-a-repository/managing-releases-in-a-repository
