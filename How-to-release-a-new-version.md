1. Run `gradlew version` to change the version number and name (this command cannot be chained together with other commands).
2. Run `gradlew clean release tag upload` to do a clean build of all release artifacts, tag the release on github, and upload the release artifacts to sourceforge.
3. Set download descriptions and OS checkboxes for the new files on sourceforge

##### Notes
- `tag` and `version` require contributor status on [github.com/anathema](http://github.com/anathema)
- `upload` and the ability to set download descriptions and OS checkboxes requires release manager status on [sourceforge.net/projects/anathema](http://sourceforge.net/projects/anathema)
- `tag` uses your git repository's `origin` login url, and will prompt you for any necessary credentials.  If your `origin` is a forked copy, you will have to manually push your tags to anathema. (Assuming anathema is your `upstream` remote, then: `git push upstream --tags`)
- `upload` uses ssh key-auth and will prompt you for any necessary credentials.  [Here](https://sourceforge.net/account/ssh) is where you can set your key on sourceforge.

### Advertising the Release
* Create a forum post advertising the new version on the [white wolf forums](http://forums.white-wolf.com/default.aspx?g=topics&f=17).
* Create a new post on [anathema.github.com](http://anathema.github.com) describing some of the salient features of the new release.  
* Announce the release on our [Google+ page](https://plus.google.com/100081329725550540811/posts).
* Mention the release at [RPG.net](http://forum.rpg.net/showthread.php?153145-Exalted-Character-Generator-Opensource-Project-Thread).
* Tell the folk at [RPdom.com](http://www.rpdom.com/threads/anathema-4-0.51341) about it.