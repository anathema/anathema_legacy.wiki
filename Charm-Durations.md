There are three types of durations:

1. Simple Definitions ("Instant", "Indefinite")
2. Events ("Until story ends", "Until dawn")
3. Amounts ("14 day's march", "1 year")

To add a custom duration, you need to extend the "Label File" you created for your Charm.
For type 1, you add a label definition like ``Charm.Duration.Indefinite=Indefinite`` and define your duration as ``<duration duration="Indefinite"/>``.
For type 2, you add a label definition like ``Charm.Event.HuntOver=the hunt is over`` and define your duration as ``<duration event="HuntOver"/>``.
For type 3, you need a number of labels. You need to spell out your unit in both singular and plural forms, and name the amount of units you need, e.g.:
```
Charm.Unit.tick.Singular=tick
Charm.Unit.tick.Plural=ticks
Charm.Amount.Staminax10=(Sta)x10
```
You can then define your duration as ``<duration amount="Staminax10" unit="tick"/>``

For examples, see our [main duration file](https://github.com/anathema/anathema/blob/master/Character_Main/resources/data/language/character/CharmDuration.properties).