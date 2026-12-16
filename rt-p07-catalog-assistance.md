# RT-P07 :: Catalogue Assisted Resource Exposure

## Pattern Name

[RT-P07 :: Catalogue Assisted Resource Exposure][RT-P07]

## Goal

The objective of this pattern is to delegate the granular exposure and discovery of digital assets to specialised catalogues, registers, or stream-based interfaces (such as DCAT, OGC API - Records, Subsetting API services, or dedicated harvesting services). By marking these catalogues as authoritative entry points within the host-wide discovery layer ([RT-P06]), providers can ensure that machine agents find the most efficient path to harvest or search large-scale collections without overwhelming static sitemaps.

## Motivation

The pattern for host-wide discovery [(RT-P06)][RT-P06] offer a simple and straightforward approach to mixin link-relation annotations into sitemaps. However, real-life service deployments make us additionally consider scaling challenges, typical hierarchy of resourcetypes and varying needs or goals for crawler activities or search-engine indexing:

* Scalability Limits: The Sitemap protocol is capped at 50,000 entries per file (or 50MB per file, if the average size per entry exceeds 1KB). This is insufficient for domains hosting millions of records or dynamic subsets. The sitemap protocol offers a hierarchical index file to mediate this limit, but offers no further application advise in mapping that to the common APIs that typically assist in such large scale publication of resources.
* Search vs. Crawl: Large collections often require query-based access (e.g., spatial filters in STAC or OGC Records) rather than linear crawling.
* Bot Efficiency: Specialised catalogues provide richer metadata "hints" (profiles) that allow bots to skip irrelevant sub-collections early in the discovery process.
* The Balancing Act: This pattern allows architects to choose the "optimal bucket" for their data. If a domain lacks a Subsetting API (RT-P05), it may keep more detail in the sitemap. Conversely, the presence of a robust API catalogue (RFC 9727) allows the sitemap to remain "lean and mean" by simply pointing to its root.

### The digital ecosystem hierarchy

Modern data providers do not serve a flat list of files; they manage a complex hierarchy of digital assets. To navigate this effectively, machine agents must distinguish between various resource roles:

* **Entry Points**: Static landing pages or single-page application (SPA) frontends that serve human users.
* **Service Gateways**: API endpoints and catalogue roots (e.g., OGC Records, STAC) that act as authoritative brokers for sub-collections.
* **Aggregated Assets**: Datasets and catalogue dumps provided as bulk downloads for initial harvesting.
* **Granular Resources**: Individual records, metadata files ([RT-P04]), and dynamic data fragments ([RT-P05]).

To prevent crawlers from getting lost in this hierarchy, [RT-P07] utilises the Sitemap Index hierarchy. Instead of a single massive file, providers use a sitemap-index.xml to delegate specific sub-domains of the host to dedicated sitemaps that can both list and serve as alternatives to catalogues or dedicated APIs. In combination with conformity declarations through [RT-P01] this structural "hand-over" ensures that a general web-bot finds the gateway, while a specialised harvester (like an LDES client) follows the rel="profile" link to initiate deep harvesting.


## Relation to other patterns

[RT-P07] does not exist in isolation; it functions as the structural glue between host-wide discovery and granular interaction:

* [RT-P06] Integration: It extends the host-wide discovery by specialising the sitemap entries. While P06 says "I have resources," P07 says "For these specific resources, consider using this specialist API."
* [RT-P01] Dependency: A machine agent relies on the `rel=profile` declaration within the sitemap to recognise that a URI is not just a page, but a catalogue adhering to a known standard (like DCAT or OGC).
* [RT-P05] Connection: When a catalogue exposes dynamic subsetting capabilities, it functions as a Subsetting API. RT-P07 provides the link to the service base, which in turn provides the `rel=collection` anchors for individual fragments.


Also, this approach aligns with the recommendations of the [ODIS Book](https://book.odis.org/gettingStarted.html#creating-a-sitemap) and taps into actual sitemap generation support that is already implemented in some subsetting-API systems.


## Encoding 

This pattern implements the "hand-over" from the general sitemap to the specialised catalogue using the ResourceSync/Signmap extension elements (`rs:ln`).

To do this, it introduces a sitemap-hierarchy that allows to mimic the 'collection' or 'containment' relation API-endpoints have to detailed resources they produce. This allows to treat these sitemaps as 'alternative' representations for those API-endpoints. Following the asymmetric identity model of [RT-P03], the live API or LDES feed acts as the primary conceptual resource (pointing to its static sitemap projection via `rel="alternate"`), while the static sitemap variant anchors itself back to that primary service identity via `rel="self"`. Applied to itself, this approach suggests the well-known api-catalog itself, which is expected to list all local API-endpoints, should also receive such a sitemap.xml counterpart to be placed in the hierarchy.

To implement catalogue-assisted exposure, providers MUST follow these rules:
* Bootstrap: provide a root sitemap-index conform to [sitemaps-org] 
* Catalogue of Catalogues: an [RFC 9727]-compatible `api-catalog` MUST be provided and listed in the sitemap hierarchy. Its content SHOULD also be reflected in a dedicated sitemap.xml alternate, which should be referenced in the sitemap hierarchy. The `<rs:ln>` element should be used to mark this resource with the `rel=api-catalog`.
* Catalogue Registration: Every authoritative catalogue on the system SHOULD be listed in the above `api-catalog`, and CAN provide itself as an alternate in sitemap.xml format.
* Mandatory Profiling: To enable machine-actionability, each entry SHOULD declare its conformity via `rel=profile` relations. In the various sitemap.xml these SHOULD be encoded through `<rs:ln>` elements.

### Design Considerations: The Balancing Act of Exposure

The boundary between host-wide sitemaps ([RT-P06]) and catalogue-assisted exposure ([RT-P07]) is not a fixed architectural mandate but a strategic choice based on local service optimisation. While specialised catalogues are superior for handling millions of dynamic records, sitemaps remain the "Maximum Boredom" path for general web-bots.

When designing an exposure strategy, providers should consider the following: 

* Sitemaps as API Alternates: Following the logic of `rel=alternate`, a sitemap hierarchy can be viewed as a static, crawlable alternative to a searchable WebService API . This allows providers to support low-barrier harvesting for standard bots while reserving the API for complex, query-driven interactions.

* Crawl Optimisation and Protection: To ensure service stability, architects may choose to expose all granular resources in a sitemap hierarchy while simultaneously applying `Disallow` directives in the `robots.txt` for the corresponding API endpoints (e.g., `Disallow: /api/v1/records/**`). This guides automated agents towards the pre-calculated sitemap index and away from resource-intensive search interfaces.

* Redundancy at the Meta-Level: Listing API gateways in both a sitemap and an [RFC 9727 api-catalog][RFC 9727] is a deliberate choice of "Explorability" over exclusivity. The sitemap ensures the service is discoverable by general-purpose web crawlers, while the `api-catalog` provides a dedicated registry for agents specifically seeking technical contracts (OpenAPI) and service status.

* Delegation of Responsibility: The primary goal of [RT-P07] is to enable a "hand-over." Providers must decide if, and at what level of the hierarchy a general-purpose crawler should stop following sitemap links and start utilising a specialised harvester (such as an LDES client or STAC crawler) based on the declared `rel=profile`.

## Sketch

![catalogue-assisted discovery](./rt-p07-catalog-assistance.svg)
*Sketch of the linkset-usage-pattern for catalogue-assisted discovery*


## Link Relations Used

| Relation Type | Specification | Technical Function | 
| :--- | :--- | :--- | 
| rel=api-catalog | [RFC 9727] | Identifies the resource as a formal registry of services or APIs. | 
| rel=profile | [RFC 6906] | Declares the standard the catalogue adheres to (e.g., STAC, DCAT, OGC), allowing the harvester to select the correct driver. |
| rel=collection | [RFC 6573] |  As in [RT-P05] we link provided details and subsets back to the api-endpoint that produces them. | 
| rel=self | [RFC 4287] | As in [RT-P03], links a static sitemap alternative back to the primary identifying catalogue or feed resource it represents.
| rel=alternate | [RFC 8288] | As in [RT-P03], links a primary catalogue or feed endpoint to its static crawlable `sitemap.xml` representation.


## Implementation Example: MarineInfo 

In this example, MarineInfo.org exposes its vast collection of records. Instead of listing every individual dataset in the main sitemap, it delegates to dedicated sub-sitemaps for the various types maintained on the system (As it proves our point we limit ourselves to expanding only one).
In the process it links to the alternative LDES harvesting protocol endpoints that are provided for each of them. 
Finally these endpoints are also listed in the available api-catalog.


### Structural boilerplate

The starting point is the `/robots.txt` file

```txt 
# https://marineinfo.org/robots.txt

Sitemap: https://marineinfo.org/sitemap.xml
```

The central sitemap.xml delegates to one per type of exposed record, plus the one listing the api-catalog and ldes-api-endpoints.

```xml 
<?xml version="1.0" encoding="UTF-8"?>
<!-- https://marineinfo.org/sitemap.xml -->
<sitemapindex
    xmlns="http://www.sitemaps.org/schemas/sitemap/0.9"
    xmlns:rs="http://www.openarchives.org/rs/terms/"
>
  <!-- First a specific sitemap works as alternate variant for the api-catalog -->
  <sitemap>
    <loc>https://marineinfo.org/.well-known/api-catalog/api-sitemap.xml</loc>
    <rs:ln rel="self"
           href="https://marineinfo.org/.well-known/api-catalog"
           type="application/linkset+json" />
  </sitemap>
  <!-- Then, for the various types (dataset, person, institute, ...) we introduce sub-sitemaps.
     | These function, in turn, as alternatives for the provided (and better tuned) LDES harvesting endpoint.
     -->
  <sitemap><!-- for type dataset  -->
    <loc>https://marineinfo.org/sitemaps/dataset-sitemap.xml</loc>
    <rs:ln rel="self"
           href="https://marineinfo.org/feed/dataset" />
    <rs:ln rel="api-catalog"
           href="https://marineinfo.org/.well-known/api-catalog" />
  </sitemap>
  <sitemap>
    ... <!-- Repeated similarly for other types ... -->
  </sitemap>
</sitemapindex>
```

### The API-catalog 

The API-catalog lists all the known API endpoints.

```json
// https://marineinfo.org/.well-known/api-catalog
{
  "linkset": [
    {
      "anchor"   : "https://marineinfo.org/.well-known/api-catalog",
      "item"     : [ // the various different LDES feeds as api-endpoints listed:
        {"href": "https://marineinfo.org/feed/dataset"},
        {"href": "https://marineinfo.org/feed/person"},
        {"href": "https://marineinfo.org/feed/institute"},
        ... // repeated to list all feeds for the various types
      ],
      "alternate": [ // the sitemap alternative to retrieve all api-endpoints:
        {"href": "https://marineinfo.org/.well-known/api-catalog/api-sitemap.xml", 
         "type": "application/xml; profile=http://www.sitemaps.org/schemas/sitemap/0.9"}
      ] 
    }, 
    { // for each api-endpoint we can simply include its profile and descriptive links
      "anchor"   : "https://marineinfo.org/feed/dataset",
      "profile"  : [ // declare conformance of this endpoint to the LDES spec
        {"href": "https://w3id.org/ldes/specification" }
      ], 
      "alternate": [ // the sitemap alternative to retrieve all datasets:
        {"href": "https://marineinfo.org/sitemaps/dataset-sitemap.xml", 
         "type": "application/xml; profile=http://www.sitemaps.org/schemas/sitemap/0.9"}
      ]
    }, 
    ... // repeated for the other types
  ]
}
```

This can mostly be repeated into the alternate variant in sitemap.xml format as a fallback to classic web-resource harvesting.

```xml 
<!-- https://marineinfo.org/.well-known/api-catalog/api-sitemap.xml -->
<urlset 
    xmlns="http://www.sitemaps.org/schemas/sitemap/0.9"
    xmlns:rs="http://www.openarchives.org/rs/terms/"
>
  <url>
    <loc>https://marineinfo.org/feed/dataset</loc>
    <rs:ln rel="profile"
           href="https://w3id.org/ldes/specification" />
  </url>
  <url>
    <loc>https://marineinfo.org/feed/person</loc>
    <rs:ln rel="profile"
           href="https://w3id.org/ldes/specification" />
  </url>
  <url>
    <loc>https://marineinfo.org/feed/institute</loc>
    <rs:ln rel="profile"
           href="https://w3id.org/ldes/specification" />
  </url>
  <url>
    ... <!-- Repeated similarly for other types ... -->
  </url>
</urlset>
```


### The LDES API 

Finally each API endpoint can play a similar game to 
1. use link relations to hook-up api-catalog and/or (optionally more elaborate) linksets 
2. provide a classic sitemap.xml alternate variant to harvest (some selection of) sub-resources.

For the link relation:

<aside class="httpexchange" title="Dataset feed discovery" id="dataset-feed-discovery">

**Request**
```http
HEAD /feed/dataset HTTP/1.1
Host: marineinfo.org
```

**Response**
```http
HTTP/1.1 200 OK
Link: <./dataset-feed.ls.json> ; rel=linkset
Link: </.well-known/api-catalog> ; rel=api-catalog
Link: </sitemaps/dataset-sitemap.xml> ; rel=alternate ; type="application/xml; profile=http://www.sitemaps.org/schemas/sitemap/0.9"
```

The `./dataset-feed.ls.json` link in the response can be used for, e.g., RT-P03 conneg menu and RT-P05 subsetting API.
</aside>

For the sitemap alternative:
```xml
<!-- https://marineinfo.org/sitemaps/dataset-sitemap.xml -->
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9"
        xmlns:rs="http://www.openarchives.org/rs/terms/">
  <url>
    <loc>https://marineinfo.org/id/dataset/1</loc>
    <!-- RT-P03 conneg menu -->
    <rs:ln rel="linkset"
           href="https://marineinfo.org/id/dataset/1.ls.json" />
    <!-- RT-P01 conformity declaration to semic's DCAT-AP -->
    <rs:ln rel="profile"
           href="http://data.europa.eu/r5r/" />
    <!-- strict rdfs:type like typing -->
    <rs:ln rel="type"
           href="http://www.w3.org/ns/dcat#Dataset" />
  </url>
  <url>
    ... <!-- Repeated similarly for other instances of this type ... -->
  </url>
</urlset>
```


[RFC 4287]: https://www.rfc-editor.org/info/rfc4287                             "RFC 4287 The Atom Syndication Format"
[RFC 6573]: https://www.rfc-editor.org/info/rfc6573                             "RFC 6573 Item/Collection Relations"
[RFC 6906]: https://www.rfc-editor.org/info/rfc6906                             "RFC 6906 The 'profile' Link Relation"
[RFC 8288]: https://www.rfc-editor.org/info/rfc8288                             "RFC 8288 Web Linking"
[RFC 9727]: https://www.rfc-editor.org/info/rfc9727                             "RFC 9727 api-catalog"
[sitemaps-org]: https://www.sitemaps.org/protocol.html                              "The Sitemaps protocol"
[RT-P01]: ./rt-p01-profile-declaration.md                                         "Profile Declaration"
[RT-P03]: ./rt-p03-content-negotiation-menu.md                                    "Content Negotiation Menu"
[RT-P04]: ./rt-p04-no-landing-page-solution.md                                    "No Landing Page Solution"
[RT-P05]: ./rt-p05-subsetting-api.md                                              "Subsetting API"
[RT-P06]: ./rt-p06-hostwide-discovery.md                                          "Hostwide Resource Discovery"
[RT-P07]: ./rt-p07-catalog-assistance.md                                          "Catalogue Listing to Assist Hostwide Discovery"
