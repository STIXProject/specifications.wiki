# Consensus has been achieved on this issue. The relevant issues trackers have been marked as such. Any future treatment of this issue will occur within the pre-draft, draft and final specifications.

## Issue Summary

Currently the parsing of STIX content is complicated by an uncertainty whether or not constructs that are allowed to have IDs specified actually have them specified.

Dependent on resolving Issue [#148](https://github.com/STIXProject/specifications/wiki/STIX-2.0-Proposal1-:--Extend-core-constructs-from-a-single-base-class-(%23148)), the set of constructs that this change would affect are:

(**bold** entries are currently existing "IDable constructs"; _italic_ entries are new "IDable constructs" depending on acceptance of other issue proposals)

* **PackageType** (Presumes approval and resolution of [issue #383](https://github.com/STIXProject/schemas/issues/383))
* **IndicatorType**
* **IncidentType**
* **TTPType**
  * _AttackPatternType_ (Presumes approval of [proposal for issue #360](https://github.com/STIXProject/specifications/wiki/STIX-2.0-Proposal12-:-Clarify-semantics-of-different-types-of-TTPs-as-expressed-in-the-TTP-construct-(%23360)))
  * _MalwareInstanceType_ (Presumes approval of [proposal for issue #360](https://github.com/STIXProject/specifications/wiki/STIX-2.0-Proposal12-:-Clarify-semantics-of-different-types-of-TTPs-as-expressed-in-the-TTP-construct-(%23360)))
  * _ExploitType_ (Presumes approval of [proposal for issue #360](https://github.com/STIXProject/specifications/wiki/STIX-2.0-Proposal12-:-Clarify-semantics-of-different-types-of-TTPs-as-expressed-in-the-TTP-construct-(%23360)))
  * _InfrastructureType_ (Presumes approval of [proposal for issue #360](https://github.com/STIXProject/specifications/wiki/STIX-2.0-Proposal12-:-Clarify-semantics-of-different-types-of-TTPs-as-expressed-in-the-TTP-construct-(%23360)))
  * _AttackToolInformationType_ (Presumes approval of [proposal for issue #360](https://github.com/STIXProject/specifications/wiki/STIX-2.0-Proposal12-:-Clarify-semantics-of-different-types-of-TTPs-as-expressed-in-the-TTP-construct-(%23360)))
  * _PersonaType_ (Presumes approval of [proposal for issue #360](https://github.com/STIXProject/specifications/wiki/STIX-2.0-Proposal12-:-Clarify-semantics-of-different-types-of-TTPs-as-expressed-in-the-TTP-construct-(%23360)))
  * _VictimTargetingType_ (Presumes approval of [proposal for issue #360](https://github.com/STIXProject/specifications/wiki/STIX-2.0-Proposal12-:-Clarify-semantics-of-different-types-of-TTPs-as-expressed-in-the-TTP-construct-(%23360)))
  * _KillChainType_ (Presumes approval of [proposal for issue #360](https://github.com/STIXProject/specifications/wiki/STIX-2.0-Proposal12-:-Clarify-semantics-of-different-types-of-TTPs-as-expressed-in-the-TTP-construct-(%23360)))
  * _KillChainPhaseType_ (Presumes approval of [proposal for issue #360](https://github.com/STIXProject/specifications/wiki/STIX-2.0-Proposal12-:-Clarify-semantics-of-different-types-of-TTPs-as-expressed-in-the-TTP-construct-(%23360)))
* **ThreatActorType**
* **CampaignType**
* **ExploitTargetType**
  * _VulnerabilityType_ (Presumes approval of [proposal for issue #387](https://github.com/STIXProject/specifications/wiki/STIX-2.0-Proposal17:-Clarify-semantics-of-different-types-of-Exploit-Targets-as-expressed-in-the-Exploit-Target-construct-(%23387)))
  * _WeaknessType_ (Presumes approval of [proposal for issue #387](https://github.com/STIXProject/specifications/wiki/STIX-2.0-Proposal17:-Clarify-semantics-of-different-types-of-Exploit-Targets-as-expressed-in-the-Exploit-Target-construct-(%23387)))
  * _ConfigurationType_ (Presumes approval of [proposal for issue #387](https://github.com/STIXProject/specifications/wiki/STIX-2.0-Proposal17:-Clarify-semantics-of-different-types-of-Exploit-Targets-as-expressed-in-the-Exploit-Target-construct-(%23387)))
* **CourseOfActionType**
* **ReportType**
* _cyboxObservationType_ (Presumes approval of [proposal for issue #160](https://github.com/STIXProject/specifications/wiki/STIX-2.0-Proposal7-:-Make-Observable-structure-align-with-other-components-(%23160)))
* **IdentityType**
* _AssertionType_ (Presumes approval of [proposal for issue #291](https://github.com/STIXProject/specifications/wiki/STIX-2.0-Proposal9-:--Abstract-relationships-as-top-level-constructs-rather-than-embedded-within-other-constructs-(%23291)))
* _RelationshipBaseType_ (Presumes approval of [proposal for issue #291](https://github.com/STIXProject/specifications/wiki/STIX-2.0-Proposal9-:--Abstract-relationships-as-top-level-constructs-rather-than-embedded-within-other-constructs-(%23291)))
  * There will be various specific relationship types derived from the base type
* _SightingType_ (Presumes approval of [proposal for issue #306](https://github.com/STIXProject/specifications/wiki/STIX-2.0-Proposal11-:-Abstract-Sightings-into-an-independent-construct-rather-than-embedded-within-Indicator-(%23306)))
* _VictimType_ (Presumes approval of [proposal for issue #149](https://github.com/STIXProject/specifications/wiki/STIX-2.0-Proposal18:-Abstract-Victim-to-top-level-construct-rather-than-embedded-only-within-Incident-and-TTP-(%23149)))
* _SourceType_ (Presumes approval of [proposal for issue #233](https://github.com/STIXProject/specifications/wiki/STIX-2.0-Proposal5-:-Abstract-Source-to-top-level-construct-rather-than-embedded-only-within-other-constructs-(%23233)))

Making IDs required would force all instances of the above constructs to always include ID properties with values.

Ensures that relationships can always be defined to or from IDable constructs.

## Proposed

Dependent on resolving Issue [#148](https://github.com/STIXProject/specifications/wiki/STIX-2.0-Proposal1-:--Extend-core-constructs-from-a-single-base-class-(%23148)), it is proposed to set the multiplicity on the "id" property of IDableConstructType to "1".

## Proposed Model

![](https://github.com/StrategicCTI/stix-2.0/raw/master/IDableConstructType.jpg)

## Examples

Example snippets are not really applicable here as this is simply saying that all instances of IDable constructs MUST specify an ID.

### JSON Schema Serialization snippets

N/A

### JSON Serialization example snippets

N/A

## Open Questions