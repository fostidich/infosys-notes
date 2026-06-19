# Data lakes

Modern data architectures try to solve problems that often appeared in
traditional architectures, to cope with many of the new arising paradigms (e.g.
SaaS, IoT, AI/ML, logs management, RT analysis) that produce a growth of
heterogeneous data, high-complexity use cases, cloud-native storage/compute and
consequently cause new types of organization misalignments.

## Data warehouses vs data lakes

Data warehouses often lack the necessary flexibility due to their inherently
centralized architecture and due to their inability to support the variability
of data analysis and the volume and variety of datasets.
On a high level, **data warehouses** have very different purposes than **data
lakes**.
A DW is mostly used for business intelligence and KPIs reports, requiring high
data quality but inducing slow and rigid handling of data; they also operate
on highly aggregated data.
A DL instead expects raw, detailed data, requiring scalability and often
support for ML and AI capabilities.
DWs requires that data has been modeled before being loaded
(**schema-on-write**), DLs permit data modeling at the time of use
(**schema-on-read**).

## Data lakehouse

Data warehouses and data lakes could be combined in a **data lakehouse**, which
wants to combine the flexibility of lakes with the analysis capabilities of
warehouses.
The strength of a data lakehouse comes in its data governance layer, which
enforces cataloguing, data curation, metadata quality and access policies.
Dense metadata is a good solution for avoiding that data lakes become data
swamps.

## Metadata

Metadata can be of various types.
**Technical metadata** lists information about the schema (attributes, types,
formats) and about profiling, such as statistical analysis, operations like
max/min/avg for attributes, cardinality (unique values for attributes),
selectivity (uniqueness of attributes) and density (nulls count).
**Business metadata** provide domain-aware descriptions for the dataset, often
derived from ontologies.
**Tags** can be helpful for associating data with other information such as its
sources.

Typically, in order to maximise discoverability of metadata values, an external
**metadata catalog** is integrated in data lakes; data lakehouses usually come
with a native cataloguing component.

Thanks to data lakehouses, and thanks to good metadata, data quality can be
easily enforced, on various levels, via the **medallion architecture**, which
proposes storing replicated raw data at the bronze layer, cleansed data at the
silver layer, and curated business-level tables at the gold layer.

## Data lake federation

A data lake federation is a model for sharing data within or across
organizations.
The federation is composed of many nodes, each with its own **operational
layer** (with their own repositories), **service component layer** (data-access
services for exposing datasets via e.g. REST, FTP) and **service/middle layer**
(defining access policies and required transformations based on requester, e.g.
anonymization).
On the federation layer, a set of rules should be defined for directing the
creation of an infrastructural and applicative ecosystem that enables easy data
sharing.
On a cooperation layer (e.g. in a community cloud), a set of tools has to be
defined for managing multi-centric operations, i.e. operations that call more
than one node.
Such calls are usually made with a pay-as-you-go pattern, where temporary links
based on metadata help reformulating incoming queries for determining which
datasets and which predicates are needed.

## Data mesh

In data meshes ownership shifts form centralized ETL pipelines to decentralized
units closer to the operational data sources, following a domain-driven design.
Teams apply quality control and product thinking to the dataset, knowing that
other teams will fetch their "data product".
**DATSIS** principles should be implemented: discoverability, addressability,
trustworthiness, self-describing, interoperability and security.
Especially self-serving capabilities should be engineered for automating the
data product lifecycle, providing tools for accessing services without
specialized knowledge.
On a higher level, standardization and interoperability for automations should
be enforced by a federated computational governance set of rules.

Each business domain is responsible for owning its data end-to-end, producing
high-quality data products and following rules (SLA) such as naming standards,
formats, privacy and metadata requirements.
Domain-owned data should still work together across all the company, and to do
so teams become cross-functional, including engineers, analysts and product
owners.

To recap, a data mesh is a distributed approach to data where data is seen as a
product, with federated governance enforcing domain ownership and requiring
self-serving data platforms.

