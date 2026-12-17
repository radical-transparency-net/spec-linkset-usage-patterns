# RT-P01: Profile Conformity Declarations

## Pattern Name

[RT-P01: Profile Conformity Declaration][RT-P01]

## Goal

The objective of this design pattern is to resolve the "interoperability paradox" by mandating a mechanism for the definitive, automated detection of non-interoperability. To establish reliable data exchange, systems must first possess the capacity to detect mismatches, compatibility gaps, and non-conformance. This pattern enforces a model of <dfn data-abbr="RT">Radical Transparency</dfn>, where the explicit exposure of declared conformity-to-profile serves as the foundational prerequisite for establishing verified, multi-layered compatibility across heterogeneous digital ecosystems.

## Motivation

The requirement for interoperability transcends simple data exchange; it necessitates a structured alignment of technical expectations. In architectural practice, this is best understood through the lens of layered requirements.

> **The OSI-Stack Analogy**: This kind of declaration should be viewed as a logical extension of the tiered approach laid down by the <dfn data-abbr>Open Systems Interconnection</dfn> model. There, lower-layer protocol-headers are consistently declaring the nature of their payload, thus unambiguously activating the correct next-layer protocol. While HTTP continues to follow that pattern through its `Content-Type` header, that practice actually assumes it fits its role of being the final presentation-layer, directly serving human consumption.  This assumption fails to take into account the contemporary reality: HTTP has become an application delivery platform, is tunneling even higher-layer APIs like a true transport layer, and is serving not humans but bots and automated systems with API responses, possibly semantically rich. In this world, the failure to declare and verify conformity creates a break in this clear declarative chain. Without this, we fail to catch mismatches in schema, protocol, or constraints, and make the workings of upper layers of semantic exchange inherently unreliable. Leaving the solution to an AI-driven statistical inference based on estimated likelihood is needlessly introducing noise and lack of accountability.

### The Problem Space

"Standards" are frequently insufficient for achieving guaranteed interoperability because they are designed for broad applicability, often containing numerous variables, optional parameters, and unrestricted payloads. In contrast, a `Profile` is a conceptual entity that captures the totality of guaranteed expectations for a digital asset. The architecture utilises a `Profile` to narrow down the variables within a standard, thereby increasing agreement, certainties, and practical utility.

### Radical Transparency

The movement toward Radical Transparency shifts the architectural burden from assumed compatibility to declared and verifiable compatibility. By making the conformity of any digital asset—be it a dataset, web service, or the standard itself—discoverable and machine-actionable, we move toward an evidence-driven interoperability framework.


## Encoding

### @LVL0: Pure declaration

Profile declarations are made using the profile link relation ([RFC 6906][RFC 6906]).

<aside class="httpexchange" title="Profile declaration" id="check-resource-headers">

**Request**
```http
HEAD <resource-uri> HTTP/1.1
```
**Response**
```http
HTTP/1.1 200 OK
Link: <profile-uri>; rel=profile
```
</aside>

As Ludwig Wittgenstein's quote "meaning is use" would have it: the use of the profile-uri inside a profile-declaration gives it its meaning. Any resource declaring its conformance to a profile-uri, creates it as such: allowing to compare conformances, and reliably predict available affordances to any client.

### @LVL1: Resolve and add type definition

Additional minor effort should be considered. Through the following extra provisioning, the introduction of any profile-uri adds clear intentionality and thus trust.

A profile <dfn data-abbr>Uniform Resource Identifier</dfn> itself should resolve (i.e., be dereferenceable and provide an actual response when receiving an HTTP request).

In that response, an extra HTTP `Link` header should expose its type as a profile concept using the lightweight `Profile` class from W3C DX-PROF ([dx-prof]):

<aside class="httpexchange" title="Profile type declaration" id="profile-type-declaration">

**Request**
```http
HEAD <profile-uri> HTTP/1.1
```

**Response**
```http
HTTP/1.1 200 OK
Link: <http://www.w3.org/ns/dx/prof/Profile>; rel=type
```

</aside>

<aside class="note" title="Design note on prof:Profile">

Typing the profile URI with `<http://www.w3.org/ns/dx/prof/Profile>` cleanly denotes the conceptual class `Profile` without forcing any specific validation schema or RDF profile-description format (delegating formal descriptions to `@LVL2` via `rel="describedby"`).

</aside>

### @LVL2: Provide description

Finally, to more elaborately describe the profile and its intended use, this response can link to a separate profile-description resource:


<aside class="httpexchange" title="Profile description discovery" id="profile-description-discovery">

**Request**
```http
HEAD <profile-uri> HTTP/1.1
```

**Response**
```http
HTTP/1.1 200 OK
Link: <http://www.w3.org/ns/dx/prof/Profile>; rel=type
Link: <profile-description-uri>; rel=describedby
```

</aside>

The body of such a description resource should cover its intentions and provided guarantees. Additionally it can contain or link to resources that allow formal validation of the declared conformance.

Note that the `<profile-uri>` itself can fulfil this role.

Finally, the format approach to use for these actual profile descriptions is deliberately not a part of this pattern. Many such competing profile-description approaches exist, and are proving to be useful in different application domains (e.g. [dx-prof] and [ro-crate]). 

The usefulness of this pattern does not require us to narrow down to only one of them. Quite the opposite: by applying the same pattern of 'declaring its conformance' to the meta level profile-description-profile that choice remains open without breaking core interoperability



## Sketch

<figure>
	<img src="./rt-p01-profile-declaration.svg" alt="profile declaration graph">
	<figcaption>Illustration of RT-P01</figcaption>
</figure>

## Link Relations Used

The following link relations are mandated for declaring conformity.

| Relation Type	| Specification Source	| Technical Function | 
| ------------- | ----------------------| ------------------ |
| `rel="profile"`	| [RFC 6906 - The 'profile' Link Relation Type][RFC 6906] | Identifies the conceptual entity (the profile) to which the asset claims to conform.
| `rel="type"`        | [RFC 6903 - Additional Link Relation Types][RFC 6903] | (Optional) Explicitly types a resource as a profile (`http://www.w3.org/ns/dx/prof/Profile`), clarifying the role of the URI in the chain.
| `rel="describedby"` | [W3C Protocol for Web Description Resources][powder-dr] | (Optional, @LVL2) Points from the profile URI to a human- and/or machine-readable profile description resource.


See [IANA Link relations][IANA relreg].


## Broader Alignment

This pattern aligns with international standards to ensure cross-domain utility.

* [OGC API - Processes][OGCAPI]: We map the pattern to the `/conformance` and `/processes` endpoints. This specifically adheres to Requirement 6 (/req/core/conformance-success) of the OGC API - Processes standard, which mandates the declaration of conformance classes via URIs. Furthermore, the retrieval of process metadata aligns with Requirement 11 (/req/core/process-list-success).

* [CDIF v1.1][CDIF] Alignment: This pattern supports CDIF by providing the automated, evidence-driven techniques necessary for data spaces where manual interoperability verification is unscalable.


## Variants and equivalence

The strict recommendation in this pattern is to encode it using web-linking with `rel=profile`.

Consistent with [Jon Postel’s Robustness Principle](https://en.wikipedia.org/wiki/Robustness_principle) it is important to understand existing alternatives that are in use to express the equivalent conformance declaration.

**Alternative 1** The mime-type format allows for key-value style parameters to be added, some use this to declare a 'profile'
 
<aside class="httpexchange" title="Profile media type parameter" id="profile-media-type-parameter">

**Request**
```http
GET <resource-uri> HTTP/1.1
```

**Response**
```http
HTTP/1.1 200 OK
Content-Type: <main>/<subtype>; profile="<profile-uri>"
```

</aside>

> **Scope Note (Resource vs. Representation):** Note that `Content-Type; profile=...`—as well as W3C [Content Negotiation by Profile][dx-prof-conneg]—strictly profiles the returned *representation* (media-type serialisation), whereas `Link: <profile-uri>; rel="profile"` scopes conformity to the link `anchor` resource (either the conceptual resource or a specific variant URI acting as its own resource). See *Profiling Resources vs. Representations* in [the Master Overview][RT-intro].

**Alternative 2** RDF triple syntax captures conformity declarations through `dct:conformsTo`.

```turtle
@prefix dct: <http://purl.org/dc/terms/>.

<resource-uri> dct:conformsTo <profile-uri>
```

**Alternative 3** The link-relations RFC allows non-registered relation-types to simply use full URI syntax. In combination with the above Dublin Core predicate, an equivalent encoding could be achieved through:
 

<aside class="httpexchange" title="Conformance relation URI" id="conformance-relation-uri">

**Request**
```http
HEAD <resource-uri> HTTP/1.1
```

**Response**
```http
HTTP/1.1 200 OK
Link: <profile-uri>; rel="http://purl.org/dc/terms/conformsTo"
```

</aside>


## Implementation Example

The following demonstrates a standard header discovery using a MarineInfo.org asset.

<aside class="example" title="MarineInfo profile discovery" id="marineinfo-profile-discovery">

**Request**
```http
HEAD /id/dataset/90 HTTP/1.1
Host: marineinfo.org
```

**Response**
```http
HTTP/1.1 200 OK
Content-Type: text/turtle; charset=UTF-8
Link: <https://semiceu.github.io/DCAT-AP/>; rel=profile
```

</aside>





[RFC 6903]: https://www.rfc-editor.org/info/rfc6903                             "RFC 6903 Additional Link Relations"
[RFC 6906]: https://www.rfc-editor.org/info/rfc6906                             "RFC 6906 The 'profile' Link Relation"
[dx-prof]: https://www.w3.org/TR/dx-prof/                                       "The Profiles Vocabulary"
[dx-prof-conneg]: https://www.w3.org/TR/dx-prof-conneg/                         "Content Negotiation by Profile"
[ro-crate]: https://w3id.org/ro/crate/1.2                                       "The RO-Crate 1.2 Profile"
[IANA relreg]: https://www.iana.org/assignments/link-relations/                 "IANA register of Link Relations"
[OGCAPI]: https://docs.ogc.org/is/18-062r2/18-062r2.html                        "OGC API - Processes - Part 1: Core"
[CDIF]: https://cross-domain-interoperability-framework.github.io/cdifbook/     "CDIF v1.1 Handbook"
[powder-dr]: https://www.w3.org/TR/powder-dr/                                   "Protocol for Web Description Resources (POWDER): Description Resources"
[RT-intro]: ./rt-patterns-overview.md                                           "Linkset Patterns Overview"
[RT-P01]: ./rt-p01-profile-declaration.md                                       "Profile Declaration"
