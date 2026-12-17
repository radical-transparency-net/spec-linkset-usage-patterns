# RT-P02: Profile Composition

## Pattern Name

[RT-P02: Profile Composition][RT-P02]

## Goal

The objective of this pattern is to facilitate the granular detection of compatibility, mismatches, and instances of non-conformance within digital assets. By utilising a recursive hierarchy of profile declarations, systems achieve "Radical Transparency," where the specific technical expectations and interoperability affordances of an asset are explicitly discoverable and machine-actionable.

## Motivation

The creation by simple declaration of new profiles is intentionally open-ended and low-cost. The practice encourages anyone to explicitly declare "what they actually created" as conforming to a formal design specification, even if that turns out to be a one-of-a-kind. The concept behind radical transparency actively encourages this "declare your own norms" approach above the current practice to "hide all design". 

To enable this approach the [RT-P01] pattern requires nothing more than the construction of a solid profile-uri within one's own domain authority, not a standardisation committee or complex governance framework. While those obviously have their role, and are not excluded from any trustful Radical Transparency approach, they can be overwhelming. This perception should never become an excuse for not having actual profile declarations.

Obviously, when profiles can be created as easily as web pages, some post-creation alignment technique is due to allow discovering equivalence or composition of profiles through some description of the relation between them.

To achieve this, the _profile composition_ pattern offers a clear strategy to infer interoperability declarations from encoded linkset relations between `<profile-uri>`s.

## Relation to other patterns

[RT-P02] depends upon [RT-P01] being in place. The former actually supports a large scale deployment of the latter by providing a mechanism to compose profiles into larger sets, thereby inferring conformity in a predictable way.


## Encoding

Profiles can express being composed of others through having `rel=http://schema.org/hasPart` link relations to those composing parts.  

The semantic interpretation of such composition is to read the declaration of conformance of any resource to a composing profile to include the implied declaration of conformance to the member profiles (`hasPart`) it holds.

So in this pattern one would find the encoding in HTTP-headers.

<aside class="httpexchange" title="Profile declaration" id="composite-profile-declaration">

**Request**
```http
HEAD <resource-uri> HTTP/1.1
```

**Response**
```http
HTTP/1.1 200 OK
Link: <composite-profile-uri>; rel=profile
```

</aside>

An additional exchange retrieves the composition.

<aside class="httpexchange" title="Composition declaration" id="profile-composition-declaration">

**Request**
```http
HEAD <composite-profile-uri> HTTP/1.1
```

**Response**
```http
HTTP/1.1 200 OK
Link: <member-01-profile-uri>; rel=http://schema.org/hasPart
Link: <member-02-profile-uri>; rel=http://schema.org/hasPart
```

</aside>

to actually mean that the original `<resource-uri>` is conforming to all of the profiles: `<composite-profile-uri>`, `<member-01-profile-uri>`, and `<member-02-profile-uri>`


## Sketch

![profile composition graph](./rt-p02-profile-composition.svg)  
*Sketch of the linkset-usage-pattern for profile-composition* 



## Link Relations Used

The following link relations are in use to connect composing profiles to their members:

| Relation Type	                | Specification Source                          | Technical Function | 
| :---------------------------- | :---------------------------------------------| :----------------- |
| `rel=http://schema.org/hasPart` | [schema:hasPart](http://schema.org/hasPart)   | Declares that a profile is composed of (or includes) another profile, triggering the inference logic.
| `rel=profile`                   | [RFC 6906]                                    | Declares conformity of the asset to the composite profile ([RT-P01]).
| `rel=type`                      | [RFC 6903]                                    | (Optional) Explicitly types a resource as a profile (`http://www.w3.org/ns/dx/prof/Profile`), clarifying the role of the URI in the chain.
| `rel=describedby`               | [powder-dr]                                   | (Optional) Points from a profile URI to its human- and/or machine-readable description.


See [IANA Link relations][IANA relreg].


### Design Consideration: Avoiding Hierarchy Confusion 

This pattern [RT-P02] specifically utilises `schema:hasPart` instead of the structural `rel="item"` ([RFC 6573]). 

This distinction is made to prevent conceptual collision with patterns for structural decomposition ([RT-P08]) and life-cycle management ([RT-P09]):

**Structural Logic ([RT-P05]/[RT-P08]/[RT-P09])** These patterns use `rel="item"` and `rel="collection"` for navigating groups (e.g., a catalogue to a dataset or a time-series to a release). In these cases, the "logical containment" is embodied by the collection.

**Semantic Logic ([RT-P02])** In profile composition, the specific (composite) profile "contains" the more general components. By using `hasPart`, the semantics of "presumed inclusion" (inheritance) remain distinct from the purely hierarchical splitting of linksets.

## Inference Logic and Recursive Discovery

### The Inference Mechanism

Machine agents SHALL infer conformance by following a recursive discovery chain. Upon fetching an `Asset` URI and discovering a `rel="profile"` the agent MUST fetch the `Profile` URI. 

The agent SHALL then inspect this response on the `Profile` URI for the following:

- Any `rel=type` to `<http://www.w3.org/ns/dx/prof/Profile>` testifying of its role and purpose.
- Any `rel=http://schema.org/hasPart` link-relations it has to other profiles.
- Any `rel=describedby` link-relations it declares to more semantic and tuned representations that completes the available semantic understanding of the profile.

The agent SHALL continue doing so recursively for the additional Profile URI it encounters in the process.

### Inference Rule Set (Conformance Detection Script)

The following illustrates how a resource's conformance to a profile can be declared in multiple hops.

<aside class="httpexchange" title="Resource declares conformance to profile">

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

<aside class="httpexchange" title="Profile declares its composition">

The following demonstrates inspecting HTTP-headers for [MarineInfo.org](https://marineinfo.org/) assets.

**Response**
```http
HTTP/1.1 200 OK
Link: <2nd-profile-uri>; rel=http://schema.org/hasPart
```

</aside>

_Optionally_, both profiles can be explicitly _typed_ as shown below using `<2nd-profile-uri>` as an example.

<aside class="httpexchange" title="Profile is explicitly typed">

**Request**
```http
HEAD <2nd-profile-uri> HTTP/1.1
```

**Response**
```http
HTTP/1.1 200 OK
Link: <http://www.w3.org/ns/dx/prof/Profile>; rel=type
```

</aside>

One can infer that `<resource-uri>` conforms to `<2nd-profile-uri>`, not only to `<profile-uri>`

## Implementation example

The following demonstrates inspecting HTTP-headers for [MarineInfo.org](https://marineinfo.org/) assets.

### Resource Inspection:

<aside class="httpexchange" title="MarineInfo resource inspection" id="marineinfo-resource-inspection">

**Request**
```http
HEAD /id/dataset/90 HTTP/1.1
Host: marineinfo.org
```

**Response**
```http
HTTP/1.1 200 OK
Content-Type: text/turtle; charset=UTF-8
Link: <https://marineinfo.org/profiles/dataset>; rel=profile
```

</aside>


### Profile Inspection:

<aside class="httpexchange" title="MarineInfo profile inspection" id="marineinfo-profile-inspection">

**Request**
```http
HEAD /profiles/dataset HTTP/1.1
Host: marineinfo.org
```

**Response**
```http
HTTP/1.1 200 OK
Content-Type: text/turtle; charset=UTF-8
Link: <http://www.w3.org/ns/dx/prof/Profile>; rel=type
Link: <https://marineinfo.org/profiles/dataset>; rel=describedby
Link: <https://semiceu.github.io/DCAT-AP/>; rel=http://schema.org/hasPart
```

</aside>





[RFC 6573]: https://www.rfc-editor.org/info/rfc6573                             "RFC 6573 Item/Collection Relations"
[RFC 6903]: https://www.rfc-editor.org/info/rfc6903                             "RFC 6903 Additional Link Relations"
[RFC 6906]: https://www.rfc-editor.org/info/rfc6906                             "RFC 6906 The 'profile' Link Relation"
[IANA relreg]: https://www.iana.org/assignments/link-relations/                 "IANA register of Link Relations"
[powder-dr]: https://www.w3.org/TR/powder-dr/                                   "Protocol for Web Description Resources (POWDER): Description Resources"
[RT-P01]: ./rt-p01-profile-declaration.md                                       "Profile Declaration"
[RT-P02]: ./rt-p02-profile-composition.md                                       "Profile Composition"
[RT-P05]: ./rt-p05-subsetting-api.md                                            "Subsetting API"
[RT-P08]: ./rt-p08-large-linksets.md                                            "Large Linksets"
[RT-P09]: ./rt-p09-release-links.md                                             "Linking versions and releases"
