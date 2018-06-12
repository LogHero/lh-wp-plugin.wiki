### Release Steps

We are following the Gitflow Workflow as described [here](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow). Before releasing a new version of this plugin, create a new release branch for review and testing:
```
git flow release start <release-version>
```
This will create a new branch `release/<release-version>`. Increase version numbers and client id in the [plugin main file](https://github.com/atript/lh-wp-plugin/blob/develop/loghero/loghero.php) and the **TODO readme.txt**. Create a change log with the most important changes on the plugin.

Create a new pull request for review with base branch `master`. After this pull request is approved, merge into master and **TODO tag the current HEAD with the release version**:

### Useful links

* [Upload with SVN](https://developer.wordpress.org/plugins/wordpress-org/how-to-use-subversion/)
* [How Plugin Assets Work](https://developer.wordpress.org/plugins/wordpress-org/plugin-assets/)
* [How readme.txt Works](https://developer.wordpress.org/plugins/wordpress-org/how-your-readme-txt-works/)
