## Why a convention for the branches ?

DocDoku PLM is an Open Source project. So everyone can create a branch and push modifications on this project. 
To be able to keep the repository clear and understandable to everyone, we introduce a convention for the branches.

## master

This is the main branch containing all the tested modifications and approved features.

## dev

This branch is used for the current developments.

## public-cloud

This branch is used to have a daily version of the code for our online demonstration.

## feature-

if you need to create a new branch to implement a new feature, create it with the prefix "feature-" and then the name of this feature. When the feature will be ready, this branch will be merge with dev

## hotfix-

if you need to create a new branch to fix in emergency a bug, create it with the prefix "hotfix-" and then the name of this bug. When the bug will be fixed, this branch will be merge with dev

## release-

If you need to create a new branch to do a release, create it with the prefix "release-" and then the number of the release.