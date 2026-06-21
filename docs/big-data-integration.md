# Big data integration

Data integration is performed in three major steps: schema alignment, record
linkage and data fusion.
In big data integration new requirements have to be managed, including
uncertainty, real-time operations, data provenance and ethics.

## Probabilistic data integration

In closed world assumption, databases are assumed to only represent certain
data; any tuple that does not appear in it is assumed false.
However, big real-world systems are not certain.
Uncertain databases need to manage problems such as unreliable sources,
approximate mappings, reconciliation or mediated schemas, or imprecise queries
e.g. due to keyword similarity searches.

Data sources of the same domain often describe it using different schemas.
A **probabilistic schema alignment** solves uncertainty with two solutions:
creating a probabilistic mediated schema and conducting a probabilistic schema
mapping.

A mediated schema is the set of available schema terms (e.g. table, attribute
names) on which to pose queries.
A **probabilistic mediated schema** is a set of mediated schemas, each assigned
with a probability of its likelihood of being correct.
Based on statistical co-occurrence properties of items in different schemas, it
is often possible to cluster attributes when two come up to be similar.

A **probabilistic schema mapping** describes the relationship between sources
and the mediated schema.
When receiving a query, a schema matching system needs to produce a set of
candidates for each source; if a single mapping is valid for all sources (i.e.
it applies to all the data) it is referred as a "by-table" interpretation,
whereas if different sources require different mappings (i.e. a mapping is
suitable for only a subset of tuples) it is referred as a "by-tuple"
interpretation.

## Real-time data integration

To track data changes (inserts, updates, deletes) source systems can implement
a CDC (**Change Data Capture**) for real-time delivering of changes to other
databases, essentially creating new RT replicas.
A CDC can come in various formats: a log-based CDC captures changes by reading
transaction logs, a timestamp-based CDC assigns tags to resources for
understanding their last modified timestamp, a trigger-based CDC exploits
builtin DB triggers for capturing changes in a separate changes table.

When changes arrive, ETL operations can be performed in real-time also, without
relying on scheduled batches.
In such cases data arrives as a never-ending stream, and processing happens
immediately upon arrival or in small micro-batches.

## Data provenance

Data provenance (or data lineage) is the practice of recording where a data
item comes from (who/when it was created, and how, e.g. upon a measurement or
a computation over other values).
Provenance can be declared as a set of tags associated with tuples, or as a
graph of data relationships with tuples as vertices; this two views are
equivalent.
The provenance of information can be useful for many reasons, such as ensuring
data quality based on sources score, or their influence on others.

The **Open Provenance Model** (OPM) is a process-oriented data-flow notation
for viewing the causality graph between items.
Nodes can be of various types: an artifact (circle) represents a piece of state
(e.g. a computer system), a process (square) represents actions performed on/by
artifacts and resulting in new artifacts, agents (octagons) are contextual
entities acting as catalysts.
Edges describe transformations between two nodes, possibly by referencing
relations.

## Ethics

Data may contain bias.
The technologies that use data must be accompanied by ethical and legal
considerations.
Especially in the AI field, where DL processes and algorithms are very opaque,
explainability is still an open subject.
It is up to data scientists to identified solutions for minimizing biased
results by choosing appropriate knowledge extraction techniques.

In data management, ethical dimensions span across data protection (e.g. EU's
GDPR for protecting personal data), transparency, diversity and fairness (lack
of bias).
Transparency is the ability to interpret the extraction process which
determined the results; helpful here is data provenance, but it may conflict
with data protection.
Diversity is the degree to which different kinds of objects are represented in
a dataset, for enforcing fairness but which may conflict with data quality, as
it is often required to prioritize the use of only few, high-reputation
sources.

