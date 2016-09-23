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

![](expressionTree.jpg)

The _xform_ produces the following output:

1. For each document Id in the input, it evaluates the specified expression, and produces one value.
  - It is Many:1 for columns, i.e. many columns in the input produce one column value in the output.
  - It is 1:1 for document Id's, i.e. for each document in the input, it produces one value in the output.

The _functions_ in the _expression_ can be either built-in into Pinot, or can be user-defined. We will discuss the mechanism for hooking up _UDF_ and the manageability aspects in later sections.

**Parser:**
The PQL parser is already capable of parsing expressions in the _selection_, _aggregation_ & _group by_ sections. Following is a sample query containing expression, and its parse tree shown in the image.

`select f1(f2(col1, col2), col3) from myTable where (col4 = 'x') group by f3(col5, f4(col6, col7))`

![](parseTree.png)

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

![](PlanNode.png)

**Query Execution:**
In the query execution phase, the _run_ method for _TransformPlanNode_ will return a new _TransformOperator_. This operator is responsible for applying a transformation to a given set of documents, as specified by the _expression_ in the query. The output _block_ of this operator will be fed into other operators as per the query plan.

**UDF's:**
The functions in _expressions_ can either be built-in functions in Pinot, or they can be user-defined. There are a couple of approaches for supporting hooking up of UDF's into Pinot:

1. If the function is generic enough and reusable by more than one clients, it might be better to include it as part of Pinot code base. In this case, the process for users would be to file a pull-request, which would then be reviewed and become part of Pinot code base.

2. Dynamic loading of user-defined functions:
  * Users can specify jars containing their UDF's in the class path.
  * List of UDF's can be specified in server config, and the server can ensure that it can find and load classes for each UDF specified in the config. This allows for a one-time static checking of availability of all specified UDF's.
  * Alternatively, the server may do a dynamic check for each query to ensure all UDF's specified in the query are available and can be loaded.


**Backward compatibility:**
Given that this proposal requires modifying _BrokerRequest_, we are exposed to backward compatibility issues where  different versions of broker and server are running (one with the new feature and another without). We propose to address this as follows:

1. The changes to _BrokerRequest_ to include _expressions_ instead of _columns_ would only take effect if a query containing _expression_ is received. For the query just contains _columns_ instead of _expressions_, we fall be to existing behavior and send the _columns_ as they are being sent in the current design (ie not as a special case of an _expresion_).

2. This will warrant the following sequencing:
   * Broker upgraded before server.
   * New queries containing _expressions_ should be sent only after both broker and server are upgraded.

**Limitations:**
We see the following limitations in functionality currently:

1. Nesting of _aggregation_ functions is not supported in the expression tree. This is because the number of documents after _aggregation_ is reduced. In the expression below, _sum_ of _col2_ would yield one value, whereas _xform1_ one _col1 would yield the same number of documents as in the input.

`sum(xform1(col1), sum(col2))`

2. The current parser does not support precedence/associativity of operators, it just builds parse tree from left to right. Addressing this is outside of the scope of this project. Once the parser is enhanced to support this, _expression_ evaluation within query execution would work correctly without any code changes required.
