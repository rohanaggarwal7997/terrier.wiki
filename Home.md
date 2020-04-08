
# CTE Queries

## Overview

  

CTE Queries is a special class of queries that can execute a query using a temporary table created during the runtime of that CTE query.

A CTE query takes the output tuples of a query in the "as" clause and stores them in a temporary table which can be accessed by a second query.

  

    Ex : WITH EMPLOYEE AS (SELECT * FROM COMPANY) SELECT * FROM EMPLOYEE;

  

As given in the example, the query `SELECT * FROM COMPANY` is populated in a temporary table named "EMPLOYEE" and then the subsequent query uses the table EMPLOYEE. The advantage of such queries is that the temporary table can be used multiple times in the second query.

This prevents materialization of the table multiple times and therefore speeds up the query execution time.

  

The benchmark TPC-DS contains CTE queries and therefore for a database to run this benchmark it must provide support for them.

Our project aims to add support for non-recursive CTE queries in terrier.

  
  

## Scope

  

Since we are going to support a new class of queries we have to modify each component of the query processing pipeline.

The changes proposed in the components are:

1. Parser : The parser is adopted from PostgreSQL and supports the parsing of CTE Queries. At the beginning of the project, it was able to identify a CTE query. But there was no support for transformations of the CTE query and therefore it executed the second query without creating a new table and therefore did not work. We have added support for the "with" clause transformation and also wrote tests to check if all the required details are retained by the parser.

2. Binder : The binder is responsible for binding the tables to the ones mentioned in the query and also performs sanity checks on the query. The CTE query after being parsed, contains both the queries and therefore the existing binder infrastructure can be directly used.

3. Logical Plan (Optimizer) : We added logical plan nodes for CTE Scan. They will have a child as the query that populates them(for the leader - defined later), while for non leader they won’t have any children. Any node that wants to scan the temp table has this node as its child.

4. Physical Plan (Optimizer) : We added analogous physical plan nodes for CTE Scan. These are similar to the logical plan nodes and are just a pass through.

5. Plan Node (Optimizer) : We added plan nodes for the CTE Scan. These nodes have their output schema as a derived value expression of the output schema columns of their immediate children. Rest is a pass through as the physical plan nodes.

6. Execution Engine : The plan will contain a new plan node named "CTEScan". For the plan node we have to define it's builtins and also enable their addition to the tpl generated for a cte query. There can be multiple CTEScan plan nodes each one referring to the same temporary table. The first one(leader) to execute will initialize the table and create it(not in the catalog). The table oid created will be stored in a map in the execution context that takes the name as the key and oid as the value. The non-leader CTEScan nodes will use the map to access the table. The leader is responsible for adding the tuples to the temporary table when it first scans it.

  
  

## Architectural Design

Until the execution engine, the CTE queries are no different from normal queries and it involves us to replicate and make slight modifications to the existing query infrastructure.

The major changes start from the execution engine.

1.  We add the translator for the CTEScan plan node and add two builtins CTEScanInit and CTEScanNext. We also add the functionality to denote a plan node as leader.
    
2.  CTEScanInit: This builtin will create the table. We are not going to add a new temporary structure, rather use the ddl operator creating a table. The important distinction is that it will not be added to the catalog. This is to prevent other queries from getting access to it.
    
3.  CTEScanNext: The CTEScanNext will be different for leader and non-leader nodes. For a leader it will populate the table if the leader has consumed the existing contents of the table. For the non-leader nodes they will just consume the tuples present in it.
    

  
  

## Design Rationale

In this section we present the major differences in design choices between our implementation and the implementation in PostgreSQL of CTE.

  

PostgreSQL - Postgres breaks the pipeline model (volcano model). The root of the plan tree has an additional init plan node subchild, for which the root just calls the init function and cannot call next on it. A leader CTE Scan node present elsewhere in the tree when creates a new temp table. All CTE Scan nodes in the tree have a reference to this special subchild of the root. Each of them when they want to scan the temp table, scan it normally. If anybody reaches the end then they call next on the special sub-child of the root and also populate the temp table with the tuple that they got.  
  
Terrier - Instead of breaking the pipeline, we have decomposed the problem as follows.

  

1.  Even our plan tree will contain the leader and non leader nodes.
    
2.  Only the leader will create the temp table, and the (sub query that fills the temp table) will be its child.
    
3.  All other CTE scan nodes will not have any children and would read the temp table created by the leader.
    
4.  The leader will in the end delete the temp table.
    
5.  To access the temp table, when the leader creates it, he will add an entry in the execution context inside a map which all non leader nodes can use to get a reference to the temp table.
    

  

This model although does not support intra query parallelism among the CTE scan nodes. To add that functionality we would need to have the subquery generating the temporary table as a child of each of the CTE Scan plan nodes.

  

## Testing Plan

We plan to add tests for each individual component that we modify. Also, we plan to run some TPC-DS queries and also add their hard coded plans as tests in the system.

  

## Future Work

We would like to incorporate additional optimizations for non-recursive CTE queries which would lead to faster query times. To begin with, we'll look into the optimizations proposed by MariaDB,

1. Merging CTE to parent query: With this optimization applied, the CTE is merged into parent JOIN so that parts of the CTE definition replace corresponding parts of the parent query. This would lead to a reduced physical plan without the CTE nodes.

2. Condition Pushdown: Conditions in the WHERE clause of a query which depend only upon the columns of the CTE are pushed into the query defining this CTE inside the WITH clause. This would lead to a reduction in the size of the temp table.

  

Another direction of future work is adding the support for non-recursive CTEs to the terrier DBMS. Recursive CTEs are expressions that can refer to themselves and help achieve interesting use cases.

