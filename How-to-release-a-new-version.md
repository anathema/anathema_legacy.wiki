1. Change the version numbers and version name in [gradle.properties]((https://github.com/anathema/anathema/blob/master/gradle.properties)
2. Run ``gradlew clean release`` to do a clean build of all files and generate release artifacts
3. Post all 3 releases and the ``readme.md`` to sourceforge in a new version folder (example: Anathema 4.2.0 Whitewall) [Requires release manger status on sourceforge.net/projects/anathema]
4. Tag all releases properly on sourceforge (descriptions and OS checkboxes) [Requires release manager status on sourceforge.net/projects/anathema]
5. Run ``git tag -a vA.b.c -mVersion A.b.c`` to tag the version on github [Requires contributor status on github.com/anathema]
6. Run ``git push --tags`` to publish the tag to the main repository [Requires contributor status on github.com/anathema]

Afterwards, you may want to 
* Create a forum post advertising the new version on the [white wolf forums](http://forums.white-wolf.com/default.aspx?g=topics&f=17).
* Create a new post on [anathema.github.com](http://anathema.github.com) describing some of the salient features of the new release.  
* Announce the release on our [Google+ page](https://plus.google.com/100081329725550540811/posts).
* Mention the release at [RPG.net](http://forum.rpg.net/showthread.php?153145-Exalted-Character-Generator-Opensource-Project-Thread).
* Tell the folk at [RPdom.com](http://www.rpdom.com/threads/anathema-4-0.51341) about it.