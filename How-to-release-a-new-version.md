1.  Change the version numbers and version name in [gradle.properties] (https://github.com/anathema/anathema/blob/master/gradle.properties)
2.  Delete the contents of your anathema/build directory
3.  Run `gradlew clean buildZip` to create the system independent distribution.
4.  Run `gradlew buildWindowsInstaller` for the Windows installer
5.  Run `gradlew -b macApplication.gradle buildMacApplication` and
6.  `gradlew -b macDmg.gradle buildDmgOnMacOS` to create the Mac .dmg.
7.  Post all 3 releases to sourceforge in a new version folder (example: Anathema 4.2.0 Whitewall)
8. Tag all releases properly on sourceforge (descriptions and OS checkboxes)
9. Run `git tag -a vA.b.c -mVersion A.b.c` to tag the version and 
10. `git push --tags` to publish the tag to the main repository.  

Afterwards, you may want to 
* Create a forum post advertising the new version on the [white wolf forums](http://forums.white-wolf.com/default.aspx?g=topics&f=17).
* Create a new post on [anathema.github.com](http://anathema.github.com) describing some of the salient features of the new release.  
* Announce the release on our [Google+ page](https://plus.google.com/100081329725550540811/posts).
* Mention the release at [RPG.net](http://forum.rpg.net/showthread.php?153145-Exalted-Character-Generator-Opensource-Project-Thread).
* Tell the folk at [RPdom.com](http://www.rpdom.com/threads/anathema-4-0.51341) about it.