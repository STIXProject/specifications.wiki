## Summary

**Scope: TC (STIX, TAXII, CybOX)**

Many top-level constructs across STIX, CybOX, and TAXII will include IDs. We propose that the format for the IDs be:

`[construct-type]::[UUIDv4]`

As an example:

`indicator-847cfd58-9dcf-4174-86d3-ca9f256e1a35`

### Specification Language

*In the specification, the following language (per review and likely editing) would be placed into the "Data Types" section of CTI Common under the heading "ID"*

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

The JSON Schema bundle for CTI common would include this schema as a string datatype. All ID and ID reference fields would use it.

```json
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "title": "id",
  "description": "The format used for all IDs and references to IDs",
  "type": "string",
  "pattern": "^[a-z-]+::[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$"
}
```

### Examples

`indicator::08e6e1da-facb-4c7d-87ed-424b67f49fbf`  
`attack-pattern::847cfd58-9dcf-4174-86d3-ca9f256e1a35`

## Reasoning

### Simplicity

The combination of construct type plus UUID is simple to generate and parse. It does not require URI parsing and is easily broken up into the two components (object type and UUID).

### Consistency

Even if the URI field is explicitly called a URI, if the intent is to allow some sharing communities to use it as a URL this will create inconsistency in the ecosystem. Some communities will use a URI that does not resolve, and others will use a URL that does. This means that consumers can't depend on the behavior (unless they are written to only operate in a single community). One more complex approach is preferable to two approaches.

### Rehosting Content

Consider also that the usage of URL as an identifier complicates building URLs. For example:

If I host my own content and use a URL, it could look like: `http://my-cti-store.com/indicators/UUID`. However, if I then re-host your content, I need to create an inconsistent URL. Because the ID is the entire URL, I must host your content at an inconsistent `http://my-cti-store.com/indicators/http%3A%2F%2Fyour-cti-store.com%2Findicators%2FUUID`. In one case, I look up the construct by the full URL, in others I must look inside a single field. Consumers building URLs must also understand this distinction.

Though rehosting content publicly might be rare, rehosting content privately in your organization (or in situations such as the ecosystem proposed by DHS) may be more common.

### Anonymity by default

By removing any semblance of the producer or source from the ID, we can retain full control in all cases over sharing the producer name. Anonymizers do not have to generate a new ID for the URI (involving parsing the URI, extracting a UUID, and regenerating it), they can use it as-is.