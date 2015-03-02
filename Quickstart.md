# Minimal examples

## Single annotation

To fetch a single annotation from a known address, try the following:

```
curl http://weaver.nlplab.org:5000/annotations/d14a982d45
```

This will give you a response like the following:

```
{
  "@context": "http://www.w3.org/ns/oa-context-20130208.json",
  "@type": "oa:Annotation",
  "@id": "http://weaver.nlplab.org:5000/annotations/d14a982d45",
  "hasTarget": "http://weaver.nlplab.org:5000/documents/11532192.txt#char=39815,39818"
  "hasBody": "http://purl.obolibrary.org/obo/GO_0005694",
}
```

For now, let's ignore `@context` and `@type` as just boilerplate. The rest are as follows:

* `@id`: the globally unique identifier of the annotation.
* `hasTarget`: the thing that is annotated.
* `hasBody`: the information that the target is annotated with.

Note that the values of each of `@id`, `hasTarget` and `hasBody` are HTTP URIs that you can look up to get useful information:

* <http://weaver.nlplab.org:5000/annotations/d14a982d45>: the annotation itself
* <http://weaver.nlplab.org:5000/documents/11532192.txt#char=39815,39818>: the annotated text span
* <http://purl.obolibrary.org/obo/GO_0005694>: the class assigned to the span

This systematic use of HTTP URIs is central to what "linked" means in "[linked data](http://www.w3.org/DesignIssues/LinkedData.html)".

## Set of annotations

To fetch all annotations from a collection with a known address, try

```
curl http://weaver.nlplab.org:5000/annotations/
```

(TODO explanation)

# Some background

The API has a [RESTful](http://en.wikipedia.org/wiki/REST) design, and by default exchanges annotations in the [JSON-LD](http://json-ld.org/) format specified by the [Open Annotation](http://www.openannotation.org/spec/core/) model.

In practice, this means that the API uses basic web technology and simple object literals with standardized names like `annotatedBy` and, for the most part, [URI](http://en.wikipedia.org/wiki/URI) values. The following examples illustrate its use with the `curl` command-line tool.

## 