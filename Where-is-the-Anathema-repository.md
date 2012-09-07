> Written by [@curttasker on the White Wolf forum](http://forums.white-wolf.com/default.aspx?g=posts&m=1344344#post1344344)  

The location of repository for Anathema depends on what platform and installer you use:

1. Any OS, zip file, running the jar directly - ``*Extracted Zip Folder*\repository``
2. Windows Installer (installed for just you) * - ``C:\Users\*username*\AppData\Local\Anathema\repository``
3. Windows Installer (installed for all users) - ``C:\Program Files (x86)\Anathema\repository``
4. Mac Application ** - ``~/Library/Application Support/Anathema``
5. Linux using the shell script to launch - ``~/.anathema/repository``

>\* The `AppData` folder is hidden by default.  You will have to manually enter the folder name in the Explorer location bar. 

>\*\* If you're running OSX Lion, Apple hides the `~/Library` folder by default. Open a Finder window, then type Cmd+Shift+G, then type in the above path to go directly to it.

In Anathema v4.1.1, the Extras>Preferences window was updated to support showing your repository directory, as well as resetting the location to the default, as defined above.