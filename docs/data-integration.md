# Data integration

Data integration is the process of combining data coming from different sources
for providing a unified vision of the data.

Big data, in data integration, can be described with the following adjectives.

- Volume: each data source can contain huge quantities of data
- Velocity: data sources could be very dynamic, generating data at high rates
- Variety: data can be very heterogeneous both at the schema level or at the
  single entity
- Veracity: data sources can have different quality levels, such as coverage,
  accuracy or timeliness

Heterogeneity comes from various forms of autonomy when designing and
collecting data.
However, applications and services must be able to interoperate, meaning that
data points must be reconciled: independently from data locations and models,
there should be a schema mediator able to semantically map high-level queries
to the correct data sources.

The data integration process follows a set of steps.

1. Schema reconciliation: map data structures
2. Record linkage: resolve entities based on matching data
3. Data fusion: reconcile non-identical contents

Integrated data can then live in a database in one of two ways.
First, data can be merged in a new DB (materialized DB), in which ETL (extract,
transform, load) operations can be actuated periodically, effectively making it
a data warehouse.
Otherwise, data might be kept at sources, and exchanged via a common frontend
(virtual, non-materialized DB).
A data warehouse is optimal when there's need for systematic data analysis and
data mining, but on operational systems, in which data must always be up to
date, virtual integration is more appropriate as always able to return fresh
answers to queries.

In an integration system, when a query is submitted, it is first decomposed for
determining each part to which dataset it refers.
Such systems are useful also for unique, centralized DBs in single companies,
since often happens that each area designs its own schema, generating
redundancies and inconsistencies.
Here, the main DB schema is kept unique, but each functionality gets a
personalized view, which also allows for easy access control.
Adopting this strategies can also help much in systems with a distributed DB.

## Schema reconciliation

When integrating many data sources (multi-database scenario), queries are
received in the language of the global schema; such queries must be partitioned
and translated for querying their respective source.
Then, data coming from all sources must be combined to build the final
answer.

This data and data sources can be heterogeneous for technology (DMBS), query
language, structure and format (e.g. SQL, NoSQL).
After a global schema has been defined, a logical view (mapping with source)
is to be defined, and after integrating, answers to queries can be obtained
through data views.

Especially regarding the format in which data comes, models can differ on a
variety of aspects, generating conflicts which must be resolves.
Such conflicts may be in names, types, structures, cardinalities, keys or
in semantic variations (e.g. measurement systems or notations).

