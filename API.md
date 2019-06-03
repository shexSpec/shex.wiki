Migrated from https://www.w3.org/2001/sw/wiki/ShEx/API

# ShEx API

## Design questions
* describe with WebIDL?
* is it prescriptive or descriptive (or how specific should it be)?
* what language bindings exist for non-Javascript?
* should it use Promises?

## related Git issues
* [URI for validator schema [IDL]](https://github.com/shexSpec/shex/issues/63)
* [Mime type for validator schema [IDL]](https://github.com/shexSpec/shex/issues/62)
* [ShExJ Content Type [question]](https://github.com/shexSpec/shex/issues/61)
* [@context and shexc for ShapeResults [IDL]](https://github.com/shexSpec/shex/issues/60)
* [url-able ShExErrorCode [IDL]](https://github.com/shexSpec/shex/issues/59)
* [reusable validator [IDL]](https://github.com/shexSpec/shex/issues/58)
* [Design a nice logo for ShEx](https://github.com/shexSpec/shex/issues/26)

## related docs
* [draft specification](https://shexspec.github.io/spec/API)
* [sketch of stateless API implemented over stateful API](http://piratepad.net/OWxDRWlRIz)
* [ShExMap](https://shexspec.github.io/ShapeMap/)

## Use Scenarios
* library interoperability -- be able to swap implementations, e.g. from ShExScala over Jena to Iovka's implementation over BlazeGraph
* REST service description -- describe service invocation (i.e. starting a server on the command line) and execution (GET conformance results)
* truth maintenance -- update ShapeMap resource with dispositions of individual node/shape pairs.
* Validation of updates -- Limit the validation only to nodes that are added or modified
* executeion of `EXTERNAL` shape expresssions, e.g. for large or computed datasets

# ShapeMap
See [proposed ShapeMap specification](https://shexspec.github.io/ShapeMap/).

The different uses cases call for a similar ShapeMap structure with additional features depending on the rule in validation, e.g. a question (list of node/shape pairs to investigate), a premise (list of node/shape pairs and their associated results which will be assumed accurate) or a result (list of node/shape pairs and the results that the validator is returning).

## Structure
``` javascript
    { node: n,
      shape: s,
      conforms: true|false, '''OR''' status: pending|conformant|nonconformant,
      reason: string, '''OR''' reason: arbitrary structure,
      myextra1: ..., myextra2: ... '''OR''' appInfo: { myextra1: ..., myextra2 ... }
    }
```
## Surface Syntax
example:
```
    d:n1@s:S1,
    "foo"%5E%5Exs:string@s:S2!/"missing p1"$appinfo:{"myextra1":"...", "myextra1":"..."},
    "chat"%40en-fr@&lt;<nowiki>http://...S3</nowiki>&gt;?
```
where '''!''' means nonconformant, '''?''' means pending, '''/''' introduces a reason and ''''$'''' introduces a JSON identifier with an arbitrary JSON value.

[Punctuation choices](https://www.w3.org/TR/turtle/#grammar-production-PN_LOCAL_ESC): '~' | '.' | '!' | '$' | '&' | "'" | '(' | ')' | '*' | '+' | ',' | ';' | '=' | '/' | '?' | '#' | '@' | '%'<br/>
noting that ''''&'''', '''','''', '''';'''' and ''''='''' are used for CGI separators, ''''%'''' is a CGI character escape and ''''#'''' is a fragment ID.

A minimally-encoded version of the example would require escaping on ''''@'''', '''','''', ''''$'''', ''''!'''', ''''?'''', ''''.'''', e.g.:
```
    d:n1@s:S1,
    "foo"%5E%5Exsd:string@s:S2!/"missing p1"$appinfo:{"myextra1":"..."%2C"myextra1":"..."},
    chat"%40en-fr@<nowiki><http://...S3></nowiki>?
```
# Use Cases
<ul>
  <li> node/shape pair<br/>
    <code>validate(schema, data, node, shape) => result</code>
  <ul>
    <li> result is T/F </li>
    <li> result is ShapeMap
    <ul>
      <li> return orig ShapeMap with status </li>
      <li> return orig ShapeMap with status plus related nodes
      <ul>
        <li> related nodes = all NodeConstraints and Shapes<br/>
          <code>n1@s1,n1@s2!</code>
        </li>
        <li> related nodes = labeled NodeConstraints and Shapes </li>
        <li> related nodes = labeled Shapes </li>
        <li> related nodes = coreferenced Shapes </li>
      </ul></li>
    </ul></li>
  </ul></li>
  <li> set of node/shape pair<br/>
  <code>validate(schema, data, question) => results</code>
  </li>
  <li> long-running process </li>
  <li> ShapeMap as premise<br/>
  <code>validate(schema, data, premise, question) => results</code><br/>
  where premise, coverage and results are all subsets of the full structure.</li>
</ul>

