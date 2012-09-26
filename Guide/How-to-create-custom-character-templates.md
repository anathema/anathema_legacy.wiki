First, nab a splat's template as given in the link. Either browse around github ([Character_Solar_default.xml](https://github.com/anathema/anathema/blob/master/Character_Solar/resources/data/template/Character_Solar_default.xml), for example), or check inside the ``.jar`` files in Anathema's lib folder. (You can open those just as you would open a ``.zip``.)

Once you've found the template you're going to base yours off of, create a folder named ``custom`` inside Anathema's repository. Copy your xml file into ``{repository}/custom``, and change the final part of the filename to something unique. It should end up like ``{repository}/custom/Character_Solar_MyTemplate.xml``.

Now, up up the XML file. Notepad should in Windows, or UltraEdit for Mac. Or any more specialized XML editing tool, of course.

In the first line, change `subtemplate="default"` to `subtemplate="MyTemplate"`, same as you did in the filename. Now make whatever other changes to the template you'd like, hit save.

Voila! Load up Anathema and check the splats. It'll appear as ##CharacterGenerator.Templates.Splat.MyTemplate##

If you have any questions about the process, please contact us on the usual forums, on our [issue tracker](github.com/anathema/anathema/issues) or on our [mailing list](https://groups.google.com/forum/?fromgroups#!forum/anathema-development).