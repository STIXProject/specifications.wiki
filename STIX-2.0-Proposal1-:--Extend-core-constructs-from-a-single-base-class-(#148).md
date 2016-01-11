
## Issue Summary

Currently all core "IDable" constructs (often referred to as "top-level objects" in STIX are defined separately with each one redefining the same set of basic shared properties. This leads to unnecessary complexity, parsing uncertainty and maintainability issues.

## Proposed Solution

Define a new single base class for core "IDable" constructs specifying the set of shared properties and have each core "IDable" construct class be defined as an extension from the base class.

This lends simplicity and maintainability to the data model but would not be visible in serialized instance content other than all such constructs consistently sharing the same base properties. This should also make parsing such structures much more straightforward as you always know what to expect.

### Set of shared properties

* Id
* Timestamp
* Version
* Revision
* Alternative_ID
* Marking_Definitions
* Marking_Refs
* Structured_Markings

### List of properties explicitly not shared on the base class

* Idref (this solution presumes that issue [#201](https://github.com/STIXProject/specifications/wiki/STIX-2.0-Proposal8-:-Remove-either-embedded-or-referenced-relationships-(%23201)) will be resolved to deprecate embedded nesting of IDable constructs within each other thus eliminating the need for the idref property)
* Title and Description (not applicable to all IDable constructs and so will be captured in a DescribableProperties class that describable constructs will derive from in addition to from the IDableConstruct class.
* Confidence (not applicable to all IDable constructs and so will be added only to those appropriate)
* Information_Source (presumes that issue [#233](https://github.com/STIXProject/specifications/wiki/STIX-2.0-Proposal5-:-Abstract-Source-to-top-level-construct-rather-than-embedded-only-within-other-constructs-(%23233)) will be resolved to abstract Source to its own IDable construct level, that issue [#291](https://github.com/STIXProject/specifications/wiki/STIX-2.0-Proposal9-:--Abstract-relationships-as-top-level-constructs-rather-than-embedded-within-other-constructs-(%23291)) will be resolved to abstract relationships to their own IDable construct level and that issue [#201](https://github.com/STIXProject/specifications/wiki/STIX-2.0-Proposal8-:-Remove-either-embedded-or-referenced-relationships-(%23201)) will be resolved to deprecate embedded nesting of IDable constructs within each other. Thus information source for each IDable construct will be asserted via a relationship to a Source instance rather than as a direct property of the IDable construct.)

### List of core "IDable" constructs 
The below list presumes that issue [#386](https://github.com/STIXProject/specifications/wiki/STIX-2.0-Proposal15-:-Remove-abstract-base-types-for-%22top-level%22-objects-(%23386)) will be resolved to remove the abstract base types for current "top-level" objects obviating them being included in this list.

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

CybOX IDable constructs (this list is not asserted as complete):

* EventType
* ActionType
* ObjectType
* ToolInformationType
* BaseObjectPropertyGroup
* LocationType
* DataSegmentType


Actions:

* Create a new IDableConstruct class in stixCommon with properties for the shared properties listed above
* Create new VersionType enumeration in stixCommon with a single literal of "stix-2.0"
* Modify each IDableConstruct type (e.g. IndicatorType) identified above by making them specializations of the IDableConstructType class or contextual specialization thereof (e.g. IdentityType) and removing any property definitions that are redundant with the shared properties defined on the IDableConstruct class

Significantly simplifies the model, yields much greater consistency and removes a TON of redundant property specifications.

## Proposed Model

IDableConstructType class with shared properties

![](https://github.com/StrategicCTI/stix-2.0/raw/master/IDableConstructType.jpg)

Set of IDable constructs and their specialization/inheritance chains

![](https://github.com/StrategicCTI/stix-2.0/raw/master/IDableConstruct-centric.jpg)


## Examples

Example #1: simple TTP

Example #2: simple indicator

Example #3: simple Related_TTP relationship from the Indicator to the TTP 

### JSON Schema Serialization snippets

Example #1:

```json
{
	"id": "example:ttp-6796e1db-a84d-4017-87d5-cdebfe4303be",
	"type": "malware-instance",
	"timestamp": { "value" : "2015-12-21T19:59:11.000000+00:00" },
	"title": "Sakurel Malware"
}
```

Example #2:

```json
{
	"id": "example:ind-b8e37090-5d62-45a1-ac2e-a88601b08432",
	"type": "indicator",
	"timestamp": { "value" : "2015-12-21T19:59:11.000000+00:00" },
	"title": "Sakurel Malware",
	"indicator_expression": "this would be an observable pattern for a particular file hash using the new CybOX patterning language under consideration",
	"indicator_type": [
		{
			"value": "File Hash Watchlist",
			"vocab": "indicator-type-vocab-1.1"			
		}
	]
}
```

Example #3:

```json
{
	"id": "example:rel-fd81e9fb-5c3b-4922-9307-dd226079c00f",
	"type": "related-ttp",
	"timestamp": { "value" : "2015-12-21T19:59:12.000000+00:00" },
	"confidence": {
		"value": {
			"value": "High",
			"vocab": "high-medium-low-vocab-1.0"
		}
	},
	"from" : "example:ind-b8e37090-5d62-45a1-ac2e-a88601b08432",
	"to": "example:ttp-6796e1db-a84d-4017-87d5-cdebfe4303be",
	"relationship_nature": {
		"value": "Indicated TTP"
	}
}
```


### JSON Serialization example snippets


## Open Questions

* Should Timestamp be required?
* Should Version be required?
* Should Data Markings be applicable for all IDable constructs or only at STIX "top-level" core constructs (Indicator, TTP, etc.)?