We're still working on a way to deal with [Gatekeeper](http://support.apple.com/kb/HT5290), a new security feature turned on by default in Mountain Lion.  The following instructions are hopefully temporary, and we'll have it worked out by the next release.

---

### If you downloaded Anathema within 12 hours of release:
- Likely it has not been signed with a Developer ID yet; You will see the following message:
![](http://dl.dropbox.com/u/85352/Exalted/anathema_mountain_lion.png)

You can can bypass this error by disabling Gatekeeper temporarily:
- Go to **System Preferences > Security & Privacy**
- Click the lock at the bottom left if necessary & type in your password to unlock the panel
- Go **General > Allow applications downloaded from:** and change the radio button to **Anywhere**.
- Click **Allow from Anywhere**.
- Run Anathema, and click **Open** on the security popup.
- Anathema is now authorized to run on your computer.

![](http://dl.dropbox.com/u/85352/Exalted/anathema_mountain_lion_2.png)

Once Anathema has been authorized, you can then re-enable Gatekeeper by repeating the above steps but and reverting the radio button to its previous setting (likely **Mac app store and identified developers**).

---

### If you waited long enough after a new Anathema release, you may instead see this message:

![](https://dl.dropbox.com/u/85352/Exalted/anathema_mountain_lion_3.png)

You can bypass this message by approving Anathema:
- Right click (or cmd+click) Anathema, and select Open.
- Click **Open**
- Anathema is now authorized to run on your computer.

![](http://km.support.apple.com/library/APPLE/APPLECARE_ALLGEOS/HT5290/HT5290-Exemption_Dialog-001-en.png)