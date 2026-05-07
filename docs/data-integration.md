# Data integration

Data integration is the process of combining data coming from different sources
for providing a unified vision of the data.

Big data, in data integration, can be described with the following adjectives.

- Volume: each data source can contain huge quantities of data
- Velocity: data sources could be very dynamic, generating data at high rates
- Variety: data can be very heterogeneous both at the schema level or at the
    single entity type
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
First, data can be merged in a new DB (**materialized DB**), in which ETL
(extract, transform, load) operations can be actuated periodically, typically
making it a data warehouse.
Otherwise, data might be kept at sources, and exchanged via a common frontend
(virtual, **non-materialized DB**).
A **data warehouse** is optimal when there's need for systematic data analysis
and data mining, but on operational systems, in which data must always be up to
date, **virtual integration** is more appropriate as always able to return
fresh answers to queries.

In an integration system, when a query is submitted, it is first decomposed for
determining to which dataset each part refers.
Such systems are useful also for unique, centralized DBs in single companies,
since often happens that each area designs its own schema, generating
redundancies and inconsistencies.
Here, the main DB schema is kept unique, but each functionality gets a
personalized view, which also allows for easy access control.
Adopting this strategies can also help in systems with a distributed DB.

## Schema reconciliation

When integrating many data sources (multi-database scenario), queries are
received in the language of the global schema; such queries must be partitioned
and translated for querying their respective source.
Then, data coming from all sources must be combined to build the final answer.

This data and data sources can be heterogeneous for technology (DMBS), query
language, structure and format (e.g. SQL, NoSQL).
First, a global schema must be defined, for then creating a logical view
(mapping with source); after integrating data, answers to queries can be
obtained through data views.

Especially regarding the format in which data comes, models can differ on a
variety of aspects, generating conflicts which must be resolves.
Such conflicts may be in names, types, structures, cardinalities, keys or
in semantic variations (e.g. measurement systems or notations).

### Logical view definition

A logical view definition is achieved when defining a set of views, mapping
global and source's tables.
This task can be achieved with one of two techniques, depending if starting
from the sources schema or the global one.

**GAV (Global As View)** expresses the global schema in terms of the data
sources.
**LAV (Local As View)** designs the global view independently, requiring
further reasoning for adapting sources schemas to it.
An hybrid approach (GLAV) might also be used.

In GAV, the global schema is built by combining views from each data source.
Attributes may be renamed and "added" to the global schema, typically by using
operators such as union, outer-union, join, outer-join or generalization.

In LAV, first the global schema is defined, then a view on each data source is
made, "selecting" and renaming the available attributes to transfer in the
global schema.

Adding a new source in GAV can be very easy in simple cases, possibly by just
appending a union, but view definitions may be much more complex in practice,
often requiring rethinking the global schema.
Instead, adding or editing a data source in LAV is much simpler, as just its
view needs to be updates.
However, in LAV, data sources are often assumed to be incomplete, since
by needing to adapt to a global schema, some attributes may be missing;
moreover, such absent values might cause inconsistencies in query responses.

Queries made on the global schema may differ from queries made on the data
sources directly.

- A mapping is **sound** when the global can deliver just a subset of what
    queries in the data sources would return.
- A mapping is **complete** when the global schema provides more data than
    what's available in sources.
- A mapping is **exact** when what's returned coincide.

GAV, due to possible integrity constraints, can be either exact or only sound.
LAV, since the global schema is defined independently, can be either exact or
only complete.

## Record linkage

Record linkage is the task which aims at finding information, from different
sources, that refer to the same entities; it is in fact also called entity
resolution.

Tuples may contain the same datum but written in a different way; for example,
apart from typing errors, there may be abbreviations, nicknames, inversions or
different representation conventions.

Finding strings from different tuples that match can be done by computing a
similarity measurement.
For example, given a **similarity function**, the closer `s(x, y)` is to zero,
the lower is the similarity.
To automate the process, two string can be declared equal if `s(x, y) > t`,
being `t` an arbitrary threshold.
Oppositely, a **distance function** `d(x, y)` may also be in use, but computing
the opposite of the similarity.

The **Levenshtein (edit) distance** finds the minimal number of operations
(character insert, deletion or replacement) that are needed to transform string
A to string B.
Similarity can be computed as `s(a, b) = 1 - d(a, b) / max(len(a), len(b))`.

The **Jaro-Winkler comparator** counts the number `c` of common characters
between A and B, and the number of transposition `t` needed to match those.
Similarity can be computed as
`s(a, b) = 1/3 * (c / len(a) + c / len(b) + (c-t) / c)`.

**Set-based similarity** views strings as multi-sets of tokens, not characters.
For example, if tokens are set to have length of 2, a string `abcd` will become
a set `A = {#a, ab, bc, cd, d#}`
Then a similarity function can be applied on such sets.
The **Jaccard measure** is the ratio between the cardinalities of the
intersection and the union: `J(A, B) = |A ∩ B| / |A ∪ B|`.

A **phonetic similarity approach** calculates a code for each word based on its
pronunciations, for then considering similar two words with same codes.
The **American Soundex** computes a four character codes: the first character
is retained from the first in the word; then, each vowel and similar characters
are skipped, whereas each consonant is mapped with a code number (similar
consonants get the same number); consecutive letters are taken just ones, and
in the end if the code is shorter or longer than 4, it is either padded with
zeros or truncated.

There is also the possibility of using **rule-based matching**, for which a set
of rules are either manually written (e.g. explicitly stating that two tuples
refer to the same datum), or learned either via supervised (e.g.
classification) or unsupervised (e.g. clustering) learning.
Additionally, via AI or DB statistics, known probability distributions can be
used to perform a **probabilistic matching**.

Applying a similarity function is quadratic in the size of the dataset.
However, there are solutions for reducing this complexity.

- **Blocking** partitions the file in blocks, where each block comprises just
    the records with the same blocking key; comparisons are made just within
    the same block/partition.
- **Sorted neighborhood** sorts the file and moves a window of a fixed size on
    the records, comparing just the tuples in the window.
- **Pruning (filtering)** tries to remove records that cannot match from the
    search space, avoiding their comparisons.

## Data fusion

The purpose of data fusion is the reconciliation of inconsistent information,
by finding a way of combining non-identical content that did not match.
Inconsistencies are resolved with a resolution function, which takes the
records of the sources and combines them.
Not all sources may be correct in the first place, or they might not have the
whole view of the record, but just partial information.
Wrappers take the query result of data sources and translate them into a format
which is understandable by the application.

