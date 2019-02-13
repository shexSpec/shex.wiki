Migrated from [W3 wiki](https://www.w3.org/2001/sw/wiki/ShEx)

= SHEXWIKI [[ShEx/API|API (discussion)]]
= SHEXWIKI [[ShEx/CurrentDiscussion]]
= SHEXWIKI [[ShEx/ShapeMap]]
= SHEXWIKI [[ShEx_Examples|page]] contains some simple examples using ShEx.
= SHEXWIKI [[ValidationCode]]

The Shape Expressions (ShEx) language describes RDF graph structures. These descriptions identify predicates and their associated cardinalities and datatypes. ShEx shapes can be used to communicate data structures associated with some process or interface, generate or validate data, or drive user interfaces. 
It is intended to:

* validate RDF documents.
* communicate expected graph patterns for interfaces.
* generate user interface forms and interface code.

A [simple ShEx demo](http://rawgit.com/shexSpec/shex.js/master/doc/shex-simple.html#) shows up data validates against a schema.

The [ShEx Homepage](http://shex.io/) includes links to specifications and examples. This wiki gathers extensions and conventions maintained by the ShEx community and provides a scratch space for discussions around advancing the specification.

If you would like to participate in the standardization of ShEx, please join the [ShEx Community Group](https://www.w3.org/community/shex).

## Example

```
 <IssueShape> {                            # A Issue shape
     :state [ :unassigned :assigned ];     #   has a state with 2 possible values
     :reportedBy @<UserShape>;             #   is reported by a user
     :reportedOn xsd:date;                 #   is reported on a date
     ( :reproducedBy @<UserShape>          #   can optionally have 2 properties
     ; :reproducedOn xsd:date              #     reproducedBy/On
     )?;
     :related @<IssueShape>*               #   is related to several other issues
 }
 
 <UserShape> {                             # A user shape can have either
     ( foaf:name xsd:string                #  name or
     | foaf:givenName xsd:string+ ;        #  several given names and
       foaf:familyName xsd:string          #   family name
     ); 
     foaf:mbox shex:IRI ?                  # mbox Optional, any IRI
 }
```

A separate __[[ShEx_Examples|page]]__ contains some simple examples using ShEx.

The following list contains a list of examples that employ ShEx:

* [LandPortal documentation using ShEx](http://weso.github.io/landportalDoc/data/)
* [Web Index Data Portal documentation using ShEx](http://weso.github.io/wiDoc/#indicator)
* [RDA Renal Transplantation Ontology](http://www.w3.org/2013/12/FDA-TA/subject.shex)

Shex definition can be defined in three syntaxes: ShExC (ShEx Compact format), ShExJ (a JSON-LD syntax) and ShExR (the RDF corresponding to ShExJ).

## Implementations

### [ShEx.js](https://github.com/shexSpec/shex.js)

* Formats: ShExC, ShExJ, ShExR 
* Language: javascript based
* Algorithm: Partition
* Developer: Eric Prud'Hommeaux

Live Demo Examples:

* [simple validator interface](http://rawgit.com/shexSpec/shex.js/ld/doc/shex-simple.html)

### [SHACLex](http://labra.github.io/shaclex/)
* Syntax: ShExC, ShExJ, ShExR (ongoing work), SHACL
* Developer: [http://www.di.uniovi.es/~labra Jose Emilio Labra Gayo]
* Algorithm: Implementation based on monads and regular expression detivatives with support for both ShEx and SHACL
* Programming language: Scala

Live demo:

* [SHACLEX server](http://shaclex.herokuapp.com)

### [ShEx Ruby](https://github.com/ruby-rdf/shex)
* Syntax: ShExC, ShExJ, ShExR
* Developer: [Gregg Kellogg](http://greggkellogg.net/)
* Programming language: Ruby


### [ShEx implementation in Java (Lille)](https://gforge.inria.fr/projects/shex-impl/)
* Syntax: ShExJ
* Developer: Iovka Boneva
* Programming language: Java

## Old implementations

### [RDFShape](http://rdfshape.weso.es)
* Syntax: ShExc (Shex compact syntax) with some extensions like regex
* Developer: [Jose Emilio Labra Gayo](http://www.di.uniovi.es/~labra)
* Algorithm: Regular expression derivatives 
* Programming language: Scala
* Extra features: Online RDF validator based on [http://labra.github.io/ShExcala/ Shexcala]

### [Shexcala](http://labra.github.io/ShExcala/)
* Syntax: ShEx compact syntax
* Developer: [Jose Emilio Labra Gayo](http://www.di.uniovi.es/~labra)
* Algorithm: Regular expression derivatives and backtracking (by selection)
* Programming language: Scala
* Extra features: Negation, Reverse arcs, language tags, regexps
* Note: this library is no longer maintained. The new version is [SHACLex](http://labra.github.io/shaclex/)

### [JSShexTest (ShEx1)](http://www.jessevandam.nl)
* Formats: ShExR and ShExC(partly)
* Language: Javascript based
* Algorithm: State based
* Developer: Jesse van Dam
* Working version: http://www.jessevandam.nl.
* Source code: https://github.com/jessevdam/shextest (uses a local web server that can be started with ruby and accessed via localhost:4567).

For the validation code see https://github.com/jessevdam/shextest/blob/master/js/validate.js for the validation process (easy to read). Further description can be found here at __ValidationCode__.

### [Haws](http://labra.github.io/Haws/)
* Syntax: Abstract syntax (no parser)
* Semantics: Closed shapes based on operational semantics
* Developer: [Jose Emilio Labra Gayo](http://www.di.uniovi.es/~labra)
* Algorithm: Backtracking. This implementation was just a research prototype
* Programming language: Haskell

## Test cases

* [ShEx test suite](https://github.com/shexSpec/shexTest/) / [test suite description](http://shexspec.github.io/test-suite/index.html)
* [implementation report](http://shexspec.github.io/shexTest/reports/#ShEx-validation-tests)

## ShapeMap

The complete validation process is separated in 2 steps. 

__Step 1__.
The creation of the Node to (multiple) Shapes mapping named as the "ShapeMap" [https://shexspec.github.io/spec/#h-shape-map Shape Map] using different techniques, which are at the moment not part of the SHEX standard. The only mapping included in the standard is the default "ShapeMap". This "ShapeMap" contain only a mapping between the start Node (given as parameter to validation process) and start Shape given in the ShEx schema. 

The __ShEx/ShapeMap__ page describes different techniques for associating nodes with shapes.

__Step 2__.
The ShEx validation as described in the [spec](https://shexspec.github.io/spec/). Every node in the "ShapeMap" is validated against each of the associated shapes.
Any nodes that neither are in the ShapeMap nor visited during the validation process are not validated.

This separation ensures that shapes are semantically independent and can be linked to different things dependent on the node to shape mapping.

## Syntax and Serialization formats

The following serialization formats exists
* ShExc - Shex compact format as given in the example above 
* ShExR - The RDF version for ShEx, schema's herefore can be found at [ShExR schema as ShExC](https://github.com/shexSpec/shexTest/blob/master/doc/ShExR.shex), [ShExR as ShExR](https://github.com/shexSpec/shexTest/blob/master/doc/ShExR.ttl, [ShExR as ShExJ](https://github.com/shexSpec/shexTest/blob/master/doc/ShExR.json)
* ShExJ - The JSON-LD(= JSON) version for ShEx, which can be created from ShExR (data model is the same) after applying the context in [@context](https://github.com/shexSpec/shexspec.github.io/blob/json-ld-ns-source/ns/context.jsonld) and framing, [ShExJ in JSON grammar](https://github.com/shexSpec/shexTest/blob/master/doc/ShExJ.jsg ShExJ)
* ShExV - The validation report format in JSON, [validation report in JSON grammar](https://github.com/shexSpec/shexTest/blob/master/doc/ShExV.jsg)

# Publications about ShEx

* ''Complexity and Expressiveness of ShEx for RDF'', In International Conference on Database Theory (ICDT) 2015. With S. Staworko, J. E. Labra Gayo, S. Hym, E. G. Prud’hommeaux, and H. Solbrig. [PDF](http://www.grappa.univ-lille3.fr/~staworko/papers/staworko-icdt15a.pdf)
* ''Towards an RDF validation language based on Regular Expression derivatives'', Jose Emilio Labra Gayo, Eric Prud'Hommeaux, Slawek Staworko and Harold Solbrig. [PDF](http://labra.github.io/ShExcala/papers/LWDM2015.pdf), [Slides](http://www.slideshare.net/jelabra/towards-an-rdf-validation-language-based-on-regular-expression-derivatives)
* ''Shape Expressions: An RDF validation and transformation language'', Eric Prud'hommeaux, Jose Emilio Labra Gayo, Harold Solbrig, [10th International Conference on Semantic Systems](http://www.semantics.cc/), Sept. 2015, Leipzig, Germany, [PDF](http://labra.github.io/ShExcala/papers/semantics2014.pdf), [Slides](http://www.slideshare.net/jelabra/semantics-2014)
* ''Validating and Describing Linked Data Portals using RDF Shape Expressions'', Jose Emilio Labra Gayo, Eric Prud'hommeaux, Harold Solbrig, [1st Workshop on Linked Data Quality](http://ldq.semanticmultimedia.org/), Sept. 2015, Leipzig, Germany, [PDF](http://labra.github.io/ShExcala/papers/ldq2014.pdf), [Slides](http://www.slideshare.net/jelabra/linked-dataquality-2014)
* ''An RDF validation and transformation language'', Eric Prud'hommeax, Jose Emilio Labra Gayo and Harold Solbrig, [http://dl.acm.org/citation.cfm?id=2660523  SEM '14 Proceedings of the 10th International Conference on Semantic Systems], Leipzig, Germany, September 04 - 05, 2014 ([Best Paper Award](http://2014.semantics.cc/www.semantics.cc/programme/accepted-papers/index.html)

## Discussion and Proposed Features

See __ShEx/CurrentDiscussion|here__ for the currently ongoing discussions

[Issuelist 2.0](https://github.com/shexSpec/shex/issues?q=is%3Aopen+is%3Aissue+milestone%3A2.0)

[Issuelist 2.1](https://github.com/shexSpec/shex/issues?q=is%3Aopen+is%3Aissue+milestone%3A2.1)

### Submitting & resolving issues (under discussion)

All ShEx issues are tracked in [Github](https://github.com/shexSpec/shex/issues).
There is no requirement for submitting a new issue. Anyone, even people outside the ShEx CG can open an issue.
However, we have a pre-defined workflow for closing issues.

After an issue is opened, it can be discussed directly in github, in form of other comments, or during the group telcos.
People can suggest a proposal to close an issue by adding a comment starting with the keyword "PROPOSAL:" and explaining the proposed solution.
The issue is tagged with the label "[Voting-Needed](https://github.com/shexSpec/shex/labels/Voting-Needed)" and an email is sent to the mailing list asking for all members to vote.
All members can cast their votes directly on the proposal comment using the [github reaction icons](https://github.com/blog/2119-add-reactions-to-pull-requests-issues-and-comments).
The suggested reactions are "+1", "-1" and "confused". The issue can be resolved if there are only +1 reactions 1 week after the proposal announcement or there is no competing proposal.
In other cases, the issues are resolved during the groups telcos.
Every issue is resolved with a new comment stating the accepted proposal, the member votes and a comment on if it was resolved automatically or during a telco.

## Specification/Tutorials

* [Primer](http://shexspec.github.io/primer/)
* [ShEx2 specification](https://shexspec.github.io/spec/)
* [The main implementation[(https://github.com/shexSpec/shex.js)
* [Test suite](https://github.com/shexSpec/shexTest/)
* [Implementation report](http://shexspec.github.io/shexTest/reports/#ShEx-validation-tests)
* [Group Meetings](https://github.com/shexSpec/shex/tree/master/meetings)
* [The W3C community group](https://www.w3.org/community/shex/)
* [Group mailing list](https://lists.w3.org/Archives/Public/public-shex/)
* [Gitter for the group](https://gitter.im/shapeExpressions/Lobby)
* [[API (discussion)|ShEx/API]]

