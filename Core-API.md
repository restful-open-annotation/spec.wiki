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

Not all HTTP method / resource combinations are valid: for example, the API does not define DELETE for the entire collection of annotations.