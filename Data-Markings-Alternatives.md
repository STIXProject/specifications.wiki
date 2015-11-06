### Use Case

These solutions explore alternatives to meet the "advanced" use case identified in [Asserting Data Markings on Content](https://github.com/STIXProject/use-cases/wiki/Asserting-Data-Markings-on-Content). As an example, imagine this indicator:

* Indicator
  * Title: TLP:GREEN
  * Description: TLP:RED
  * Pattern: TLP:GREEN
  * Producer: TLP:RED

For the most part, the indicator is TLP:GREEN. One field, however, is TLP:RED. For the exchange, imagine that Organization A wants to share the full indicator with Organization B. Organization B then wants to be able to share that indicator with Organization C, but because the Producer is RED that field should be removed.

### Options

#### Option 1: Markings reference content

This is the STIX 1.x approach: markings are defined at the head of the document and reference the content that they mark. In the STIX XML binding this is accomplished via XPath:

```xml
<STIX_Package>
  <Marking>
    <Controlled_Structure>//Indicator[@id="1234"]</Controlled_Structure>
    <Marking_Structure>TLP:GREEN</Marking_Structure>
  </Marking>
  <Marking>
    <Controlled_Structure>//Indicator[@id="1234"]/Producer</Controlled_Structure>
    <Controlled_Structure>//Indicator[@id="1234"]/Description</Controlled_Structure>
    <Marking_Structure>TLP:RED</Marking_Structure>
  </Marking>
  <Indicator>
    <Title>Indicator Title</Title>
    <Description>Indicator Description</Description>
    <Pattern><Substructure>Here</Substructure></Pattern>
    <Producer>
      <Name>Name</Name>
      <Address>Address</Address>
    </Producer>
  </Indicator>
</STIX_Package>
```

While this approach makes a lot of sense in theory, in practice it's very difficult to implement. Anecdotal evidence has one project spending many months writing just data markings code.

**Advantages**  
* Markings are defined only once
* Content not defined by STIX (including CybOX and extensions like CIQ) can easily be marked
* The content itself is not burdened by redirection and complexity due to the markings (i.e. see approach #2)

**Disadvantages**
* Perhaps the biggest downside is that even simple uses (marking a top-level object, per the basic use case) are very complicated because they still require XPath (unless you hardcode a set of XPaths, which would need to be agreed-upon beforehand).
* The XPath statements are hard to craft programatically automatically against arbitrary content.
* After content is parsed into an object model, it's difficult to go back and apply the markings contained in the XPath (JAXB apparently can do this automatically, but those in other languages are out of luck).
* Due to XML-specific issues regarding namespaces and namespace aliases, the XPath statements may not transfer from one version of a document to another (e.g. if you change a namespace prefix, the XPath becomes invalid)
* Running arbitrary XPaths from shared content can introduce security issues.
* The "pointer" approach requires that the language support XPath-type queries. In XML you obviously have XPath, in JSON you have [JSONPath](http://goessner.net/articles/JsonPath/), but what else?

### Option 2: Content references markings

This is a more traditional marking approach: each markable construct contains a reference to one or more markings that should be applied to it. For the basic use case, markable constructs might only be top-level objects (or even individual packages). For the advanced use case explored here, markable constructs include all data points (perhaps excluding structural data).

For this example, I'll include both JSON and XML representations because in XML and JSON you have different approaches.

#### JSON

##### Value Indirection

In this approach, each "object" structure has an `@markings` field that references the markings. Primitive value fields are broken into `@value` (with the actual value) and `@markings`.

```json
{
  "markings": [
    {"@id": "us-cert:TLP-GREEN", "tlp": "GREEN"},
    {"@id": "us-cert:TLP-RED", "tlp": "RED"}
  ],
  "indicators": [
    {
      "@id": "example.com:indicator-1234",
      "@markings": ["us-cert:TLP-GREEN"],
      "title": {
        "@value": "Some title"
      },
      "description": {
        "@value": "Indicator Description",
        "@markings": ["us-cert:TLP:RED"]
      },
      "pattern": {
        "substructure": {
          "@value": "here"
        }
      },
      "producer": {
        "name": {
          "@value": "Name"
        },
        "address": {
          "@value": "Address"
        },
        "@markings": ["us-cert:TLP-RED"]    
      }
    }
  ]
}
```

This approach is very obvious (low cognitive load, it's very clear how things are marked) but has a lot of overhead. For producers and consumers that just want to work with the data, it will have a high burden.

**Advantages**
* Obvious how things are marked
* Easily support inheritance of markings (you can say markings inherit until you encounter another markings specification)
* Easy to apply markings while you parse the document (since they're just data on the field, rather than being applied from an external location)

**Disadvantages**
* Content and markings are intermingled, so there's a massive amount of indirection for value fields (i.e. strings, numbers, booleans) that now require an `@value` to support the `@markings`.
* Not able to implement markings on extensions, except at the highest level (i.e. like an adapter)
* Not supportable as an extension: the structure would change if you try to implement this approach in an extension to STIX.

##### Markings next to content

In this approach, each key has an associated `key.markings` element with references to the markings.

```json
{
  "markings": [
    {"@id": "us-cert:TLP-GREEN", "tlp": "GREEN"},
    {"@id": "us-cert:TLP-RED", "tlp": "RED"}
  ],
  "indicators": [
    {
      "@id": "example.com:indicator-1234",
      "title": {
        "@value": "Some title"
      },
      "description": "Indicator Description",
      "description.markings": ["us-cert:TLP:RED"],
      "pattern": {
        "substructure": "here"
      },
      "producer": {
        "name": {
          "@value": "Name"
        },
        "address": {
          "@value": "Address"
        },
      },
      "producer.markings": ["us-cert:TLP-RED"]
    }
  ],
  "indicators.markings": [["us-cert:TLP-GREEN"]]
}
```

This approach is somewhat less obvious than putting the markings directly on the objects. In particular, for JSON arrays you need to match up items in the array with items in the associated markings array. It could be somewhat mitigated by a hybrid approach where only primitive types require the "field.markings" approach, but that's inconsistent and still fairly indirect when you have primitives in arrays.

**Advantages**
* Somewhat obvious how things are marked
* Easily support inheritance of markings (you can say markings inherit until you encounter another markings specification for that field)
* Somewhat easy to apply markings as you parse the document (just look in the field "next door")
* Would be supportable as an extension (in particular the hybrid approach). If you define a "markings" field at the top-level object and standardize that in STIX 2.0, you can support markings at other levels via this approach.

**Disadvantages**
* The approach to marking items in an array is clunky
* The hybrid approach would be inconsistent

#### XML

(note: this is simplified XML for the purposes of the example)

##### Element-based approach

This approach is similar to (or identical to, really) the "value indirection" approach in JSON.

```
<STIX_Package>
  <Marking id="us-cert:TLP-GREEN">TLP:GREEN</Marking>
  <Marking id="us-cert:TLP-RED">TLP:RED</Marking>
  <Indicator>
    <Title>
      <Value>Indicator Title</Value>
    </Title>
    <Description>
      <Value>Indicator Description</Value>
      <Markings>
        <Marking id="us-cert:TLP-RED">
      </Markings>
    </Description>
    <Pattern>
      <Substructure>
        <Value>Here</Value>
      </Substructure>
    </Pattern>
    <Producer>
      <Name>
        <Value>Name</Value>
      </Name>
      <Address>
        <Value>Address</Value>
      </Address>
      <Markings>
        <Marking id="us-cert:TLP-RED">
      </Markings>
    </Producer>
  </Indicator>
</STIX_Package>
```

As with the corresponding JSON-based method, this approach is very obvious (low cognitive load, it's very clear how things are marked) but has a lot of overhead. For producers and consumers that just want to work with the data, it will have a high burden.

**Advantages**
* Obvious how things are marked
* Easily support inheritance of markings (you can say markings inherit until you encounter another markings specification)
* Easy to apply markings while you parse the document (since they're just data on the field, rather than being applied from an external location)
* Easily allows for a list of markings via standard XML structures

**Disadvantages**
* Content and markings are intermingled, so there's a massive amount of indirection for value fields (i.e. strings, numbers, booleans) that now require a `Value` to support the `Markings`.
* Not able to implement markings on extensions, except at the highest level (i.e. like an adapter)
* Not supportable as an extension: the structure would change if you try to implement this approach in an extension to STIX.

##### Attribute-Based Approach

This approach leverages XML attributes (the `list` capability in particular) to support the same capabilities as the element-based approach but without as much indirection.

```
<STIX_Package>
  <Marking id="us-cert:TLP-GREEN">TLP:GREEN</Marking>
  <Marking id="us-cert:TLP-RED">TLP:RED</Marking>
  <Indicator markings="us-cert:TLP-GREEN">
    <Title>Indicator Title</Title>
    <Description markings="us-cert:TLP-RED>Indicator Description</Description>
    <Pattern>
      <Substructure>Here</Substructure>
    </Pattern>
    <Producer markings="us-cert:TLP-RED>
      <Name>Name</Name>
      <Address>Address</Address>
    </Producer>
  </Indicator>
</STIX_Package>
```

This approach greatly reduces the amount of indirection by leveraging XML attribute lists to refer to markings.

**Advantages**
* Obvious how things are marked
* Easily support inheritance of markings (you can say markings inherit until you encounter another markings specification)
* Easy to apply markings while you parse the document (since they're just data on the field, rather than being applied from an external location)
* Easily allows for a list of markings via standard XML structures
* Almost no indirection
* Works as an extension

**Disadvantages**
* Not able to implement markings on extensions, except at the highest level (i.e. like an adapter)
* Requires that consumers (including their software libraries) be able to implement [XML List](http://www.w3schools.com/schema/el_list.asp) types.