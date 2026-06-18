# Data warehouses

Business data can be organized based on two theoretical pyramids.
Business processes can be modeled as a pyramid where strategic direction is at
the top, over management and then operations at the base.
The knowledge pyramid expresses a hierarchy where wisdom is at the top,
followed by knowledge, information and finally data.

Database system architectures are based on one of two patterns: **OLTP**
systems, which feature many small, frequent write transactions, focused on
updating the current state's snapshot with raw data, or **OLAP**, where complex
queries focus on reading historical, summarized data.
OLAP systems are designed to fulfill **FASMI** properties: fast, analytical,
shared, multidimensional, informational.

A **data warehouse** is a database integrated across the enterprise, providing
summary data and historical data, which are key for understanding and making
business decisions.
It is a single, complete and consistent store of data obtained from different
sources, to be used in business contexts.
A data warehouse can also be seen as a process for transforming data into
information.
In practice, it is a very large database, maintained separately from the
organization's operational DBs, and that assembles data useful for answering
business questions.

## ETL

Data in a data warehouse always goes through a set of steps: **extraction**
(retrieving data from external sources), **transformation** (applying a set of
operations to improve data quality, e.g. reconciliation, standardization), and
**loading** (inserting data in the DB).
These steps compose the data preparation phase, which occurs before executing
data analysis.

Data is also associated with **metadata**, which is helpful for logging
information such as original sources, executed transformations, various
statistics, ownership and attached policies.

## OLAP operations

Data analysis in OLAP systems is performed on a multidimensional fact model,
which is a schema able to show dimension hierarchies.
A **fact** is a relevant concept modeling a set of events; a **measure** is a
numerical value for a fact; a **dimension** is an analyzed coordinate for the
fact.
Dimensions can be hierarchical, granting many granularities for aggregation
(e.g. day-month-year, product-brand-category).

A multidimensional view of the data is represented with a **hypercube**.
Cube's dimensions are the search keys, with each cell containing a metric
value.
For example, a store chain could represent sales as facts, income and costs as
measures, and product, time and zone as dimensions.

The following are typical OLAP operations.

- **Slice/dice**: slices are selections over one dimension, dices over
    multiple, resulting in a subcube.
- **Roll-up**: data along a dimension is aggregated to a higher level (e.g.
    monthly data to yearly).
- **Drill-down**: data over a dimension is de-aggregated.
- **Pivoting**: the cube is re-oriented along two selected dimensions; the
    dataset values and cardinality remain unchanged: pivoting is simply a way
    to rearrange a 2D view.
- **Ranking**: addition of a sorting criterion.

## Data warehouse design

The process of designing a data warehouse is much different from designing an
operational DB.
Strategic decisions involve complex queries, which often result in long
response times in typical relational DBs: DWs aim at maintaining a low number
of entities with high coverage.
Data warehouses are based on the multidimensional model; traditional normalized
ER models are not well-suited for conceptual DWs designing.

The first phase of the design process is the **conceptual design**, where,
after schema reconciliation, user requirements are collected/elicited (e.g. via
interviews) and assembled into the **fact schema**.
Then, based on expected workload and data volume, the fact schema is used to
design the **logical schema**.
Finally, a DBMS is chosen to convert the design to a **physical schema**.

### Conceptual model

In the fact schema, **facts** are represented with their **measures**, and are
connected to nodes expressing their **dimensions**.
When converting from a ER schema, facts in the DFM (**Dimensional Fact Model**)
describe either entities or many-to-many relationships among dimensions
(tables), with measures as attributes, and dimensions as other (dimensional)
entities.
Dimensional entities can also have their own (dimensional) attributes.
**Dimensional entities** can be hierarchical, organized in a directional tree
where nodes are **dimensional attributes**, edges describe N:1 associations
(e.g. date-week), and the root is the considered dimension at its finest
aggregation granularity.
Dimensional attributes can also have **descriptive attributes** themselves,
which provide additional information useful for selection predicates.

A **primary event** is a record for a fact, represented as a tuple of values.
A **secondary event** is a tuple which aggregates primary events over a set of
dimensional attributes (pattern).

| DFM                   | ER                      | Description                                      |
|-----------------------|-------------------------|--------------------------------------------------|
| Fact                  | Entity / N:M relation   | Modeling of an event                             |
| Measure               | Attribute               | Numerical value for a fact                       |
| Dimension             | Entity                  | Analyzed coordinate                              |
| Dimensional attribute | Attribute               | Hierarchical attribute of a dimension            |
| Descriptive attribute | Attribute               | Predicative attribute of a dimension             |
| Primary event         | Entity instance (tuple) | Occurrence of a fact                             |
| Secondary event       | Entity instance (tuple) | Aggregation of facts over dimensional attributes |


In a fact schema some edges (representing attributes, dimensions) can be
optional.
Attributes can be cross-dimensional if they combine values from multiple
dimensional attributes.
Dimensional attributes can also be connected in two distinct ways, converging
via two different paths (e.g. shop-district-state/shop-city-state).
In a fact schema, some parts of the hierarchy might be shared (duplicated); for
example, a "call" fact could have both a "caller" and a "called" attribute,
pointing to the same "phone number" node.
Attributes and dimensions can be related by a many-to-many relationship,
denoted with double edges.
Instead of a typical (semi-)additivity, special aggregation operators (e.g.
max, min, average) can be indicated with a dotted line between the fact's
measure and the considered dimension.
Empty fact schemata also exist if they have no measures, falling back to a
default "count" in these cases.

#### Design guidelines

Good candidates for becoming facts are relations for frequently updated data,
oppositely to static archives.
The attribute tree has attributes as nodes, with the root being the primary key
of the fact.
After building the attribute tree, irrelevant nodes can be easily deleted by
pruning the whole subtree at once.
Dimensions are chosen among the root's children; time should always be a
dimension.
Remaining numerical attributes that are children of the root can become the
fact's measures.

### Logical model

Data marts can come with different models.

- **ROLAP** (Relational OLAP): data is kept at the source, using the relational
    data model with aggregations computed only when needed, optimizing space
    but reducing query performance.
- **MOLAP** (Multidimensional OLAP): when extra storage space is available, an
    extra copy of data is stored (materialized) in a multidimensional structure
    to increase query performance.
- **HOLAP** (Hybrid OLAP): as a combination of MOLAP and ROLAP, data is kept at
    the source, but aggregations views are materialized for making queries
    faster even if space is limited.

#### ROLAP

ROLAP can be based on the **star schema**, where a central relation describes
the fact table, and which, alongside fact's measures, imports primary keys from
a set of other tables, one per dimension.
Given a fact schema, the logic schema has a table for each dimension, each with
a surrogate key/ID (for efficiency reasons) and all de-normalized, meaning that
they will contain redundancies if the dimension is root for a dimensional
hierarchy; for example, a hierarchy "product-category" will resolve in a single
table where category is repeated for each product, "flattening" the tree.
This highly speeds up joins but requires more space.

ROLAP can also be based on a **snowflake schema**, which is a star schema with
reduced de-normalization.
This means that dimension tables can be composed by a subset of attributes and
external keys to obtain the remaining.
The fact table imports primary dimension tables keys, which then can import
keys from secondary ones.
The snowflake schema reduces the required disk space, but needs new surrogate
keys for joins.

#### MOLAP

Aggregation computation is very expensive, therefore it is possible to
pre-compute and store materialized views, denoting the fact table but
aggregating data.
A view is characterized by a pattern (aggregation level); **primary views**
directly aggregate primary events, whereas **secondary views** operate on data
that already has been aggregated.

The set of materialized views can be represented with a **multidimensional
lattice**, which is a hierarchy defining on each node the attributes for the
fact table; on each level, based on which attributes have been aggregated, a
new view is defined.
Sometimes it can be very helpful to introduce new derived attributes, which
are obtained by applying operations on multiple values of the same tuple, as
computation on aggregated data, even if using the same operator, could lead to
wrong results.

#### Design guidelines

Given a conceptual schema, when building a **ROLAP**, the first thing to do is
choosing whether to use a star or snowflake schema.

Cross-dimensional attributes define N:M associations between dimensions, and as
such require a new table with keys as attributes.
Shared hierarchies converge into using the same dimensions; such dimension
tables should not be duplicated, but via surrogate IDs they are to be
referenced by both hierarchies.
Multiple edges between nodes can be modeled via a bridge table, where keys from
end tables of the relationship are linked, with a "weight" attribute that can
be added for representing the weight of the contribution.
Alternatively, especially if strictly requiring the star schema, multiple edges
can be modeled in the fact table directly, increasing de-normalization but
without needing a "weight" attribute, as quantity is recorded in the fact
table.

When building a **MOLAP**, materialized views become useful when they speed up
frequent queries.
Whether a view should be precomputed is based on contrasting requirements, such
as disk space, frequency of data updates or answer time constraints.
In a MD lattice, exact views are views that have been materialized to solve
specific queries, but they can come alongside less aggregate views, to optimize
solving more than a single query.
Combinations of views may also be used as good candidate views for reducing
elaboration costs.

