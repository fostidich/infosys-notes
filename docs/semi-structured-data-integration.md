# Semi-structured data integration

## Data models

The general framework for data integration, linking data sources with a client
application, comprises both a set of **wrappers**, one for data source and
which resolves real-world object to a single data model, and **mediators**,
which combine/translate data from sources' wrappers to produce an efficient
view specific for the application.

### Wrappers

Wrappers implement the data layer, converting queries to ones understandable by
the data source, possibly extending their capabilities (e.g. by providing
various type conversions).
Then, they convert query results to a format understandable by the application.
These tasks are easy to implement in the case of structured data, whereas the
same cannot be said for unstructured cases.
Wrappers need the definition of a translation language.

Semi-structured data is data that has some form of structure, but is not as
enforced or complete as in traditional structured data.
Usually, it is based on plain text, trees or graphs objects.
These structures do not provide an easy integration procedure; a typical
solution is to try and treat the semi-structured data as if it was structured,
where the data representation is progressively built as information is explored
and discovered.

### Mediators

In these cases (semi-structured data) GAV or LAV approaches for mapping data
are not sufficient anymore.
There is the need of implementing a mediator able of performing a much more
complex integration for the system.
Such mediator knows not only the schemas of the sources/wrappers, but also the
semantic of the treated information.
It must be able of nesting resolutions for dependencies between tuples from
different sources when generating tuples for the client application.

A mediator must do many tasks.
First, it should implement all the necessary logic for exposing a usable
interface.
Then, knowing the structure of sources, it should be able to transform data
from sources to usable information.
Such processes may need some internal representation or storage.
Each mediator must be built ad-hoc for each domain, as its design directly
reflects the semantic of the data.

### TSIMMIS

The first idea of a mediator/wrapper paradigm was TSIMMIS.
This mediator-based approach uses an internal data model named OEM (Object
Exchange Model) managed by the mediator itself, leaving to wrappers the
model-to-model translations.
Queries to the mediator are made via the LOREL (Lightweight Object REpository
Language) language.
Moreover, there should be a common language between the mediator and wrappers.
Figuratively, the translators know the syntactic of the objects domain, whereas
the mediator knows its semantic.

The **OEM** is a graph-based model which doesn't represent the schema, but a
direct self-descriptive representation of the data.
This means that instead of relying on attribute names (like what XML tags may
be), it directly stores the tuples in a labelled directed graph containing just
the datum, and which the mediator only is able to query and combine for
following references.

A further task the mediator shall be able to perform is online duplicates
recognition, reconciliation and removal; such logic should be applied on data
in this OEM format.
It cannot be resolved at design time, but must always be active in the
mediator: if sources change, then wrappers need to be modified.

**LOREL** is a object-based language, similar to other query languages but with
modifications for supporting semi-structured data.
With TSIMMIS, the system introduces the **dataguide**, which is a schema
progressively built by the mediator while exploring the data sources.

### Web data

An example of common data sources are HTML web pages.
This are often scraped for extracting rendered DB information.
The problem is that sites can change very frequently, with new layouts that can
highly affect extraction rules.
Manual maintenance of ad-hoc wrappers is very expensive, therefore there is
need for an automatic wrapper generation.
This can be achieved on pages that share a common structure and which are
dynamically generated from a DB (data intensive websites).

In practice, data might be extracted by analysing the source format (HTML tags)
and the way in which object with the same format are listed or nested.
When the required data is found, it may be structured (e.g. using XML or JSON)
for expressing its relations and semantics.

## Ontologies

Ontologies are a way of solving the automatic semantic matching problem.
They grant a vocabulary of shared terms and their relationships.

An ontology is a formal specification used to express queries and assertions,
allowing for automatic knowledge sharing.
It specifies a conceptualization giving unique meanings to the terms in the
domain, sharing objectivity.

There are two types of ontologies.
**Taxonomy ontologies** define concepts through terms and a set of pre-defined
relationships, providing a reference vocabulary.
**Descriptive ontologies** define concepts through data structures (closer to
DB representations), aligning with existing ones or creating a base for
designing a new domain.

Ontologies are made of many concepts: generic concepts express categories,
specific concepts describe the particulars in the domain.
They are defined via either formal, logic-based languages or natural language.
Relationships between concepts may be of various types, such as synonyms,
homonyms, hyponyms, taxonomies ("is a"), metonymies ("part of"), or other
user-defined alternatives.

Formally, an ontology is composed of concepts, relations, axioms and instances.
It is part of a knowledge base composed by a "T-Box", containing concepts and
axioms, and a "A-Box" containing assertions/facts and describing instances.
The T-Box verifies subsumptions between concepts (one is a subconcept of the
other), consistency (meaning that at least one interpretation is satisfied) and
local satisfiability (there exist a true interpretation for a given concept).
The A-box verifies consistency (with respect to a given T-box), instance
checking (a given individual belongs to a concept) and supports instance
retrieval (extension individuals belonging to a concept).

### Open ontologies

Many open source projects offer public ontologies for making shared
world-common knowledge bases available to everyone.

One example is **OpenCyc**, an artificial intelligence project aiming at
assembling a comprehensive ontology spanning among basic concepts about the
world.
It contains 100k-1M of terms and assertions.

There are also attempts for formalizing how web data should be formatted to
ease automatic processing/integration made by machines, enhancing web semantic
interoperability, exploiting XML's custom tagging and RDF (Resource Description
Framework), which is a standard for graph-data representation and exchange.
Then, above RDF, ontologies use their own languages, mainly based on OWL (Web
Ontology Language).

A movement promoting public dataset connection across the web is **Linked Open
Data**, which combines "linked data", a method for publishing web interlinked
data, and "open data", as it's aimed at being accessible to all.
Linked open data extends the web publishing common open datasets as RDS.

**RDF**, at its core, is a set of subject-predicate-object notions.
Subjects are nodes (resources), predicates edges (relationships) and objects
other nodes (other resources or literal values).
**OWL** is designed for applications that need to process the ontology content,
facilitating machine interpretability, providing vocabulary along with formal
semantic.

### Ontologies in data integration

Features of a descriptive ontologies should be analyzed for comparison with the
current data representation.
To fulfill ontology requirements, the database should support defined concepts,
and should manage incomplete information, semantically, using either a closed
or open world assumption, based on whether what's missing is "false" or simply
missing.

When using multiple different ontologies, pairs of resources which have equal
meaning are to be matched, via some similarity measure, this time taking into
account the semantic.
For instance, the distance between two resources can be computed via general
concepts such as perceived dissimilarity or judged dissimilarity.
The ontologies, before being used, should be translated to the same
language/paradigm, as they may differ in syntax, constructs (relationships),
primitives (e.g. unions, intersections), scope (different instances in two
similar concepts), model coverage/granularity (domain's level of detail),
paradigm (quantitation of measures), encoding, descriptions or others.

At it's base an ontology is a schema integration support tool, but which can be
used as a global schema also, as an integrated ontology for querying.
Of course, this may not be an easy solution, as many problems, like impedance
mismatch (language difference with the DB), need to be managed.
But sometimes it is possible to create the ontology based on the data source
themselves from the start, easing the job.
In the end, an ontology-based system can interpret content for both wrapping
and mediating (inconsistency detection and resolution), for then being
translated when reaching the data source.
Ontologies require a query language, which like DB languages must support
schema exploration and instance querying; one example is SPARQL.

