# PostgreSQL 查询优化器与执行器学习计划

这份计划默认你已经会使用 PostgreSQL，并且已经读过一些存储引擎相关源码。目标不是学习 SQL 基础，而是深入理解查询从进入后端进程到生成执行计划、再到执行器产出结果的完整过程，最终能够跟踪、解释并小范围修改 planner/executor 的行为。

## 学习方法

每次只用一条 SQL 作为线索贯穿源码。每个阶段都按这个节奏推进：

1. 先读对应目录的 README 或文件头部注释。
2. 用调试器或日志跟踪主调用链。
3. 先画清楚关键结构体之间的关系，再读实现细节。
4. 对同一条 SQL 执行 `EXPLAIN (ANALYZE, VERBOSE, BUFFERS)`。
5. 记录 SQL 如何一步步变成 `Query`、`Path`、`Plan`、`PlanState`。

建议先准备一张简单表：

```sql
CREATE TABLE t (
    id int primary key,
    name text,
    score int
);

INSERT INTO t
SELECT i, 'name-' || i, i % 100
FROM generate_series(1, 100000) AS s(i);

ANALYZE t;
```

第一批跟踪 SQL：

```sql
SELECT * FROM t WHERE id = 1;
SELECT * FROM t WHERE score = 42;
SELECT * FROM t WHERE score = 42 ORDER BY name;
```

## 阶段 1：查询生命周期主线

目标：跟踪一条简单 `SELECT` 从前端命令处理到执行器输出结果的完整流程。

阅读文件：

- `src/backend/tcop/postgres.c`
- `src/backend/tcop/pquery.c`
- `src/backend/parser/parser.c`
- `src/backend/parser/analyze.c`
- `src/backend/rewrite/rewriteHandler.c`
- `src/backend/optimizer/plan/planner.c`
- `src/backend/executor/execMain.c`
- `src/backend/executor/execProcnode.c`

重点跟踪函数：

- `exec_simple_query`
- `pg_parse_query`
- `pg_analyze_and_rewrite`
- `pg_plan_queries`
- `PortalStart`
- `PortalRun`
- `ExecutorStart`
- `ExecutorRun`
- `ExecProcNode`

笔记输出：

- `study/01-query-lifecycle.md`

需要回答的问题：

- 原始 SQL 在哪里变成 raw parse tree？
- parse analysis 在哪里生成 `Query`？
- rewrite 阶段在哪里发生？
- planning 在哪里生成 `PlannedStmt`？
- executor 在哪里初始化？
- 哪个函数不断从 plan tree 中拉取 tuple？

## 阶段 2：Planner 核心数据结构

目标：先理解优化器使用的数据结构，再深入 cost 和 path 生成逻辑。

阅读文件：

- `src/backend/optimizer/README`
- `src/include/nodes/parsenodes.h`
- `src/include/nodes/pathnodes.h`
- `src/include/nodes/plannodes.h`
- `src/include/nodes/execnodes.h`
- `src/backend/optimizer/util/relnode.c`
- `src/backend/optimizer/util/pathnode.c`
- `src/backend/optimizer/util/restrictinfo.c`

重点结构体：

- `Query`
- `PlannerInfo`
- `RelOptInfo`
- `Path`
- `IndexPath`
- `JoinPath`
- `Plan`
- `RestrictInfo`
- `EquivalenceClass`
- `PathKey`

笔记输出：

- `study/02-planner-data-structures.md`

需要回答的问题：

- `Query`、`Path`、`Plan`、`PlanState` 分别代表什么？
- `PlannerInfo` 负责保存哪些全局规划上下文？
- `RelOptInfo` 如何表示 base relation 和 join relation？
- restriction clauses 存在哪里？
- 排序需求如何用 `PathKey` 表达？

## 阶段 3：基础表路径与代价模型

目标：理解 PostgreSQL 如何生成并比较不同扫描路径。

阅读文件：

- `src/backend/optimizer/plan/planmain.c`
- `src/backend/optimizer/path/allpaths.c`
- `src/backend/optimizer/path/indxpath.c`
- `src/backend/optimizer/path/costsize.c`
- `src/backend/optimizer/util/plancat.c`

重点跟踪函数：

- `query_planner`
- `make_one_rel`
- `set_base_rel_sizes`
- `set_base_rel_pathlists`
- `set_plain_rel_size`
- `set_plain_rel_pathlist`
- `create_seqscan_path`
- `create_index_paths`
- `cost_seqscan`
- `cost_index`

实验 SQL：

```sql
EXPLAIN (ANALYZE, VERBOSE, BUFFERS)
SELECT * FROM t WHERE id = 1;

EXPLAIN (ANALYZE, VERBOSE, BUFFERS)
SELECT * FROM t WHERE score = 42;

CREATE INDEX ON t(score);
ANALYZE t;

EXPLAIN (ANALYZE, VERBOSE, BUFFERS)
SELECT * FROM t WHERE score = 42;
```

笔记输出：

- `study/03-scan-path-and-cost.md`

需要回答的问题：

- 表行数估算从 catalog/statistics 的哪里读取？
- 查询为什么选择 `Seq Scan`、`Index Scan` 或 `Bitmap Heap Scan`？
- 哪些 cost 字段决定最终胜出的 path？
- `ANALYZE` 后计划为什么会变化？

## 阶段 4：Join Planning

目标：理解 join relation 的构建，以及 join path 的生成和选择。

准备数据：

```sql
CREATE TABLE a (
    id int primary key,
    x int
);

CREATE TABLE b (
    id int primary key,
    aid int,
    y int
);

INSERT INTO a
SELECT i, i % 100
FROM generate_series(1, 50000) AS s(i);

INSERT INTO b
SELECT i, (i % 50000) + 1, i % 200
FROM generate_series(1, 200000) AS s(i);

CREATE INDEX ON b(aid);
ANALYZE a;
ANALYZE b;
```

阅读文件：

- `src/backend/optimizer/path/joinrels.c`
- `src/backend/optimizer/path/joinpath.c`
- `src/backend/optimizer/plan/initsplan.c`
- `src/backend/optimizer/plan/analyzejoins.c`
- `src/backend/optimizer/geqo/geqo_main.c`

重点跟踪函数：

- `deconstruct_jointree`
- `make_rels_by_clause_joins`
- `make_join_rel`
- `populate_joinrel_with_paths`
- `add_paths_to_joinrel`
- `try_nestloop_path`
- `try_hashjoin_path`
- `try_mergejoin_path`

实验 SQL：

```sql
EXPLAIN (ANALYZE, VERBOSE, BUFFERS)
SELECT *
FROM a JOIN b ON a.id = b.aid
WHERE a.x = 42;

SET enable_hashjoin = off;
SET enable_mergejoin = off;

EXPLAIN (ANALYZE, VERBOSE, BUFFERS)
SELECT *
FROM a JOIN b ON a.id = b.aid
WHERE a.x = 42;
```

笔记输出：

- `study/04-join-planning.md`

需要回答的问题：

- join relation 如何用 `RelOptInfo` 表示？
- join clauses 在哪里被分类？
- 一个 hash join path 合法需要满足什么条件？
- 一个 merge join path 合法需要满足什么条件？
- 关闭某种 join 方法后，path 选择如何变化？

## 阶段 5：Plan 生成

目标：理解最终胜出的 cheapest path 如何变成可执行的 plan tree。

阅读文件：

- `src/backend/optimizer/plan/createplan.c`
- `src/backend/optimizer/plan/setrefs.c`
- `src/backend/optimizer/plan/subselect.c`
- `src/backend/optimizer/plan/planner.c`

重点跟踪函数：

- `create_plan`
- `create_scan_plan`
- `create_join_plan`
- `create_nestloop_plan`
- `create_hashjoin_plan`
- `create_mergejoin_plan`
- `set_plan_references`

笔记输出：

- `study/05-create-plan.md`

需要回答的问题：

- `Path` 转成 `Plan` 时，哪些优化阶段信息会被丢掉？
- `set_plan_references` 添加或规范化了哪些信息？
- target list 和 quals 如何进入具体 plan node？
- `PlannedStmt` 如何包装最终 plan tree？

## 阶段 6：Executor 拉模型

目标：理解执行器初始化过程，以及 tuple 是如何被逐个拉取出来的。

阅读文件：

- `src/backend/executor/README`
- `src/backend/executor/execMain.c`
- `src/backend/executor/execProcnode.c`
- `src/backend/executor/execScan.c`
- `src/backend/executor/execExpr.c`
- `src/backend/executor/execExprInterp.c`
- `src/include/nodes/execnodes.h`

重点跟踪函数：

- `ExecutorStart`
- `InitPlan`
- `ExecInitNode`
- `ExecutorRun`
- `ExecutePlan`
- `ExecProcNode`
- `ExecEndNode`

重点结构体：

- `QueryDesc`
- `EState`
- `PlanState`
- `ExprState`
- `TupleTableSlot`
- `Instrumentation`

笔记输出：

- `study/06-executor-pull-model.md`

需要回答的问题：

- 每个 `Plan` 如何变成对应的 `PlanState`？
- 节点执行函数指针在哪里设置？
- 为什么说 PostgreSQL executor 是 pull model？
- expression 为什么要独立初始化成 `ExprState`？

## 阶段 7：典型执行节点

目标：从初始化到输出 tuple，跟踪具体执行节点的行为。

阅读文件：

- `src/backend/executor/nodeSeqscan.c`
- `src/backend/executor/nodeIndexscan.c`
- `src/backend/executor/nodeBitmapHeapscan.c`
- `src/backend/executor/nodeNestloop.c`
- `src/backend/executor/nodeHashjoin.c`
- `src/backend/executor/nodeHash.c`
- `src/backend/executor/nodeSort.c`
- `src/backend/executor/nodeAgg.c`

重点跟踪函数：

- `ExecInitSeqScan`、`ExecSeqScan`
- `ExecInitIndexScan`、`ExecIndexScan`
- `ExecInitNestLoop`、`ExecNestLoop`
- `ExecInitHashJoin`、`ExecHashJoin`
- `ExecInitSort`、`ExecSort`
- `ExecInitAgg`、`ExecAgg`

笔记输出：

- `study/07-executor-nodes.md`

需要回答的问题：

- 哪些节点每次 `ExecProcNode` 调用返回一个 tuple？
- 哪些节点必须先消费完整 child plan，才能返回结果？
- scan 节点如何调用 table/index access method？
- join 节点如何在多次调用之间保存执行状态？

## 阶段 8：Instrumentation 实验

目标：通过小范围源码修改验证自己的理解。

建议本地实验：

1. 在 `standard_planner`、`query_planner`、`create_plan` 中加入 `elog(DEBUG1, ...)`。
2. 在 `ExecInitNode` 和几个具体节点初始化函数中加入 `elog(DEBUG1, ...)`。
3. 给 `ExecSeqScan`、`ExecIndexScan`、`ExecHashJoin` 加计数或日志。
4. 修改 `costsize.c` 中一个很小的常量或公式，观察执行计划变化。
5. 对比源码日志与 `EXPLAIN (ANALYZE, VERBOSE, BUFFERS)` 输出。

有用的会话设置：

```sql
SET client_min_messages = debug1;
SET debug_print_parse = on;
SET debug_print_rewritten = on;
SET debug_print_plan = on;
```

笔记输出：

- `study/08-planner-executor-lab.md`

需要回答的问题：

- 实际运行时的调用顺序是否符合 plan tree 的形状？
- 哪些节点在执行开始前就已经初始化？
- 哪些节点能立即产出 tuple，哪些节点会先阻塞并完成 materialize/sort/hash？
- 一个 cost-model 小改动如何影响最终 plan？

## 参考地图

查询处理流水线：

```text
SQL text
  -> Raw parse tree
  -> Query
  -> Rewritten Query
  -> Path search
  -> Plan
  -> PlannedStmt
  -> PlanState
  -> TupleTableSlot output
```

核心目录：

- Parser：`src/backend/parser`
- Rewrite：`src/backend/rewrite`
- Planner：`src/backend/optimizer`
- Executor：`src/backend/executor`
- Nodes：`src/include/nodes`
- Statistics：`src/backend/statistics`
- Access methods：`src/backend/access`

最终建议产出：

- `study/query-optimizer-executor-map.md`

这份最终笔记应该包含一张端到端流程图、关键结构体说明、主函数调用链，以及 3 个来自 `EXPLAIN ANALYZE` 的具体 case study。
