> Written for [issue #379](http://github.com/anathema/anathema/issues/379)

To learn about the sheets, have a look at the ``LandscapeExaltSheetReport``. This is the horizontal layout's technical setup - this would be where you add more pages, if you need any, see ``collectPageEncoders()`` for that.
In there, you find references to ``net.sf.anathema.character.reporting.pdf.layout.landscape.FirstPageEncoder`` and ``net.sf.anathema.character.reporting.pdf.layout.landscape.SecondPageEncoder``. These define the two extant pages' content, and they should be pretty self-explanatory. Try playing around with them to mix things up!
To find all defined types of boxes, search for classes annotated ``@RegisteredEncoderFactory``. To add a new one, do what we do there - give them an ID and some content. For the most simple case, go to the ``NotesEncoderFactory``, where we do nothing but draw blank lines!

There are similar classes for the (default) portrait sheet, starting with ``PortraitSimpleExaltSheetReport``.