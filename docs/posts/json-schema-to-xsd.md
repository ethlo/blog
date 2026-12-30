---
date: 2013-06-26
categories:
  - Java
  - XML
share: assets/social/json-schema-to-xsd.png
description: "I just wrote a tool that converts JSON Schema to XSD, even if most people are going from XML to JSON these days."
---

# JSON Schema to XSD

I just wrote a tool that converts JSON Schema to XSD, even if most people are going from XML to JSON these days.

<!-- more -->

A lot of systems still describe their services with an XML schema, also when the messages themselves are JSON. So you may have a definition in JSON Schema, and then need the same as XSD for the other side. If you write both by hand they will be different sooner or later, and you typically find out when a message is rejected.

[jsons2xsd](https://github.com/ethlo/jsons2xsd) takes a JSON Schema and generates the XSD:

```java
final Config cfg = new Config.Builder()
    .targetNamespace("http://example.com/myschema.xsd")
    .name("array")
    .build();
final Document doc = Jsons2Xsd.convert(reader, cfg);
```

A property like this:

```json
"name": {
  "type": "string",
  "minLength": 5,
  "maxLength": 32
}
```

becomes this:

```xml
<element name="name">
  <simpleType>
    <restriction base="string">
      <minLength value="5" />
      <maxLength value="32" />
    </restriction>
  </simpleType>
</element>
```

Required properties become plain elements, and optional ones get `minOccurs="0"`. `date-time` becomes `dateTime`, and `number` becomes `decimal`.

Some of it is harder to convert. JSON Schema describes which values are allowed, but an XSD also describes the order of the elements. A number in JSON has no size, but in XSD you have to choose between `int` and `long`. Arrays have to become repeated elements. Not everything can be converted, and I have only done the parts I need.

*Update, November 2026: it became my most starred repository. The issues over the years have been about the things I had to guess in 2013, which are arrays, simple types and int64.*
