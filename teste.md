The database of postal codes of a country (postcodes, zipcodes, etc.) is
a resource for all citizens and is supposed to be available for the
whole country, but [only ~8% of all countries](https://index.okfn.org/dataset/postcodes)
offer their postal code database under Open License. It would be good too,
that modern postal codes have corresponding spatial locations in terms
of latitude and longitude, but this the case only for Cabo Verde (CV),
Ireland (IE) and other few countries, where the official hierarchical
grid of the country was standardized, so that it was possible to
implement a fine-grained postal code.

There are many technological options to implement an official
hierarchical grid of the country, such as Geohash, OLC (Open Location
Code), or any other more sophisticated grid framework that complies with
the [DGGS standard of 2017](http://docs.opengeospatial.org/as/15-104r5/15-104r5.html) (Discrete
Global Grid Systems of the Open Geospatial Consortium).  When a country
elects a standard grid and elects a standard way to identify each cell
of the grid with a standard human-readable short symbol, this symbol can
be considered the official geocode of the country, and can be adopted
also as postal codes. In that case, “official postal codes”  and
“official geocode” are synonyms.

Every country is sovereign in choosing a hierarchical grid for its
Spatial Data Infrastructure, as well as in the choice of its geocodes.
It is a problem of property rights, and the
[<tt>OSM.codes</tt>](http://osm.codes) initiative
emerged to help each country and its community to own their geocode,
offering services and databases for free and “forever” (decades) for its
citizens and any other user. Mainly poor countries and countries with
territories of minor area.

The implementation of the infrastructure of generic geocode resolution
is not trivial, and could not be implemented into OSM.ORG domain — this
was discussed extensively with OSM staff and community and the
conclusion was that such a service should be done through a new domain.
<tt>OSM.codes</tt> seems a good name as the idea was born inside OSM community
and respects the same values.

OSM user community and OSM’s applications (APPs) need a complete and
reliable API to resolve geocodes. In view of providing long-term
services, the <tt>OSM.codes</tt> initiative also established an [extension to the
standard Geo URI for
geocodes](http://osm.codes/_foundations/art2.pdf),
as a foundation for its API.

## The Redirection services

The <tt>OSM.codes</tt> portal is focused on long-term [redirection
services](https://en.wikipedia.org/wiki/HTTP_303),
like [PURL](https://en.wikipedia.org/wiki/Persistent_uniform_resource_locator) 
or [DOI.org](https://www.doi.org/) standard, where a short domain name is used to redirect the official
identification to its correct web page. The automatic redirections are
triggered by the URL syntax:  

  - Official geocodes: codes starting by the country code, for example
    “BR” for Brazil or “CV” for Cape Verde. Example:
     “osm.codes/CV-PR-WF8R+V7” will redirect to the correct point at
    “openStreetMap.org” online map. The country code is used as key in
    the database to decide how to interpret the remaining code
    (“-PR-WF8R+V7”). In this case, the ISO 3166-2 local code, “PR”,
    followed by an OLC suffix geocode "WF8R+V7".
  - Global geocodes: codes starting with a geocode technology label,
    followed by “:” and the proper geocode. For example
    “olc:796RWF8R+V7” is a global [Open Location
    Code](https://en.wikipedia.org/wiki/Open_Location_Code),
    and “ghs:e6xkc594” is a global
    [Geohash](https://en.wikipedia.org/wiki/Geohash) to
    the same point.
  - Canditate (to official) geocodes: to support countries where there
    is no official geocode or official grid yet, the community can test
    different geocodes, in order to best define what will be the
     "official geocode" in the future.

## The Catalog services

Another important service is the catalog. Instead of redirecting, the
API returns a page or a JSON dataset with all metadata about the
requested geocode.

## Innovations

During the discussion and adaptation process of <tt>OSM.codes</tt> we developed
some innovative elements:

  - A solution for the use of the [S2
    Geometry](http://s2geometry.io) cell-keys
    as geocodes, expressing bit strings in base32, as described in [this
    preprint
    article](http://osm.codes/_foundations/art3.pdf).
    We created the concept of “Generalized Geohashes”.
  - After discussions in the OSM community, as in [this
    case](https://github.com/openstreetmap/openstreetmap-website/issues/1807),
     we realize the need to deal with long-term property rights and
    contractual guarantees.  We have come to a contractual arrangement
    that solves the problem. It consists primarily in the use of the
    legal figure of the condominium: the owner of OSM-codes is a
    collective focused only on maintaining the equity.

## First official use

The <tt>OSM.codes</tt> project was chosen in Brazil by the government project
called "RORAIS" rural routes. The project aims to define addresses for
the rural areas of the state of São Paulo, in such a way that police and
firefighters define their paths without problems.