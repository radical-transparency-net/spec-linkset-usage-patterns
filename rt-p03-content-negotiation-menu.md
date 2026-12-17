# RT-P03: Content Negotiation Menu

## Pattern Name

[RT-P03: Content Negotiation Menu][RT-P03]


## Goal

The objective of this design pattern is to resolve the mostly "hidden nature" of content negotiation implementations on the web. 

To complement the existing practice this pattern encourages such implementations to expose the available variants and its possible interplay with redirection-practices. 


## Motivation

### Half-sided "negotiation" 

In standard HTTP content negotiation there is actually only a very limited level of negotiation dialogue going on. Compared to the food-ordering conversation in a restaurant which starts with asking and browsing the menu of what is available, or even be guided to suggestions by a helpful waiter, the web model more reflects the reality of ordering a drink at a noisy high-throughput festival bar: you get to shout your preferred order, but will have to content yourself with whatever you get back. 

Indeed, being confined to only one request-response cycle, the client can express its preference in HTTP `Accept` headers, but still has to simply deal with how the server justifies its best offer to satisfy that. Through this linkset pattern the service (and its both-sides negotiability) can be augmented.  By slipping in a linkset that encodes the menu of availability in the response header, a client can actively decide whether an alternative additional request promises to better fit its scenario. 

### The "Broken Chain" Problem

The real world implementations of content negotiation often rely on the `303 See Other` status code to redirect a client from a _conceptual URI_ (the abstract identity of a resource) to a _representation URI_ (a specific file format like .ttl, .jsonld, or .html).

This mechanism creates a "Broken Chain" phenomenon for machine agents. Upon following the redirect, the agent arrives at a specific representation but often loses the state and context of the original _conceptual URI_. Without explicit protocol-level signaling, the agent becomes "stranded" on a single variant, losing visibility of the "menu" of other available representations and the semantic metadata associated with the conceptual identity.

The Radical Transparency (RT) framework solves this by enforcing an Identity Anchor within the representation layer, by utilising `rel="self"` for identity persistence. The server thereby ensures that the chain of identity remains unbroken and that the full "representation menu" remains discoverable post-redirect.


## Applicability

This pattern SHOULD be applied to any resource within an interoperable data space that:

* Exposes a _conceptual URI_ representing a distinct entity or digital asset.
* Provides multiple representations (variants) through HTTP content negotiation.


## Encoding

To ensure machine-actionable transparency, implementations MUST adhere to a number of exposed link-relations at both the conceptual and representation levels. 

Additionally, this pattern strongly suggests to explicitly introduce the variant menu level (the linkset)
This leads to benefits for both design (overview and manageability) and operational (materialisation and cacheability) aspects of this pattern.

### Conceptual Resource Level (Identity)

When a client accesses a _conceptual URI_ (i.e. one supporting content negotiation), the server MUST signal the availability of the alternative representations during the response or redirection process.

<aside class="httpexchange" title="Conceptual resource alternatives" id="conceptual-resource-alternatives">

**Request**
```http
HEAD <concept-uri> HTTP/1.1
```

**Response**
```http
HTTP/1.1 200 OK
Link: <variant1-uri> ; rel=alternate; type={mime1}; language={lang1}; profile={prof1}
Link: <variant2-uri> ; rel=alternate; type={mime2}; language={lang2}; profile={prof2}
Link: <variantN-uri> ; rel=alternate; type={mimeN}; language={langN}; profile={profN}
```

<aside class="note">
The applied parameters for the effective negotiation (by mimetype, language or profile) are to be independently provided in the link-relation.
</aside>

### Representation Variant Level (Content)

Every representation variant (regardless of it being arrived at through any, one, or multiple redirects) MUST include the HTTP Link headers that anchor the variant back to the resource graph:

<aside class="httpexchange" title="Representation identity link" id="representation-identity-link">

**Request**
```http
HEAD <representation-uri> HTTP/1.1
```

**Response**
```http
HTTP/1.1 200 OK
Link: <concept-uri>; rel=self
```

</aside>


### Variant Menu Level (Options)

The above link-relations can be coded into a reusable central linkset that functions as a local navigation map between all these resources. This linkset then materialises this "menu of variants".

In that case all URI playing a role in the pattern (i.e. the concept-resource, all representation-variants and the variant-menu) should simply refer to that available variant-menu-linkset through:

<aside class="httpexchange" title="Variant menu links" id="variant-menu-links">

**Request**
```http
HEAD <uri> HTTP/1.1
```

**Response**
```http
HTTP/1.1 200 OK
Link: <variant-menu-lsjson-uri> ; rel=linkset; type="application/linkset+json"
Link: <variant-menu-lstext-uri> ; rel=linkset; type="application/linkset"
```

And additionally have it map out the relative roles and relations, shown in `application/linkset+json` syntax below:
And additionally have it map out the relative roles and relations, shown in `application/linkset+json` syntax below:

```
{ "linkset":
  [
    { "anchor"   : "<concept-uri>",
      "alternate": [
        {"href"    : "<alternate-variant1-uri>",
         "type"    : "{mime1}",
         "language": "{lang1}", 
         "profile" : "{prof1}"
        },
        ... other available alternate variants described and listed here
      ]
    },
    { "anchor"   : "<alternate-variant1-uri>",
      "self"     : [ {"href": "<concept-uri>"} ]
    }, 
    .... other alternat-variant-uri listed and linked to rel=self here
  ]
}

```

And in `application/linkset` syntax as follows:

```
<concept-uri>
   ; rel="self"
   ; anchor="<alternate-variant1-uri>",
<alternate-variant1-uri>
   ; rel="alternate"
   ; type="{mime1}"
   ; language="{lang1}"
   ; profile="{prof1}"
   ; anchor="<concept-uri>",

... above repeated for N variants

```

### Note on search index optimisation and rel=canonical

A close relative to the `rel=self` relation is the `rel=canonical`, introduced in [RFC 6596][RFC 6596] to mark the _preferred URI_ to use for a specific resource:

> In regard to the link relation type, "canonical" can be described informally as the author's preferred version of a resource.  More formally, the canonical link relation specifies the preferred <dfn data-abbr>Internationalized Resource Identifier</dfn> from a set of resources that return the context IRI's content in duplicated form.  Once specified, applications such as search engines can focus processing on the canonical, and references to the context (referring) IRI can be updated to reference the target (canonical) IRI.

The prime application domain targeted here has clearly been search engines. Given the textual references and the list of cited implementations in [appendix A of the RFC](https://www.rfc-editor.org/info/rfc6596/#appendix-A) this search engine application-domain is likely even the sole trigger for this: avoiding some cannibalisation of "search-index-ranking" caused by the avoidable competition introduced by variants of essentially the same content from the same source.

It should be clear the chosen `rel=self` label in this pattern is distinct from this, targeting the 'identifier' role, the one resource that caters for content negotiation, not simply the 'preferred' one. 

Still, in cases where search engine references are important for your resources, adding `rel=canonical` to the pattern should surely be considered. In such cases it should typically either (i) duplicate the resource marked as `rel=self` or (ii) aim for the human focus of search engine use and directly mark the human-oriented variant (typically `type=text/html`).


## Sketch

![conneg menu graph](./rt-p03-content-negotiation-menu.svg)  
*Sketch of the linkset-usage-pattern for content-negotiation menu's* 


## Link Relations Used

The following link relations are in use to describe the links between a core conneg supporting identity and the alternatives it offers:

| Relation Type	| Specification Source	| Technical Function | 
| ------------- | ----------------------| ------------------ |
| `rel="self"`	| [RFC 4287 - Atom Syndication Format][RFC 4287] | Acts as the Identity Anchor at each negotiation endpoint; it links the specific variants back to the central conceptual URI to restore the "Broken Chain" after redirects
| `rel="alternate"`	| [RFC 8288 - Web Linking][RFC 8288] | Signals the availability of alternative representation variants (such as Turtle, JSON-LD, or HTML) for the conceptual resource
| `rel="linkset"`	| [RFC 9264 - Linkset][RFC 9264] | Refers to the external Variant Menu (the linkset) in which all available options and their interrelationships are summarized in a machine-readable format.
| `rel="canonical"`	| [RFC 6596 - The Canonical Link Relation][RFC 6596] | Refers to the authors' _preferred_ variant. The one that is typically returned by search engines.


See [IANA Link relations][IANA relreg].


## Implementation Example: MarineInfo Case Study

In this scenario, a machine agent requests the identity resource for a specific marine observation.

| Type | URI |
| --- | --- |
| Conceptual URI | https://marineinfo.org/id/institute/36 |
| Target Variant | https://marineinfo.org/id/institute/36.html |
| Target Variant | https://marineinfo.org/id/institute/36.ttl |
| Target Variant | https://marineinfo.org/id/institute/36.jsonld |
| Variant Menu | https://marineinfo.org/id/institute/36-ls.json |

### Conneg Request for text/turtle

The client requests the conceptual resource with a preference for Turtle.
The server redirects the agent while providing the linkset context.

<aside class="httpexchange" title="Turtle content negotiation" id="turtle-content-negotiation">

**Request**
```http
HEAD /id/institute/36 HTTP/1.1
Host: marineinfo.org
Accept: text/turtle
```

**Response**
```http
HTTP/1.1 303 See Other
Location: https://marineinfo.org/id/institute/36.ttl
Link: <https://marineinfo.org/id/institute/36-ls.json>; rel="linkset"; type="application/linkset+json"
```

</aside>


### Representation Delivery with Menu Provisioning

The agent fetches the Turtle representation. 
The response headers MUST restore the "Broken Chain" by providing the identity anchor and the alternate menu.

<aside class="httpexchange" title="Turtle representation delivery" id="turtle-representation-delivery">

**Request**
```http
HEAD /id/institute/36.ttl HTTP/1.1
Host: marineinfo.org
Accept: text/turtle
```

**Response**
```http
HTTP/1.1 200 OK
Content-Type: text/turtle
Link: <https://marineinfo.org/id/institute/36-ls.json>; rel="linkset"; type="application/linkset+json"
```

</aside>


### Menu Delivery (Linkset retrieval)

The agent can additionally check for the availability of other variants through the following interaction.

<aside class="httpexchange" title="Variant menu retrieval" id="variant-menu-retrieval">

**Request**
```http
GET /id/institute/36-ls.json HTTP/1.1
Host: marineinfo.org
Accept: application/linkset+json
```

**Response**
```http
HTTP/1.1 200 OK
Content-Type: application/linkset+json

{ "linkset":
  [
    { "anchor"   : "https://marineinfo.org/id/institute/36",
      "alternate": [
        {"href"    : "https://marineinfo.org/id/institute/36.ttl",
         "type"    : "text/turtle; charset=utf-8"
        },
        {"href"    : "https://marineinfo.org/id/institute/36.jsonld",
         "type"    : "application/ld+json"
        },
        {"href"    : "https://marineinfo.org/id/institute/36.html",
         "type"    : "text/html; charset=utf-8"
        }
      ]
    },
    { "anchor"   : "https://marineinfo.org/id/institute/36.ttl",
      "self"     : [ {"href": "https://marineinfo.org/id/institute/36"} ]
    }, 
    { "anchor"   : "https://marineinfo.org/id/institute/36.jsonld",
      "self"     : [ {"href": "https://marineinfo.org/id/institute/36"} ]
    }, 
    { "anchor"   : "https://marineinfo.org/id/institute/36.html",
      "self"     : [ {"href": "https://marineinfo.org/id/institute/36"} ]
    }
  ]
}
```

</aside>



[RFC 4287]: https://www.rfc-editor.org/info/rfc4287                             "RFC 4287 The Atom Syndication Format"
[RFC 6596]: https://www.rfc-editor.org/info/rfc6596                             "RFC 6596 The Canonical Link Relation"
[RFC 8288]: https://www.rfc-editor.org/info/rfc8288                             "RFC 8288 Web Linking"
[RFC 9264]: https://www.rfc-editor.org/info/rfc9264                             "RFC 9264 Linksets"
[IANA relreg]: https://www.iana.org/assignments/link-relations/                 "IANA register of Link Relations"
[RT-P03]: ./rt-p03-content-negotiation-menu.md                                  "Content Negotiation Menu"
