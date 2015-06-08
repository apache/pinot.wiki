# Overview

Pinot can be configured in hybrid mode, which means that data is ingested from a real time data source and overwritten on a continuous basis through an offline system, typically a Hadoop MapReduce job.

![Pinot hybrid workflow](Pinot - Hybrid flow.png)

## Rationale

While it would seem easier to have an online-only workflow, in our experience, having both an offline and online workflow allows more flexibility than an online-only workflow, as certain operations are significantly harder to do in an online-only workflow.

