# <style type="text/css">/*<![CDATA[*/ div.rbtoc1433367926661 {padding: 0px;} div.rbtoc1433367926661 ul {list-style: disc;margin-left: 0px;} div.rbtoc1433367926661 li {margin-left: 0px;padding-left: 0px;} /*]]>*/</style>

<div class="toc-macro rbtoc1433367926661">

*   [Objective](#PinotQueryExecution-Objective)
*   [High Level Overview](#PinotQueryExecution-HighLevelOverview)
    *   [Query processing phases](#PinotQueryExecution-Queryprocessingphases)
*   [Query Plan](#PinotQueryExecution-QueryPlan)
    *   [Aggregation Query](#PinotQueryExecution-AggregationQuery)
    *   [Aggregation Group By Query](#PinotQueryExecution-AggregationGroupByQuery)
    *   [Selection Query](#PinotQueryExecution-SelectionQuery)
*   [Low Level Details](#PinotQueryExecution-LowLevelDetails)
    *   [Segment Injection](#PinotQueryExecution-SegmentInjection)
    *   [Segment Pruner](#PinotQueryExecution-SegmentPruner)
    *   [Query Plan Maker](#PinotQueryExecution-QueryPlanMaker)
    *   [Plan Executor](#PinotQueryExecution-PlanExecutor)
    *   [Inter-Segment Query Plan](#PinotQueryExecution-Inter-SegmentQueryPlan)
    *   [Inner-Segment Query Plan](#PinotQueryExecution-Inner-SegmentQueryPlan)
*   [Operators](#PinotQueryExecution-Operators)
    *   [Inter-Segments Operators](#PinotQueryExecution-Inter-SegmentsOperators)
        *   [UResultOperator](#PinotQueryExecution-UResultOperator)
        *   [MCombineOperator](#PinotQueryExecution-MCombineOperator)
    *   [Inner-Segment Operators:](#PinotQueryExecution-Inner-SegmentOperators:)
        *   [FilterOperator](#PinotQueryExecution-FilterOperator)
        *   [BDocIdSetOperator](#PinotQueryExecution-BDocIdSetOperator)
        *   [MProjectionOperator](#PinotQueryExecution-MProjectionOperator)
        *   [MAggregationOperator](#PinotQueryExecution-MAggregationOperator)
        *   [BAggregationFunctionOperator](#PinotQueryExecution-BAggregationFunctionOperator)
        *   [MSelectionOnlyOperator](#PinotQueryExecution-MSelectionOnlyOperator)
        *   [MSelectionOrderByOperator](#PinotQueryExecution-MSelectionOrderByOperator)
        *   [MAggregationGroupByOperator](#PinotQueryExecution-MAggregationGroupByOperator)
        *   [MAggregationFunctionGroupByOperator](#PinotQueryExecution-MAggregationFunctionGroupByOperator)

</div>

# Objective

Query Executor will take an InstanceRequest and return InstanceResponse along with it.

# High Level Overview

## Query processing phases

![](/wiki/cf/download/attachments/109883134/image2015-5-19%201%3A47%3A44.png?version=1&modificationDate=1432025264000&api=v2)

*   Query Parsing: Pinot supports a slightly modified version of SQL which we refer to as PQL. PQL only supports a subset of SQL for example Pinot does not support Joins, nested sub queries etc. We use Antlr to parse the query into a parse tree. In this phase, all syntax validations are performed and default values are set for missing elements.
*   Logical Plan Phase: This phase takes in query parse tree and outputs a Logical Plan Tree. This phase is single threaded and is simple and constructs the appropriate logical plan operator tree based on the query type (selection, aggregation, group by etc) and metadata provided by the data source.
*   Physical Plan Phase: This phase further optimizes the plan based on individual segment. The optimization applied in this phase can be different across various segments.
*   Executor Service: Once we have per segment physical operator tree, executor service takes up the responsibility of scheduling the query processing tasks on each and every segment.  

![](/wiki/cf/download/attachments/109883134/image2015-5-19%201%3A59%3A51.png?version=1&modificationDate=1432025991000&api=v2)

# Query Plan

Below describes the query plan maker and gives three workflows of different query plans.

Query plan maker will make the query plan based on the query and data segment.

Based on the query type, we create three main query plans for aggregation query, aggregation group by query and selection query.

<div class="table-wrap">

<table class="confluenceTable">

<tbody>

<tr>

<th class="confluenceTh">

### Aggregation Query

</th>

<th class="confluenceTh">

### Aggregation Group By Query

</th>

<th class="confluenceTh">

### Selection Query

</th>

</tr>

<tr>

<td class="confluenceTd">![](/wiki/cf/download/attachments/109883134/AggregationPlanMaker.jpg?version=1&modificationDate=1432026377000&api=v2)</td>

<td class="confluenceTd">![](/wiki/cf/download/attachments/109883134/AggregationGroupByPlanMaker.jpg?version=1&modificationDate=1432026450000&api=v2)</td>

<td class="confluenceTd">![](/wiki/cf/download/attachments/109883134/SelectionPlanMaker.jpg?version=1&modificationDate=1432026457000&api=v2)</td>

</tr>

<tr>

<td class="confluenceTd">

<span>Aggregation Plan Node will take a list of AggregationFunctionPlanNode.</span>

<div><span>  
</span></div>

</td>

<td class="confluenceTd">

<span>AggregationGroupByPlan Node will take a list of AggregationFunctionGroupByPlanNode.</span>

<div><span>  
</span></div>

</td>

</tr>

</tbody>

</table>

</div>

# Low Level Details

## Segment Injection

InstanceRequest contains a list of segments(from routing table in broker) to query.

Query Executor will get those segments from InstanceDataManager.

## Segment Pruner

Different segment pruners are applied based on segment metadata.

For example,

TableSegmentPruner will prune segments not matching table name .

TimeRangeSegmentPruner will prune segment based on the time range specified in segment metadata level.

## Query Plan Maker

Plan maker will take request and apply it to all the segments passing segment pruners.

## Plan Executor

Plan Executor will take the query plan and run it, then return InstanceResponse.

## Inter-Segment Query Plan

Inter segment query plan is used to represent how to process query crossing multiple segments.

Below is an example of an Inter-Segment query plan.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl"><script type="syntaxhighlighter" class="theme: Confluence; brush: java; gutter: false"><![CDATA[Instance Level Inter-Segments Query Plan Node: Operator: UResultOperator Argument 0: Combine Plan Node : Operator: MCombineOperator Argument 0: BrokerRequest - BrokerRequest(aggregationsInfo:[ AggregationInfo(aggregationType:count, aggregationParams:{column=*}), AggregationInfo(aggregationType:sum, aggregationParams:{column=met_impressionCount}), AggregationInfo(aggregationType:max, aggregationParams:{column=met_impressionCount}), AggregationInfo(aggregationType:min, aggregationParams:{column=met_impressionCount}), AggregationInfo(aggregationType:avg, aggregationParams:{column=met_impressionCount}), AggregationInfo(aggregationType:distinctCount, aggregationParams:{column=dim_memberIndustry})]) Argument 1: isParallel - true Argument 2: Inner-Segment Plan Node : Operator: MAggregationOperator ...... Argument 3: Inner-Segment Plan Node : Operator: MAggregationOperator ...... ...... Argument 20: Inner-Segment Plan Node : Operator: MAggregationOperator ...... Argument 21: Inner-Segment Plan Node : Operator: MAggregationOperator ......]]></script></div>

</div>

## Inner-Segment Query Plan

Inner-segment query plan is for how to query inside one segment.

Based on the query type, we have three different Operator type:

MAggregationOperator, MSelectionOperator and MAggregationGroupByOperator.

Each will take care of how to run the given query on the data sources inside segment.

# Operators

For operators, we use prefix to identify the parameters it will take. 'U' is for only one parameter, 'B' is for two parameters, 'M' is for three or more or a list of parameters.

### Inter-Segments Operators

##### <span>UResultOperator</span>

UResultOperator is always the enter point of an instance request. It will take a MCombineOperator as input and return InstanceResponse to Broker.

<span>Call nextBlock() to get the InstanceResponse.</span>

##### <span><span>MCombineOperator</span></span>

<span><span>MCombineOperator will take multiple IntermediateResults as input and merge them together.  
</span></span>

Call nextBlock() to get an already merged IntermediateResultBlock.

### <span><span>Inner-Segment Operators:</span></span>

##### FilterOperator

<div>FilterOperator will take IndexSegment and brokerRequest as input and apply filter query on the segment.</div>

<div>Call nextBlock() to get a filtered docIdSet block that contains API to get a BlockDocIdSet.</div>

<div>DocIdSet block will be backed by bitmap or array.</div>

<div>Based on the filter query, a tree structure will be constructed. All the non-leaf nodes will be *AndOperator or *Operator. All the leaf nodes will be predicate operator.</div>

##### BDocIdSetOperator

BDocIdSetOperator takes IndexSegment and FilterOperator and docId buffer size as input.

Call nextBlock() to get a new DocIdSetBlock with at most buffer size docIds.

DocIdSetBlock contains a list of docIds. All the rows along with those docIds in given segment match the filter criteria.

##### MProjectionOperator

MProjectionOperator will take one DocIdSetOperator and multiple DataSources as input.

Call nextBlock() to get ProjectionBlock.

As MProjectionOperator is reused across multiple computation operators, ProjectionBlock provides APIs for aggregation and selection operators to get needed data blocks:

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl"><script type="syntaxhighlighter" class="theme: Confluence; brush: java; gutter: false"><![CDATA[ Block getBlock(String column); Block getDocIdSetBlock();]]></script></div>

</div>

##### <span style="font-size: 10.0pt;line-height: 13.0pt;">MAggregationOperator</span>

<div><span style="font-size: 10.0pt;line-height: 13.0pt;">Take ProjectionOperator and a list of Aggregation Function Operators.</span></div>

<div><span style="font-size: 10.0pt;line-height: 13.0pt;"><span>Call nextBlock() to kick off each AggregationFunctionOperator's nextBlock() and then merge to existed aggregation results.</span></span></div>

##### <span style="font-size: 10.0pt;line-height: 13.0pt;">BAggregationFunctionOperator</span>

<div><span style="font-size: 10.0pt;line-height: 13.0pt;"><span style="font-size: 10.0pt;line-height: 13.0pt;"></span></span>

<div><span>Take MProjectionOperator and an Aggregation Function Info as Input.</span></div>

<div>Call nextBlock() to iterator on the block and do iterator and return an aggregated result.</div>

<div>

##### <span style="font-size: 10.0pt;line-height: 13.0pt;"><span>MSelectionOnlyOperator</span>  
</span>

</div>

</div>

<div><span style="font-size: 10.0pt;line-height: 13.0pt;"><span>Take Selection query and MProjectionOperator as input.</span></span></div>

<div><span style="font-size: 10.0pt;line-height: 13.0pt;"><span>Call nextBlock() to take matched docIds and collect rows into a collection of Serializable[].</span></span></div>

<div><span style="font-size: 10.0pt;line-height: 13.0pt;"><span>Based on the query, we only scan limit number of documents, then return.  
</span></span></div>

<div><span style="font-size: 10.0pt;line-height: 13.0pt;"><span style="font-size: 10.0pt;line-height: 13.0pt;"></span></span>

##### <span><span>MSelectionOrderByOperator</span></span>

<span style="font-size: 10.0pt;line-height: 13.0pt;"><span style="font-size: 10.0pt;line-height: 13.0pt;"></span></span>

<div><span><span>Take Selection query and MProjectionOperator as input.</span></span></div>

<span style="font-size: 10.0pt;line-height: 13.0pt;"><span style="font-size: 10.0pt;line-height: 13.0pt;"></span></span>

<div><span><span>Call nextBlock() to iterate on each data block, collect matched docIds and put them into a priority queue of <span><span>Serializable[]</span> </span>to maintain the top X events based on ordering.</span></span></div>

</div>

##### <span style="font-size: 10.0pt;line-height: 13.0pt;">MAggregationGroupByOperator</span>

<div><span style="font-size: 10.0pt;line-height: 13.0pt;"><span>Take ProjectionOperator, GroupBy information and a list of Aggregation Function Operators.</span></span></div>

<div><span style="font-size: 10.0pt;line-height: 13.0pt;"><span style="font-size: 10.0pt;line-height: 13.0pt;"></span></span>

<div><span>Call nextBlock() to kick off each AggregationFunctionGroupByOperator's nextBlock().</span></div>

</div>

##### <span style="font-size: 10.0pt;line-height: 13.0pt;">MAggregationFunctionGroupByOperator</span>

<span style="font-size: 10.0pt;line-height: 13.0pt;">Take aggregation function info, group by info, and MProjectionOperator as input.</span>

<span style="font-size: 10.0pt;line-height: 13.0pt;">Call <span>nextBlock</span>() to get a block of data sources and apply aggregation group by query on those blocks.</span>

<span style="font-size: 10.0pt;line-height: 13.0pt;">Each nextBlock() will collect all the matched docIds and do aggregation per doc. GroupKey is also created when doing aggregation.</span>

<span style="font-size: 10.0pt;line-height: 13.0pt;">For dictionary based operator, group key is created to fit into a long variable based on the size of bits used for each column. Sum of bits used for each group key column should smaller than 64.  
</span>

<span style="font-size: 10.0pt;line-height: 13.0pt;">If group key is not fit for a long value or the group column has no dictionary, we will construct string group key.</span>

<span style="font-size: 10.0pt;line-height: 13.0pt;">  
</span>