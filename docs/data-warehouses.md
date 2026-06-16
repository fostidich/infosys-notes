# Data warehouses

Business data can be organized based on two theoretical pyramids.
Business processes can be modelled as a pyramid where direction stays on top,
over management and then operations at the base.
The knowledge pyramid expresses a hierarchy where wisdom is on top followed by
knowledge, information and finally data.

Database systems architectures are based on one of two patterns: **OLTP**
systems, where transactions are mostly many small writes, focused on updating
the current/present representation snapshot with raw data, or **OLAP**, where
complex queries focus on reading historical, summarized data.
OLAP systems are to fulfill **FASMI** properties: fast, analytical, shared,
multidimensional, informational.

A **data warehouse** is a database integrated across the enterprise, providing
summary data and historical data which are keys for understanding and making
business decisions.
It is a single, complete and consistent store of data obtained from different
sources, to be used in business contexts.
A data warehouse can also be seen as a process for transforming data into
information.
In practice, it is a very large database, maintained separately from the
organization's operational DBs, and which assembles data useful for answering
business questions.

## ETL

Data in a data warehouse always goes through a set of steps: **extraction**,
which is the datum retrieval phase from external sources, **transformation**,
which is the application of a set of operations for improving data quality
(e.g. reconciliation, standardization), and finally **loading**, which is the
final datum insertion in the DB.
These compose the data preparation phase, which happens before executing data
analysis.

Data gets also associated with **metadata**, which is helpful for logging
information such as original sources, executed transformations, various
statistics, ownership and attached policies.

## OLAP operations

Data analysis in OLAP systems is made on a multidimensional fact model, which
is a schema able to show dimension hierarchies.
A **fact** is a relevant concept modelling a set of events; a **measure** is a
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
- **Roll-up**: data over a dimensions is aggregated to a higher level (e.g.
    monthly data to yearly).
- **Drill-down**: data over a dimension is de-aggregated.
- **Pivoting**: the cube is re-oriented over two selected dimensions; the
    dataset values and cardinality remain the same: pivoting is just a way to
    rearrange a 2D view.
- **Ranking**: addition of a sorting criterion.

## Data warehouse design

The process of designing a data warehouse is much different than designing a
operational DB.
Strategic decisions involve complex queries, which would often result in long
response times in typical relational DBs: DWs aim at maintaining a low number
of entities, but with high coverage.

Data warehouses are based on the multidimensional model; ER models cannot be
used.
The first phase of the design process is the **conceptual design**, where,
after schema reconciliation, user requirements are collected/elicited (e.g. via
interviews) and assembled into the **fact schema**.
Then, based on expected workload and data volume, the fact schema is used for
designing the logical schema.
Finally, a DBMS is chosen for converting the design to a physical schema.

### Conceptual model

In the fact schema, **facts** are represented with their **measures**, and are
connected to nodes expressing their **dimensions**.
When converting from a ER schema, facts in the DFM (**Dimensional Fact Model**)
describe either entities or many-to-many relationships among dimensions
(tables), with measures as attributes, and dimensions as other (dimensional)
entities.
Dimensional entities can also have their own (dimensional) attributes.
**Dimensional entities** can be hierarchical, organized in a directional tree
where nodes are **dimensional attributes**, edges describe aggregation
associations (e.g. date-week), and the root is the considered dimension at its
finest aggregation granularity.

| DFM       | ER                    | Description                 |
|-----------|-----------------------|-----------------------------|
| Fact      | Entity / N:M relation | Modelling of and event      |
| Measure   | Attribute             | Numerical value for a fact |
| Dimension | (Dimensional) entity  | Analyzed coordinate         |

A **primary event** is a record for a fact, represented as a tuple of values.
A **secondary event** is a tuple which aggregates primary events over a set of
dimensional attributes (pattern).
Dimensional attributes can also have **descriptive attributes** themselves,
which are additional information useful for selection predicates.

In a fact schema some edges (attributes, dimensions) can be optional.
Attributes can be cross-dimensional if they combine values from many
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
measure and considered dimension.
Empty fact schemata also exist if they have no measures, falling back to
default count in these cases.

#### Conceptual design

Good candidates for becoming facts are relations for frequently updated data,
oppositely to static old archives.
The attribute tree have attributes as nodes, with root the primary key of the
fact.
After building the attribute tree, irrelevant nodes are easy to delete as the
whole subtree can be pruned.
Dimensions are chosen among root's children; time should always be a dimension.
Remaining numerical attributes that are children of the root can become fact's
measures.

