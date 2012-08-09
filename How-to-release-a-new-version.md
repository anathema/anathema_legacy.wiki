1. Run `gradlew version` to change the version number and name (this command cannot be chained together with other commands).
2. Run `gradlew clean publishAsFullVersion publishAsUpdate tag` to do a clean build of all release artifacts, publish the result to the server and tag the release on github.

(If you have the necessary permissions, just push the button on the server. It will do the rest.)

##### Notes
- `tag` and `version` require contributor status on [github.com/anathema](http://github.com/anathema)
- Both `publish`-tasks require you to be registered on our download server.
- The `publish`-tasks use ssh key-auth and will prompt you for your credentials.
- `tag` uses your git repository's `origin` login url, and will prompt you for any necessary credentials.  If your `origin` is a forked copy, you will have to manually push your tags to anathema. (Assuming anathema is your `upstream` remote, then: `git push upstream --tags`)

### Advertising the Release
* Create a forum post advertising the new version on the [white wolf forums](http://forums.white-wolf.com/default.aspx?g=topics&f=17).
* Create a new post on [anathema.github.com](http://anathema.github.com) describing some of the salient features of the new release.  
* Announce the release on our [Google+ page](https://plus.google.com/100081329725550540811/posts).
* Tell the folk at [RPdom.com](http://www.rpdom.com/threads/anathema-4-0.51341) about it.