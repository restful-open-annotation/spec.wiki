This page briefly summarizes the core API for annotation interchange.

The core API defines a single collection resource, `annotations`. This collection and the individual annotation resources it contains can be manipulated using standard [HTTP methods](http://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods) as follows:

<table>
<tr><th></th><th colspan="2">Resource</th></tr>
<tr>
  <th>Method</th>
  <th>Item (e.g. <tt>http://example.org/annotations/123</tt>)</th>
  <th>Collection (e.g. <tt>http://example.org/annotations/</tt>)</th>
</tr>
<tr>
  <td>GET</td>
  <td><b>Read</b> single annotation</td>
  <td><b>Read</b> all annotations</td>
</tr>
<tr>
  <td>PUT</td>
  <td><b>Create</b> or <b>update</b> annotation</td>
  <td><i>N/A</i></td>
</tr>
<tr>
  <td>POST</td>
  <td><i>N/A</i></td>
  <td><b>Create</b> annotation</td>
</tr>
<tr>
  <td>DELETE</td>
  <td><b>Delete</b> annotation</td>
  <td><i>N/A</i></td>
</tr>
</table>

(TODO: consider defining PATCH)

Not all HTTP method / resource combinations are valid: for example, the API does not define DELETE for the entire collection of annotations. Services should respond to the combinations marked *N/A* with the `405 Method Not Allowed` [HTTP status](http://en.wikipedia.org/wiki/List_of_HTTP_status_codes).

The valid method / resource combinations are defined in detail in the following:

## GET annotation

TODO

## PUT annotation

TODO

## DELETE annotation

TODO

## GET collection

TODO

## POST collection

TODO

# Content negotiation

All conformant implementations must support [JSON-LD](http://json-ld.org) with the [MIME type](http://en.wikipedia.org/wiki/MIME) `application/ld+json`. RESTful Open Annotation stores may also support other formats through standard [content negotiation](http://en.wikipedia.org/wiki/Content_negotiation). Namely, if the client specifies preference for one of the following in an `Accept` header, the store may respond with:

* `text/html`: human-readable representation
* `application/rdf+xml`: [RDF/XML](http://www.w3.org/TR/REC-rdf-syntax/) serialization
* `application/n-triples`: [N-triples](http://www.w3.org/TR/n-triples/) serialization (TODO: quads?)
* (TODO more)

(Conversion from JSON-LD to other RDF serializations is supported by the many libraries available e.g. from <http://json-ld.org/>)

(TODO PUT/POST w/Content-Type other than application/ld+json)