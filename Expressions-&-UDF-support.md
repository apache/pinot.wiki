### Requirement:
The query language for Pinot (_pql_) currently only supports _selection_, _aggregation_ & _group by_ operations on columns, and moreover, do not support nested operations. There are a growing number of use-cases of Pinot that require some sort of transformation on the column values, before and/or after performing _selection_, _aggregation_ & _group by_. One very common example is when we would want to aggregate _metrics_ over different granularity of times, without needing to pre-aggregate records on the individual granularity outside of Pinot. Another example would be when we would want to aggregate on _function_ (say difference) of multiple columns.

The high level requirement here is to support _expressions_ that represent a function on a set of columns in the queries, as opposed to just columns.

`select <exp1> from myTable where ... [group by <exp2>]`

Where exp1 and exp2 can be of the form:
`func1(func2(col1, col2...func3(...)...), coln...)...`

### Proposal:
We first propose the concept of a Transform Operator (_xform_) below. We then propose using these _xform_ operators to perform transformations before/after _selection_, _aggregation_ & _group by_ operations.

The _xform_ operator takes following inputs:

1. An expression tree capturing _functions_ and the _columns_ they are applied on. The figure below shows one such tree for expression: `f1(f2(col1, col2), col3)`
2. A set of document Id's on which to perform the _xform_.

![expressiontree](https://cloud.githubusercontent.com/assets/12615885/18767500/5e122488-80d4-11e6-8b8f-2015bd88f345.jpg)

The _xform_ produces the following output:

1. For each document Id in the input, it evaluates the specified expression, and produces one value.
  - It is Many:1 for columns, i.e. many columns in the input produce one column value in the output.
  - It is 1:1 for document Id's, i.e. for each document in the input, it produces one value in the output.

The _functions_ in the _expression_ can be either built-in into Pinot, or can be user-defined. We will discuss the mechanism for hooking up _UDF_ and the manageability aspects in later sections.

**Parser:**
The PQL parser is already capable of parsing expressions in the _selection_, _aggregation_ & _group by_ sections. Following is a sample query containing expression, and its parse tree shown in the image.

`select f1(f2(col1, col2), col3) from myTable where (col4 = 'x') group by f3(col5, f4(col6, col7))`


![parsetree](https://cloud.githubusercontent.com/assets/12615885/18768906/66958024-80dd-11e6-8549-1549254ac8c7.png)


**BrokerRequest:**
We convert the Parse Tree from the parser into what we refer to as _BrokerRequest_, which captures the parse tree along with other information and is serialized from Pinot broker to server.
While the parser does already recognize expressions in these sections, the _BrokerRequest_ currently assumes these to be columns and not expressions. We propose the following enhancements here:

1. _BrokerRequest_ needs to be enhanced to support not just _columns_ but also _expressions_ in the _selection_, _aggregation_ & _group by_ sections. _BrokerRequest_ is currently implemented via 'Thrift'. We will need to enhance _request.thrift_ to be able to support expressions. There are a couple of options here:

  - We use the same mechanism as _FilterQuery_ (which is how the predicates are represented).
  - Evaluate other structures that may be more suitable for expression evaluation. (TBD).


2. The back-end of the parser generates _BrokerRequest_ based on the parse tree of the query. We need to implement the functionality that takes the parse tree containing expressions in these sections and generates the new/enhanced _BrokerRequest_ containing expressions.


**Query Planning:**
In the [query planning](https://github.com/linkedin/pinot/wiki/Query-Execution) phase, Pinot server receives a _BrokerRequest_ (per query) and parses it to build a query plan, where it hooks up various plan nodes for filtering, _Selection/Aggregation/GroupBy_, combining together.

A new _TransformPlanNode_ class will be implemented that implements the _PlanNode_ interface.
The query planning phase will be enhanced to include new _xform_ plan nodes if the _BrokerRequest_ contains _expressions_ for _selection_, _aggregation_ & _group by_. These plan nodes will get hooked up appropriately during planning phase.




**Query Execution:**


** UDF's:**


**Backward compatibility:**