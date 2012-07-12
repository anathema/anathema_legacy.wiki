> Windows users, please note that you *must* run these scripts from the git bash.

1. Change the version numbers and version name in [gradle.properties]((https://github.com/anathema/anathema/blob/master/gradle.properties)
2. Run ``gradlew clean release tag upload`` to do a clean build of all release artifacts, tag the release on github, and upload the release artifacts to sourceforge. [Requires contributor status on github.com/anathema and release manager status on sourceforge.net/projects/anathema]
3. Tag all releases properly on sourceforge (descriptions and OS checkboxes) [Requires release manager status on sourceforge.net/projects/anathema]

Afterwards, you may want to 
* Create a forum post advertising the new version on the [white wolf forums](http://forums.white-wolf.com/default.aspx?g=topics&f=17).
* Create a new post on [anathema.github.com](http://anathema.github.com) describing some of the salient features of the new release.  
* Announce the release on our [Google+ page](https://plus.google.com/100081329725550540811/posts).
* Mention the release at [RPG.net](http://forum.rpg.net/showthread.php?153145-Exalted-Character-Generator-Opensource-Project-Thread).
* Tell the folk at [RPdom.com](http://www.rpdom.com/threads/anathema-4-0.51341) about it.