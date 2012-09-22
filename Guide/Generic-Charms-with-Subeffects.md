> Based on an [observation](https://github.com/anathema/anathema/issues/268#issuecomment-7983084) by @angelwick

You can define generic Charms with subeffects , just like you would for any other Charm. However, in the properties file, you have to define each subeffects for each ability separately.

**Example**  
Let's say we have a _Charm called Untapped Reflections of [Ability] Potential_.
It's ID in the XML is ``Abyssal.UntappedReflectionsofPotential``.

It has subeffects called _Deathlord's Shadow_ and _Mirror of the Past_, with IDs ``DeathlordsShadow`` and ``MirrorPast`` that need to be learned separately for each ability.

As usual, we translate it in the properties:
``Abyssal.UntappedReflectionsofPotential=Untapped Reflections of {0} Potential``, and have Anathema replace the ``{0}`` with the relevant Ability automatically.

Then, for each subeffect, we need to add a line to translate it:
``Abyssal.UntappedReflectionsofPotential.[Ability].Subeffect.DeathlordsShadow`` and 
``Abyssal.UntappedReflectionsofPotential.[Ability].Subeffect.MirrorPast``.

In the odd case that the Charm did something different for each Ability, we could give the subeffects more generic IDs and translate them differently for each of the Abilities.