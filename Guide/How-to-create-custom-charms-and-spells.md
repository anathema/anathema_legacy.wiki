> This page introduces the very basics of custom Charms and Spells.  
> We have some additional info on [Generic Charms and subeffects](https://github.com/anathema/anathema/wiki/Generic-Charms-with-Subeffects) and on [Charm Durations](https://github.com/anathema/anathema/wiki/Charm-Durations)  
> If you are new to XML, [this brief primer](https://studio.tellme.com/general/xmlprimer.html) might help.

Anathema currently supports custom charms and spells through manual entry of data files, using the same format that we use to provide the data in our plugins. At this time, we do not support modification to canon charms or spells, only adding new custom ones.

Please be advised that it is quite possible to create bogus data files that confuse or break the application. The onus of not bricking Anathema is on you. :)

In that case, please read Anathema's error message most closely and make sure to run your XML through [xmlvalidation.com](http://xmlvalidation.com) (or even use a proper XML editor) before asking for support. (In other words, please do your homework.)

To make use of this feature, find your Anathema repository folder, and create a subdirectory under it called ``custom``. For each custom charm you wish to add, there are two files you will need to be concerned with: One for the charm data itself, and one for labeling it in the application.

### Custom Charms

##### Data File

You will need to create a plaintext XML file, that has the following filename pattern:

    Charms_(Type)_SecondEdition_(Label).xml
    
(Type) = This should be one of the character types (i.e., Solar, Lunar, etc), or "Knack", or "MartialArts".
(Label) = Doesn't matter what this is, it is just a unique identifier to help you keep your charms sorted.

### Example Charm Document
Here is an example of what the content of that file should look like:

```xml
<?xml version="1.0" encoding="utf-8"?>
<?xml-stylesheet type="text/xsl" href="../charmreview-xmlns.xsl"?>
<charmlist xmlns="http://anathema.sourceforge.net/charms">
  <!-- Example Custom Charm -->
  <!-- Everything between the exclamation mark !-- and the final two dashes -- is a comment, intended to clarify the goings-on. If it's an example, remove the comment markers to activate it.-->
  <charm id="Solar.PeerlessCustomizationMethodology" exalt="Solar" group="Craft">
    <prerequisite>
      <trait id="Craft" value="4" />
      <essence value="3" />
      <charmReference id="Solar.CraftsmanNeedsNoTools" />
      <charmAttributeRequirement attribute="ExcellencyCraft" count="1"/>
    </prerequisite>
    <cost>
      <essence cost="1" text="per awesome custom Charm"/>
      <willpower cost="1"/>
    </cost>
    <duration duration="Instant" />
    <!-- For other durations, use the attributes "until" and "unit/amount" instead.-->
    <!-- duration amount="1" unit="scene"/-->
    <!-- duration until="event"/-->
    <!-- duration duration="Permanent" /-->
    <charmtype type="Simple" />
    <charmAttribute attribute="Native" visualize="true" />
    <charmAttribute attribute="Shaping" visualize="true" />
    <!-- For Martial Arts, make sure to add a charmAttribute denoting the Charms level, like-->
    <!-- charmAttribute attribute="Celestial" /-->
    <source source="Custom" />
  </charm>
</charmlist>
```

Looking at this, you see the charm coded into a format that Anathema can understand. Most of the elements may show up only once - one Essence cost, one prerequisite block, one duration. 
The obvious exception are the "Charm Attributes" (Keywords), that can appear any number of times.

The example shows some possible variation for durations, so if you want to change the duration from Instant to something else, remove the original duration first, then type in the code for the one you want to have.  
Remember to remove the comment marker (``!--`` at start, ``--`` at the end) to make your line take effect!

The possible values of the fields above should be mostly self-explanatory for simple purposes. While many more complicated options exist, such as creating OR charm prerequisites, we strongly encourage you to save us some sanity and try cracking open our JAR files to look at our data files for reference before seeking help.

You can place multiple 'charm' tags, with all of the relevant information, within the charmlist.

###### Label file

Next, create a ".properties" file, like "Custom_Charms.properties". The name is not important. You only need one such file, and it will be able to service all of your charm data XMLs.

Within this file, you will need a single line to provide the label to be used for the new charm ID you have defined, like so:

    Solar.PeerlessCustomizationMethodology=Peerless Customization Methodology

If you wish to include a pre-loaded description of the charm, include an additional line, along the lines of the following:

    Solar.PeerlessCustomizationMethodology.Description=This Charm permits Peerless Crafting of Custom Charms.

### Custom Spells

##### Data File

You will need to create a plaintext XML file, that has the following filename pattern:

    Spells_Custom_Sorcery.xml

Here is an example of what the content of that file should look like:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<spelllist xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="Spells.xsd">
  <spell circle="Celestial" id="Celestial.CleansingTheLand">
    <cost>
      <essence cost="30+"/>
    </cost>
    <target target="TouchedShadowland"/>
    <source edition="SecondEdition" source="Custom" page="0"/>
  </spell>
</spelllist>
```

##### Label file

Next, create a ".properties" file, like "Spells_Custom_Sorcery.properties". The name is not important. You only need one such file, and it will be able to service all of your spell data XMLs.

Within this file, you will need a single line to provide the label to be used for the new spell ID you have defined, like so:

    Celestial.CleansingTheLand=Cleansing The Land

If you wish to include a pre-loaded description of the spell, include an additional line, along the lines of the following:

    Celestial.CleansingTheLand.Description=This spell cleanses the land.

Make sure to add labels for other IDs - new Groups/Martial Arts, etc.