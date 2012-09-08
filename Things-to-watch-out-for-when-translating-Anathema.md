Some issues that came up while @fmneto was adding the Portuguese translation, documented for posterity:

1. Don't "translate" the version markers.  
   Some of the properties reference the currently running version. Those are critical for the internal workings, and must never be translated.  
2. If something doesn't need translation, don't translate it.  
   No need to create a file, no need to create a line. Anathema falls back to the English default text.
3. Please don't commit any binaries.  
   While working with Anathema, the program will create some additional files in the repository. Please don't commit those.
4. The encoding is set.  
   Java properties are set to use ISO-8859-1.
5. Add your language as a choice.  
   Apart from adding the ``.properties``, you'll need to add your language to the list of [supported locales](https://github.com/anathema/anathema/blob/master/Platform/src/net/sf/anathema/framework/presenter/action/SupportedLocale.java)