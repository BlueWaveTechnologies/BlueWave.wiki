# How to create a release 
I ran git push --delete origin v1.0.0 & git tag -d v1.0.0  and deleted the release from the release page manually. We can't use git to delete releases, only tags.

## Creating a new release
Steps for creating a release include:
- Switching to the branch to build the release from
- Triggering Github Actions 

### switch to the branch you would like to build a release from
- `` git switch branch_name``

Example: ``git switch master``

### trigger GitHub Actions to build the release 
- create & push a tag via Git - using the version number as a tag name
Example: ```git tag v1.0.0 & git push origin v1.0.0```

Note: The release should show up in the releases page in 3-4 minutes if there have been no build errors in GitHub Actions. (This time is needed to build/pack the release)
You can view the steps of the release build in the GitHub repository actions tab https://github.com/BlueWaveTechnologies/BlueWave/actions
And collect releases from https://github.com/BlueWaveTechnologies/BlueWave/releases

## Deleting a release
Steps for deleting a release include:
- Delete local & remote tags
- Delete release from release page

Note: the git command line doesn't have permissions to delete releases, only tags, so releases must be deleted manually from the releases page.

### Deleting local & remote tags 
- Run the following command to update your local Git to update the list of current remote tags ``git fetch``
- Run the following command with your parameters to delete tag from remote repository ``git push --delete origin <tag_name>`` 
- Run the following command with your parameters to delete tag from local repository ``git tag -d <tag_name>`` 

Example: ``git fetch & git push --delete origin v1.0.0 & git tag -d v1.0.0``

### Deleting releases from Release page
- Click trash can symbol next to the release on this page https://github.com/BlueWaveTechnologies/BlueWave/releases
Note: The GitHub user account used to delete Releases must have repository permissions to do so. If the trash can symbol is missing then the permissions would need to be added to be able to delete releases.

![image](https://user-images.githubusercontent.com/81474566/158671895-7c0ebacc-1b2c-4afb-a82e-01b3c9c58486.png)


