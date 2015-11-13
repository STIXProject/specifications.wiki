# High-level roadmap for STIX 2.0
* First we will tackle cross-cutting major issues focused on simplification
* Then we will spot fix complexity in major objects
* Then we will abstract out and add top-level objects were appropriate
* Then add high-priority requested capabilities
* Then address more localized or minor issues/improvements including vocabulary cleanup


## Top Ten Roadmap
Based on the above high-level roadmap the following specific issue roadmap outlines the first ten issues (in suggested order) we will tackle as an SC. These top ten issues all fall within the top two bullets of the high-level roadmap above.
Issues listed as sub-bullets should be considered and resolved as part of the consideration of their parent numbered issue.

The criteria for selecting and ordering this list from the broader list of open issues are: 
* aims at simplification
* cross-cutting impact
* architectural significance
* community interest/priority
* discussion progress to-date


## Roadmap

1 [Abstract Sightings into an independent construct rather than embedded within Indicator (#306)](https://github.com/STIXProject/schemas/issues/306)
This will involve reaching consensus on exactly what a sighting is, what set of sightings use cases should be supported ([#198](https://github.com/STIXProject/schemas/issues/198)), and specific sightings structural details ([#240](https://github.com/STIXProject/schemas/issues/240), [#359](https://github.com/STIXProject/schemas/issues/359))
  * [#198](https://github.com/STIXProject/schemas/issues/198)

2 [Consider modifying the mechanism by which Data Markings are applied (#231)](https://github.com/STIXProject/schemas/issues/231)

3 [Extend core construct from a single base type (#148)](https://github.com/STIXProject/schemas/issues/148)
  * [Remove the @id/@idref attribute from some constructs (#336)](https://github.com/STIXProject/schemas/issues/336)
  * [Add Comments field to all top-level objects (#356)](https://github.com/STIXProject/schemas/issues/356)
  * [Add keywords field to all top-level objects (#357)](https://github.com/STIXProject/schemas/issues/357)
  * [Add Alternative_IDs to all top-level objects (#358)](https://github.com/STIXProject/schemas/issues/358)
  * [Make Observable structure align with other components (#160)](https://github.com/STIXProject/schemas/issues/160)

4 [Abstract relationships as top-level constructs rather than embedded within other constructs (#291)](https://github.com/STIXProject/schemas/issues/291)

5 [Make IDs required (#221)](https://github.com/STIXProject/schemas/issues/221)

6 [Redefine ID format to a non-QName form (#301)](https://github.com/STIXProject/schemas/issues/301)

7 [Remove either embedded or referenced relationships (#201)](https://github.com/STIXProject/schemas/issues/201)

8 [Simplify structure for Controlled Vocabularies (#380)](https://github.com/STIXProject/schemas/issues/380)

9 [Consolidate different forms of indicator/observable composition (#200)](https://github.com/STIXProject/schemas/issues/200)

10 [Clarify semantics of different types of TTPs as expressed in the TTP construct (#360)](https://github.com/STIXProject/schemas/issues/360)