## Release Steps
### Create Release Branch
We are following the Gitflow Workflow as described [here](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow). Before releasing a new version of this plugin, create a new release branch for review and testing:
```
git flow release start <release-version>
```
This will create a new branch `release/<release-version>`.
### Increase Version Number
Increase version numbers and client id in the [plugin globals](https://github.com/LogHero/lh-wp-plugin/blob/develop/loghero/LogHeroGlobals.php), the [plugin main file](https://github.com/atript/lh-wp-plugin/blob/develop/loghero/loghero.php) and the [readme.txt](https://github.com/LogHero/lh-wp-plugin/blob/develop/loghero/readme.txt). Create a change log with the most important changes on the plugin.
### Review
Create a new pull request for review with base branch `master`.

### Update Changelog and Upgrade Notification
Follow the recommendations from [keepachangelog](https://keepachangelog.com/en/0.3.0/).

### Upload to WordPress Plugin Directory
After this pull request is approved, clone the GitHub repository and update the `trunk` folder of the [LogHero WordPress plugin SVN repository](http://plugins.svn.wordpress.org/loghero/) with the contents of the `loghero` folder:
```
git clone --recursive -b release/<release-version> git@github.com:LogHero/lh-wp-plugin.git
cd <lh-wp-plugin-clone>/loghero/sdk/
composer install --no-dev
cp -r <lh-wp-plugin-clone>/loghero/* <wordpress-loghero-svn-checkout>/trunk/
```

If screenshots, icons or banners have changed, update the `assets` folder from the `assets` folder of the GitHub repository as well. Follow the [WordPress SVN guide](https://developer.wordpress.org/plugins/wordpress-org/how-to-use-subversion/) to commit the changes and tag a new release.

**The new plugin version is now live!!!**

### Update master Branch
After the new plugin version has been tested: Merge into master and create a new release from the **master branch** for the PHP SDK and the WordPress plugin by following the [instructions from GitHub](https://help.github.com/articles/creating-releases/).

## Useful links

* [Upload with SVN](https://developer.wordpress.org/plugins/wordpress-org/how-to-use-subversion/)
* [How Plugin Assets Work](https://developer.wordpress.org/plugins/wordpress-org/plugin-assets/)
* [How readme.txt Works](https://developer.wordpress.org/plugins/wordpress-org/how-your-readme-txt-works/)
