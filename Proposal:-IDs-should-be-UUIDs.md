## Summary

Many top-level constructs across STIX, CybOX, and TAXII will include IDs. We propose that the format for the IDs be `[construct-type]::[UUIDv4]`.

**Scope: TC (STIX, TAXII, CybOX)**

### Specification Language

*This language would be placed into the "Data Types" section of CTI Common under the heading "ID"*

Within STIX and CybOX, many objects have identifiers (IDs) that uniquely identify them among all objects. Each object defines whether an ID is required; all top-level objects in STIX (e.g., Indicator, Observable) require IDs.

STIX identifiers MUST conform to the STIX Identifier production defined in this section.

Format: `[construct-type]::[uuid]`

* **construct-type**: Construct type is the exact value from the `type` field of the construct being identified or referenced.
* **uuid**: UUID is an RFC4122-compliant Version 4 UUID. This field MUST be generated according to the algorithm(s) defined in RFC 4122, Section 4.4 (Version 4 UUID). Many software libraries exist that can facilitate UUID creation.

#### ABNF

```
stix-id = object-type “::“ uuid
object-type = “indicator” / “observable” / ... / ...
uuid = RFC 4122 UUID Version 4 ABNF
```

### JSON Schema

This would be defined as a regex data type in JSON schema. Any fields of type ID or ID reference would conform to this schema.

```json
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "title": "id",
  "description": "The format used for all IDs and references to IDs",
  "type": "string",
  "pattern": "^[a-z-]+::[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$"
}
```


