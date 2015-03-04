This page briefly summarizes the core RESTful Open Annoatation API.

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

The method / resource combinations are specified in detail below.

## GET annotation

Retrieve representation of single annotation ([oa:Annotation](http://www.w3.org/ns/oa#Annotation)).

Response: `200 OK` and annotation in JSON-LD.

On error: `404 Not Found` if the annotation does not exist. `410 Gone` may be returned for deleted resources.

Example:

```
curl -i http://example.org/annotations/123
```

```
HTTP/1.0 200 OK
Content-Type: application/ld+json

{
  "@context": "http://www.w3.org/ns/oa.jsonld",
  "@type": "oa:Annotation",
  "@id": "/annotations/123",
  "target": "/documents/456.txt#char=42,48"
  "body": "Person",
}
```

(TODO: `@context` is OA, but keys are Web Annotation WG)

## PUT annotation

Update single annotation, or create it if it does not exist.

Response: `200 OK` and representation of the updated or created annotation in JSON-LD. Note that the store may modify the submitted representation, e.g. by filling in "@id" or "annotatedAt".

On error: TODO

Example:

```
curl -X POST -i -H 'Content-Type: application/json' -d '
{
  "@context": "http://www.w3.org/ns/oa.jsonld",
  "@type": "oa:Annotation",
  "target": "/documents/456.txt#char=42,48"
  "body": "Person",
}
' http://example.org/annotations/789
```

```
HTTP/1.0 200 OK
Content-Type: application/ld+json

{
  "@context": "http://www.w3.org/ns/oa.jsonld",
  "@type": "oa:Annotation",
  "@id": "/annotations/789",
  "annotatedAt": "2015-03-03T19:16:32+09:00",
  "annotatedBy": "/users/smp",
  "target": "/documents/456.txt#char=42,48"
  "body": "Person",
}
```

## DELETE annotation

Permanently remove single annotation.

Response: `204 No Content`

On error: TODO

Example:

```
curl -X DELETE http://example.org/annotations/123
```

```
HTTP/1.0 204 No Content
```

## GET collection

Retrieve representation of annotation collection and all annotations contained in the collection. The collection is represented as a [named graph](http://www.w3.org/TR/json-ld/#named-graphs).

Response: `200 OK` and collection and annotations in JSON-LD.

On error: TODO

Example:

```
curl -i http://example.org/annotations/
```

```
HTTP/1.0 200 OK
Content-Type: application/ld+json

{
  "@context": ...
  "@id": "/annotations/",
  "generatedAt": "2012-04-09",
  "@graph":
  [
    {
      "@id": "/annotations/123",
      "target": "/documents/456.txt#char=42,48"
      "body": "Person",
      ...
    },
    {
      "@id": "/annotations/789",
      "target": "/documents/456.txt#char=56,64"
      "body": "Organization",
      ...
    },
  ]
}
```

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