# Data quality

In data-driven management, decisions are based on insights coming from the
collected and analyzed data.
The problem is the GIGO (Garbage In, Garbage Out) phenomenon, for which the
success of data-driven decision making highly depends on data quality and the
methods utilized for analyzing such data.

Real world data is often incomplete, inconsistent and contains many errors;
data preparation, cleaning and transformation typically comprise the majority
of data mining.
The definition of quality for data, from an information system perspective, is
related to the contradictions that can arise from the real world to the derived
users views.
In practice, data quality depends on the quantity of missing, duplicate,
inconsistent data, outliers, noise and out-of-date values.

Data quality management follows a set of steps and methodologies.
First, quality dimensions need to be defined and assessed, then issues are
analyzed and finally quality improved.
Most used dimensions are accuracy (the correctness, reliability and certainty
of data), completeness (the degree to which collections cover real-world data),
consistency (the satisfaction of semantic rules) and timeliness (if data is
sufficiently up to date).

## Quality improvement

Quality can be improved with one of two approaches.
A **data-based** approach focuses on data values only, without considering the
context, making the work easier and faster, whereas a **process-based**
approach is activated when errors occur and tries to find root causes.

Data-based **data cleaning** wants to eliminate inconsistencies and errors.
Upon collecting and profiling data, it executes standardisation/normalisation
(e.g. types conversion, tokenisation), corrects errors, detects duplicates and
outliers (e.g. with statistical models) for in the end assessing data quality.

**Profiling** is the process in which content and attribute structures are
analyzed, dependencies and overlaps of attributes are found and
missing/wrong/duplicate values are counted.

After localizing erroneous records, such errors are cleared by making new data
acquisitions.
Missing information could be on different levels (instance, schema); for
example, on an instance level, null values may resolve to actual missing values
or to default values.
Such missing values could be imputed with different methodologies, based on
which features (dataset mean/variance, functional dependencies) are taken into
consideration (e.g. with statistics, neural networks).
By analyzing statistics, outliers (unusually large or small values) can be
discarded too.
Duplicates are identified using some similarity measures.

## Big data

Having high quality data is the precondition for guaranteeing good results from
big data analysis.
Big data tries to overcome data quality with quantity, but still quality
remains an issue.

Challenges in big data are the high variety (e.g. of data types), volume
(causing problems for computational times), velocity (continues updates make
values outdated fast) and veracity (little standards for big data).

