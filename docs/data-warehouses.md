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
A fact is a relevant concept modelling a set of events; a measure is a
numerical value for a fact; a dimension is an analyzed coordinate for the fact.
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

