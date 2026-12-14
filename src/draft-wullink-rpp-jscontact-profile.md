%%%
title = "JSContact Profile for RESTful Provisioning Protocol (RPP)"
abbrev = "JSContact Profile for RPP"
area = "Internet"
workgroup = "Network Working Group"
submissiontype = "IETF"
keyword = ["RPP", "JSContact", "contact", "provisioning"]
TocDepth = 4
date = 2026-11-02

[seriesInfo]
name = "Internet-Draft"
value = "draft-wullink-rpp-jscontact-profile-03 (editorial)"
stream = "IETF"
status = "standard"

[[author]]
initials="M."
surname="Wullink"
fullname="Maarten Wullink"
organization = "SIDN Labs"
  [author.address]
  email = "maarten.wullink@sidn.nl"
  uri = "https://sidn.nl/"

[[author]]
initials="P."
surname="Kowalik"
fullname="Pawel Kowalik"
organization = "DENIC"
  [author.address]
  email = "pawel.kowalik@denic.de"
  uri = "https://denic.de/"

%%%

.# Abstract

This document defines a JSContact usage profile, conforming to the rules described in RFC 10050, for the RESTful Provisioning Protocol (RPP). The JSContact Profile for RPP specifies how the JSContact format defined in RFC 9982 can be used as a standardized representation of contact information within RPP operations, enabling interoperability and consistency across RPP implementations that manage contact data.

{mainmatter}

# Introduction

JSContact [@!RFC9982] is a flexible, JSON-based format for representing contact
information. Its flexibility allows the same data to be expressed in multiple
valid ways, which can hinder interoperability in a provisioning context where
data must be stored and interpreted consistently.

This document defines a JSContact usage profile for the RESTful Provisioning
Protocol (RPP), restricting the set of JSContact constructs that RPP clients and
servers are required to support when provisioning contact information.

## Relationship to the RDAP JSContact Profile

The Registration Data Access Protocol (RDAP) [@!RFC9083] provides read-only
access to registration data managed by RPP. Both protocols use JSContact for
contact representation, but with profiles suited to their respective roles.

The RDAP JSContact profile [@I-D.ietf-regext-rdap-jscontact] defines the constructs used when serving registration data to read-only consumers. The RPP profile, defined in this document, is a subset of these constructs. All JSContact constructs permitted by the RPP profile can be used for RDAP.

The converse does not hold. RDAP supports additional JSContact constructs that are useful in the read-only context of RDAP responses but that may hinder interoperability. These constructs are not present in RPP requests and responses.

# Terminology

In this document, the following terminology is used.

RESTful Provisioning Protocol or RPP - The protocol described in this document.

URL - A Uniform Resource Locator as defined in [@!RFC3986].

RPP client - An HTTP user agent performing an RPP request.

RPP server - An HTTP server responsible for processing requests and returning results in any supported media type.

Internationalized form - The representation of contact information in the Card members outside the `"localizations"` map.

Localized form - A representation of contact information placed in the `"localizations"` map, keyed by a language tag.

# Conventions Used in This Document

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [@!RFC2119].

# Using JSContact in RPP {#using-jscontact}

## JSContact Profile for RPP

Since JSContact is a generalized representation of contact data, many of its
capabilities are not optimized for interoperable use in RPP payloads. This
document therefore defines a usage profile for JSContact that simplifies
implementation for both RPP clients and RPP servers.

The JSContact profile for RPP is compliant with the rules described in
[@!RFC10050]. The profile properties are formally
listed in (#profile-properties). All types mentioned in this section refer to
the JSContact specification [@!RFC9982].

### Version {#version}

The Card `"version"` member value MUST be `"2.0"`.

### Kind {#kind}

If present, the Card `"kind"` member value MUST be `"individual"` (default) or
`"org"` to represent an individual or an organization, respectively.

In the Extensible Provisioning Protocol (EPP) Compatibility Profile [@!I-D.ietf-rpp-data-objects], the Card `"kind"` member value MUST match the presence of the Card `"organizations"` member: it is `"org"` when the `"organizations"` member is present and `"individual"` otherwise.

### Language {#language}

The Card `"language"` member SHOULD be set when localizations are specified
(i.e., when the `"localizations"` member is present and non-empty).

### Name {#name}

Other than the optional `"@type"` member, the Name type MUST include only the `"full"` member.

### Organizations {#organizations}

Other than the optional `"@type"` member, the Organization type MUST include only the `"name"` member.

In the EPP Compatibility Profile, the presence of the `"organizations"` member determines the `"kind"` member value, see (#kind).

### Addresses {#addresses}

Other than the optional `"@type"` member, the Address type MUST include only the `"components"` and `"countryCode"` members.

Other than the optional `"@type"` member, the AddressComponent type MUST include only the `"kind"` and `"value"` members. The `"kind"` member value MUST be one of `"name"`, `"locality"`, `"region"`, or `"postcode"`.

The Address type MUST include the `"countryCode"` member. The `"components"` member MUST contain exactly one `"locality"` component, at most one `"region"` component, and at most one `"postcode"` component.

The `"name"` components represent street lines. The server MAY constrain the maximum number of `"name"` components supported. Their order in the `"components"` array is significant and MUST be preserved.

When both an internationalized and a localized version of an address are used, the localized version MUST be placed in the `"localizations"` map keyed by an appropriate [@!BCP47] language tag.

### Emails {#emails}

Other than the optional `"@type"` member, the EmailAddress type MUST include only the `"address"` member.

### Phones {#phones}

The Phone type MUST include the `"number"` member and MAY include the
`"features"` member. If present, the `"features"` member MUST contain at most
one key, either `"voice"` or `"fax"`, and its value MUST be `true`. The
`"features"` member determines the type of the phone number. When the
`"features"` member is absent, the phone number is a voice number.

The `"number"` member value MUST be a `"tel"` URI [@!RFC3966] conforming to the `rpp-telephone-uri` rule in (#fig-tel-abnf). This rule restricts the [@!RFC3966] `global-number` to an international public telecommunication number as defined in [@!ITU.E164]: a leading `"+"`, a country code of one to three digits, a `"."`, and the national significant number, optionally followed by an `"ext"` parameter carrying one or more digits. The country code and the national significant number together MUST NOT exceed 15 digits, the maximum length of an international number defined in [@!ITU.E164]. Local numbers, other visual separators, and other [@!RFC3966] parameters (e.g., `"isub"` and `"phone-context"`) MUST NOT be used.

The grammar uses ABNF [@!RFC5234]. `"DIGIT"` is defined in [@!RFC5234].

{#fig-tel-abnf}
~~~ abnf
rpp-telephone-uri        = "tel:" rpp-global-number
                           ; restricts telephone-uri [RFC3966]
rpp-global-number        = rpp-global-number-digits [ rpp-extension ]
                           ; restricts global-number [RFC3966]
rpp-global-number-digits = "+" 1*3DIGIT "." 1*14DIGIT
                           ; restricts global-number-digits [RFC3966]
rpp-extension            = ";ext=" 1*DIGIT
                           ; restricts extension [RFC3966]
~~~
Figure: ABNF for the Phone number member

Examples of valid values are `"tel:+1.2025550100"` and
`"tel:+1.2025550100;ext=123"`. An RPP server MUST reject a Phone whose
`"number"` member value does not conform to this format.

In the Extensible Provisioning Protocol (EPP) Compatibility Profile
[@!I-D.ietf-rpp-data-objects], the Phone `"number"` member value corresponds to the EPP `<contact:voice>` or `<contact:fax>` element defined in Section 2.5 of s[@RFC5733] as follows:

- The part of the `"number"` member value after the `"tel:"` prefix and before any `";ext="` parameter (e.g., `"+49.6215550100"`) corresponds to the content of the EPP element.
- The value of the `"ext"` parameter in the `"number"` member value (e.g., `"123"`) corresponds to the value of the `"x"` attribute of the EPP element.

The EPP `"x"` attribute is of type `token` and can contain characters other than digits, whereas the `"ext"` parameter in the `"number"` member value contains only digits (see (#fig-tel-abnf)). An EPP `"x"` attribute value that contains a character other than a digit therefore has no corresponding `"number"` member value.

### Links {#links}

The Link type MUST include the "uri" member and MAY include the "kind" member.
When the "kind" member is present, its value MUST be "contact".

<!-- do we need uri links for contacts? See issue #4 -->

### Map Keys {#map-keys}

A JSContact map key MUST comply with the Id type definition in [@!RFC9553]. RPP implementations MUST use the following predefined keys:

- "org" in the "organizations" map for a single preferred organization.
- "addr" in the "addresses" map for a single preferred postal address.
- "email" in the "emails" map for the preferred email address.
- "voice" in the "phones" map for the preferred voice number.
- "fax" in the "phones" map for the preferred fax number.
- "url" in the "links" map for a preferred contact URL; the "kind" member of
  the Link object MUST NOT be set.
- "contact-uri" in the "links" map for a contact URI as defined in [@RFC8605];
  the "kind" member of the Link object MUST be set to "contact".

When internationalized and localized versions of an organization, postal address, or email exist, the internationalized version MUST be included under the predefined map key, while the localized version MUST be placed in the "localizations" map as described in (#localizations).

For any additional entry in the `"emails"` or `"phones"` map, the keys MUST be of the form `"<predefined key>-<sequential number>"`, where the sequential number is a decimal integer starting at 1 and MUST NOT contain gaps. The additional keys in the form defined here MUST only be used if there is more than one entry of a given kind. For entries in the `"phones"` map, the predefined key MUST correspond to the phone number type indicated by its `"features"` member, as specified in (#phones).

For example, a `"phones"` map containing three voice numbers and 1 fax number contains the keys `"voice"`, `"voice-1"`, `"voice-2"` and `"fax"`.

An RPP server MUST reject a Phone entry if its `"features"` member does not match the type indicated by its predefined key.

### Localizations {#localizations}

If present, localized variants of name, organization, postal address, and email MUST be added to the "localizations" map. RPP implementations MUST
expand all localizations, meaning a nested PatchObject key of the form "{key1}/{key2}/.../{keyN}" MUST NOT be used.

Each value in the `"localizations"` map MUST contain only the `"name"`, `"organizations"`, `"addresses"`, and `"emails"` members. Each of these members has the same type, map keys, and constraints as the Card member of the same name. An RPP server MUST reject a Card that contains a localization not conforming to these rules.

The internationalized form MUST contain only characters that can be represented in the 7-bit US-ASCII character set [@!RFC20]. This applies to the `"full"` member of Name, the `"name"` member of Organization, the `"value"` member of AddressComponent, and the `"address"` member of EmailAddress. A localized form MAY contain any character permitted by [@!RFC9982]. When contact information is available only in a form containing non-ASCII characters, the RPP client MUST provide a US-ASCII transliteration as the internationalized form. An RPP server MUST reject a Card whose internationalized form contains characters outside the US-ASCII character set.

An RPP server MUST support at least one localization per Card. An RPP server MAY support more localizations, as determined by server policy. An RPP server MUST reject a Card that contains more localizations than it supports. The language of each localization MUST be indicated by a [@!BCP47] language tag as the key in the "localizations" map.

The following example of a Card includes two email addresses, two voice numbers, a fax number, and a localized version of the postal address:

~~~ json
{
  "@type": "Card",
  "version": "2.0",
  "kind": "org",
  "language": "en",
  "name": {
    "full": "Example Org Admin"
  },
  "organizations": {
    "org": { "name": "Example Org" }
  },
  "addresses": {
    "addr": {
      "components": [
        { "kind": "name",     "value": "Example Street 1" },
        { "kind": "locality", "value": "Example City" },
        { "kind": "region",   "value": "Example Region" },
        { "kind": "postcode", "value": "12345" }
      ],
      "countryCode": "DE"
    }
  },
  "emails": {
    "email":   { "address": "admin@example.com" },
    "email-1": { "address": "admin@example.net" }
  },
  "phones": {
    "voice": {
      "features": { "voice": true },
      "number": "tel:+1.2025550100"
    },
    "voice-1": {
      "number": "tel:+1.2025550101;ext=1234"
    },
    "fax": {
      "features": { "fax": true },
      "number": "tel:+1.2025550199"
    }
  },
  "localizations": {
    "de": {
      "addresses": {
        "addr": {
          "components": [
            { "kind": "name",     "value": "Beispielstraße 1" },
            { "kind": "locality", "value": "Beispielstadt" },
            { "kind": "region",   "value": "Beispielregion" },
            { "kind": "postcode", "value": "12345" }
          ],
          "countryCode": "DE"
        }
      }
    }
  }
}
~~~
Figure: Example of handling localizations in JSContact

### Profile Properties {#profile-properties}

The following entries define the properties of the JSContact profile for RPP
registered in the JSContact Profile registry as described in
(#jscontact-profile-registry). The field names are those defined in
[@!RFC10050]. Entry fields with empty values are omitted:

<!-- TODO: update Restricted Attributes, for RPP a lot more properties are restricted than in the list below -->

- Property Name: version\
  Property Context: Card

- Property Name: language\
  Property Context: Card

- Property Name: kind\
  Property Context: Card\
  Restricted Enum Values: individual, org

- Property Name: name\
  Property Context: Card

- Property Name: full\
  Property Context: Name\
  Restricted Attributes: mandatory

- Property Name: organizations\
  Property Context: Card

- Property Name: name\
  Property Context: Organization\
  Restricted Attributes: mandatory

- Property Name: addresses\
  Property Context: Card

- Property Name: countryCode\
  Property Context: Address\
  Restricted Attributes: mandatory

- Property Name: components\
  Property Context: Address

- Property Name: kind\
  Property Context: AddressComponent\
  Restricted Enum Values: name, locality, region, postcode

- Property Name: value\
  Property Context: AddressComponent

- Property Name: emails\
  Property Context: Card

- Property Name: address\
  Property Context: EmailAddress

- Property Name: phones\
  Property Context: Card

- Property Name: features\
  Property Context: Phone\
  Restricted Enum Values: voice, fax

- Property Name: number\
  Property Context: Phone

- Property Name: links\
  Property Context: Card

- Property Name: kind\
  Property Context: Link\
  Restricted Enum Values: contact

- Property Name: uri\
  Property Context: Link

- Property Name: localizations\
  Property Context: Card\
  Restricted PatchObject: yes

The `"@type"` member is permitted on every JSContact object in this profile and
is therefore not listed above.

An RPP server MUST reject a Card that contains a JSContact property not listed in this section.

# JSON Schema {#json-schema}

This section defines a JSON Schema for a Card conforming to this profile, using JSON Schema draft 2020-12 [@!I-D.ietf-jsonschema-json-schema]. The schema is identified by `urn:ietf:params:rpp:schema:jscontact-profile-1.0`. Other RPP specifications that embed a Card reference the schema by this identifier.

Every object definition in the schema declares `"unevaluatedProperties": false`, so the schema rejects any member not listed in (#profile-properties). Localization entries are described by the `Card.Localization` definition (see (#localizations)). Definition keys other than `Card` are prefixed with `Card.` so that the definitions can be included in a shared `$defs` object without key collisions.

The following constraints are not expressed in the schema. An RPP server enforces them in addition to schema validation:

- the limit of 15 digits in a Phone `"number"` member value ((#phones))
- the US-ASCII restriction on the internationalized form ((#localizations))
- the validity of a language tag beyond the syntax check in `Card.LanguageTag` ([@!BCP47])
- that the predefined key is present and the sequential numbers have no gaps ((#map-keys))

Where the schema and the requirements in (#using-jscontact) differ, the requirements in (#using-jscontact) take precedence.

~~~ json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "urn:ietf:params:rpp:schema:jscontact-profile-1.0",
  "$ref": "#/$defs/Card",
  "$defs": {
    "Card": {
      "type": "object",
      "properties": {
        "@type": { "const": "Card" },
        "version": { "const": "2.0" },
        "kind": { "enum": ["individual", "org"] },
        "language": { "$ref": "#/$defs/Card.LanguageTag" },
        "name": { "$ref": "#/$defs/Card.Name" },
        "organizations": { "$ref": "#/$defs/Card.Organizations" },
        "addresses": { "$ref": "#/$defs/Card.Addresses" },
        "emails": { "$ref": "#/$defs/Card.Emails" },
        "phones": { "$ref": "#/$defs/Card.Phones" },
        "links": { "$ref": "#/$defs/Card.Links" },
        "localizations": {
          "type": "object",
          "propertyNames": { "$ref": "#/$defs/Card.LanguageTag" },
          "additionalProperties": {
            "$ref": "#/$defs/Card.Localization"
          }
        }
      },
      "required": ["@type", "version"],
      "unevaluatedProperties": false
    },
    "Card.Localization": {
      "type": "object",
      "properties": {
        "name": { "$ref": "#/$defs/Card.Name" },
        "organizations": { "$ref": "#/$defs/Card.Organizations" },
        "addresses": { "$ref": "#/$defs/Card.Addresses" },
        "emails": { "$ref": "#/$defs/Card.Emails" }
      },
      "unevaluatedProperties": false
    },
    "Card.LanguageTag": {
      "type": "string",
      "pattern": "^[A-Za-z]{1,8}(-[A-Za-z0-9]{1,8})*$"
    },
    "Card.Name": {
      "type": "object",
      "properties": {
        "@type": { "const": "Name" },
        "full": { "type": "string" }
      },
      "required": ["full"],
      "unevaluatedProperties": false
    },
    "Card.Organizations": {
      "type": "object",
      "properties": {
        "org": { "$ref": "#/$defs/Card.Organization" }
      },
      "unevaluatedProperties": false
    },
    "Card.Organization": {
      "type": "object",
      "properties": {
        "@type": { "const": "Organization" },
        "name": { "type": "string" }
      },
      "required": ["name"],
      "unevaluatedProperties": false
    },
    "Card.Addresses": {
      "type": "object",
      "properties": {
        "addr": { "$ref": "#/$defs/Card.Address" }
      },
      "unevaluatedProperties": false
    },
    "Card.Address": {
      "type": "object",
      "properties": {
        "@type": { "const": "Address" },
        "components": {
          "type": "array",
          "items": { "$ref": "#/$defs/Card.AddressComponent" },
          "allOf": [
            {
              "contains": {
                "properties": { "kind": { "const": "locality" } }
              },
              "minContains": 1,
              "maxContains": 1
            },
            {
              "contains": {
                "properties": { "kind": { "const": "region" } }
              },
              "minContains": 0,
              "maxContains": 1
            },
            {
              "contains": {
                "properties": { "kind": { "const": "postcode" } }
              },
              "minContains": 0,
              "maxContains": 1
            }
          ]
        },
        "countryCode": { "type": "string", "pattern": "^[A-Z]{2}$" }
      },
      "required": ["components", "countryCode"],
      "unevaluatedProperties": false
    },
    "Card.AddressComponent": {
      "type": "object",
      "properties": {
        "@type": { "const": "AddressComponent" },
        "kind": {
          "enum": ["name", "locality", "region", "postcode"]
        },
        "value": { "type": "string" }
      },
      "required": ["kind", "value"],
      "unevaluatedProperties": false
    },
    "Card.Emails": {
      "type": "object",
      "propertyNames": { "pattern": "^email(-[1-9][0-9]*)?$" },
      "additionalProperties": { "$ref": "#/$defs/Card.EmailAddress" }
    },
    "Card.EmailAddress": {
      "type": "object",
      "properties": {
        "@type": { "const": "EmailAddress" },
        "address": { "type": "string", "format": "email" }
      },
      "required": ["address"],
      "unevaluatedProperties": false
    },
    "Card.Phones": {
      "type": "object",
      "propertyNames": {
        "pattern": "^(voice|fax)(-[1-9][0-9]*)?$"
      },
      "additionalProperties": { "$ref": "#/$defs/Card.Phone" }
    },
    "Card.Phone": {
      "type": "object",
      "properties": {
        "@type": { "const": "Phone" },
        "number": {
          "type": "string",
          "pattern":
            "^tel:\\+[0-9]{1,3}\\.[0-9]{1,14}(;ext=[0-9]+)?$"
        },
        "features": {
          "type": "object",
          "properties": {
            "voice": { "const": true },
            "fax": { "const": true }
          },
          "unevaluatedProperties": false
        }
      },
      "required": ["number"],
      "unevaluatedProperties": false
    },
    "Card.Links": {
      "type": "object",
      "properties": {
        "url": { "$ref": "#/$defs/Card.UrlLink" },
        "contact-uri": { "$ref": "#/$defs/Card.ContactUriLink" }
      },
      "unevaluatedProperties": false
    },
    "Card.UrlLink": {
      "type": "object",
      "properties": {
        "@type": { "const": "Link" },
        "uri": { "type": "string", "format": "uri" }
      },
      "required": ["uri"],
      "unevaluatedProperties": false
    },
    "Card.ContactUriLink": {
      "type": "object",
      "properties": {
        "@type": { "const": "Link" },
        "uri": { "type": "string", "format": "uri" },
        "kind": { "const": "contact" }
      },
      "required": ["uri", "kind"],
      "unevaluatedProperties": false
    }
  }
}
~~~
Figure: JSON Schema for the RPP JSContact Profile Card

# IANA Considerations

## JSContact Profile Registry {#jscontact-profile-registry}

IANA is requested to register the following entry in the "JSContact Profile" registry [@!RFC10050]:

Name: rpp\
Version: 1.0\
Reference: (#profile-properties) of this document

TODO

# Internationalization Considerations

TODO

# Security Considerations

RPP servers should impose appropriate limits on the size and complexity of
JSContact objects received from RPP clients, including the number and size of
expanded localizations.

TODO

# Change History

RFC Editor: please remove this section before publication.

## Version 02 to 03

- Required the Card `"kind"` member to match the presence of the `"organizations"` member in the EPP Compatibility Profile (Issue #34)
- Used reserved example values in the example Card and phone number examples
- Required the Phone `"features"` member, if present, to contain exactly one
  key, and the predefined key of the `"phones"` map entry to match the phone
  number type given by `"features"` (Issue #30)
- Defined the members of a localization entry and added a JSON Schema for the Card (Issue #36)
- Based the Phone `"number"` format and its 15-digit limit on ITU-T E.164, and described its mapping to the EPP telephone number and extension in the EPP Compatibility Profile

## Version 01 to 02

- Replaced the reference to draft-ietf-calext-jscontact-profiles with RFC 10050
- Aligned with draft-ietf-regext-rdap-jscontact-27, making the RPP profile a
  subset of the RDAP JSContact profile, and made that reference informative
  (Issue #20)
- Made the Address `"countryCode"` member mandatory, removed Address `"full"`
  from the profile properties, limited the number of each AddressComponent
  kind, and made the order of street lines significant (Issue #19)
- Restricted the internationalized form to US-ASCII and required RPP servers to
  support at least one localization, with additional localizations subject to
  server policy (Issue #6)
- Allowed multiple email addresses and voice and fax numbers using sequentially
  numbered map keys (Issue #5)
- Required the Phone `"number"` member to be a `"tel"` URI (RFC 3966)
  restricted to the Extensible Provisioning Protocol (EPP) telephone number
  format, and added ABNF for it
- Added the terms internationalized form and localized form
- Permitted the `"@type"` member on every JSContact object and corrected the
  Organization member to `"name"`
- Made the Card `"kind"` member optional
- Converted the profile properties table into a list using the RFC 10050 field
  names
- Referenced RFC 8605 for the `"contact-uri"` map key
- Added the Card `"version"` member to the profile properties
- Required RPP servers, instead of client validation, to reject a Card
  containing properties outside the profile

## Version 00 to 01

- Fixed duplicate text (Issue #14)


{backmatter}

<reference anchor="ITU.E164" target="https://www.itu.int/rec/T-REC-E.164">
  <front>
    <title>The international public telecommunication numbering plan</title>
    <author>
      <organization>International Telecommunication Union</organization>
    </author>
    <date month="November" year="2010"/>
  </front>
  <seriesInfo name="ITU-T Recommendation" value="E.164"/>
</reference>

{numbered="false"}
# Acknowledgements

TODO
