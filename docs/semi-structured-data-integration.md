# Semi-structured data integration

The general framework for data integration, linking data sources with a client
application, comprises both a set of **wrappers**, one for data source and
which resolves real-world object to a single data model, and **mediators**,
which combine/translate data from sources' wrappers to produce an efficient
view specific for the application.

## Wrappers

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

## Mediators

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

## TSIMMIS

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
be), it directly stores the tuples in (nestable) dictionaries containing just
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

## Web data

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

