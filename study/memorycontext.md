# PostgreSQL MemoryContext 学习笔记

## 1. MemoryContext 是什么

`MemoryContext` 是 PostgreSQL 后端进程里的内存管理抽象。

它的核心作用不是替代所有底层内存分配机制，而是给 `palloc()` 分配出来的对象附加一个清晰的生命周期。

源码里 `palloc.h` 的注释已经点明了这个设计：

```text
Every chunk obtained from palloc()/MemoryContextAlloc()
is allocated within a specific context.
```

也就是说，`palloc()` 分配出来的每一块内存都属于某个 `MemoryContext`。

当这个 context 不再需要时，可以直接：

```c
MemoryContextReset(context);
```

或者：

```c
MemoryContextDelete(context);
```

这样就能把属于这个 context 的内存整体清理掉，而不是逐个对象手动 `pfree()`。

## 2. 它主要解决什么问题

PostgreSQL 是 C 写的，如果每个对象都靠手动 `malloc/free`，复杂查询、错误处理、事务回滚、缓存失效这些路径都会很容易泄漏内存。

`MemoryContext` 解决的是：

```text
把生命周期相同的一批对象放到同一个 context 里；
生命周期结束时，整体 reset 或 delete。
```

例如一条 SQL 执行过程中可能产生：

```text
SQL 字符串
raw parse tree
Query tree
Plan
Executor state
Tuple
ExprState
临时 List / Node
```

这些对象并不都活得一样久：

```text
一条客户端消息结束就能释放
一个事务结束才能释放
一个 Portal 结束才能释放
一个 cached plan 被 drop 才能释放
整个 backend 进程结束才释放
```

所以 PostgreSQL 不只是问“分配多少内存”，更重要的是问：

```text
这块内存应该活到什么时候？
```

`MemoryContext` 就是这个问题的答案。

## 3. 为什么要用树结构

PostgreSQL 把 memory context 组织成树，是为了表达从属关系和分层生命周期。

可以粗略理解成：

```text
TopMemoryContext
├── CacheMemoryContext
│   ├── CachedPlanSource context
│   │   └── CachedPlan context
│   └── syscache / relcache 相关缓存
├── TopTransactionContext
│   └── CurTransactionContext
├── MessageContext
├── PortalContext
│   └── ExecutorState context
└── ErrorContext
```

树结构的好处是：

1. 父 context 可以拥有多个子 context。
2. 删除父 context 时，可以连带清理子 context。
3. 不同生命周期的数据可以挂在不同分支下。
4. 某个对象需要活得更久时，可以把它的 context 挂到更长寿的父 context 下。

比如 cached plan 最开始可能是在一个临时上下文下面创建的。如果它被保存起来，就会被移动到更长寿的 `CacheMemoryContext` 下。

这类操作会使用：

```c
MemoryContextSetParent(context, new_parent);
```

所以树结构不是为了“好看”，而是为了表达：

```text
谁拥有谁；
谁释放时应该连带释放谁；
谁应该比谁活得更久。
```

## 4. CurrentMemoryContext

`CurrentMemoryContext` 是 `palloc()` 默认使用的分配目标。

在 `palloc.h` 中：

```c
extern PGDLLIMPORT MemoryContext CurrentMemoryContext;
```

普通代码里不建议直接改它，而是使用：

```c
MemoryContext oldcxt = MemoryContextSwitchTo(new_context);

/* 这里的 palloc() 都会分配到 new_context */

MemoryContextSwitchTo(oldcxt);
```

`MemoryContextSwitchTo()` 本身很简单，逻辑就是：

```c
MemoryContext old = CurrentMemoryContext;
CurrentMemoryContext = context;
return old;
```

所以读 PostgreSQL 源码时，看到：

```c
MemoryContextSwitchTo(xxx_context);
```

就要意识到：后面的 `palloc()`、`pstrdup()`、`copyObject()` 等分配行为，很可能都进入了这个新的 context。

## 5. MemoryContext 是共享内存池吗

不是。

`MemoryContext` 主要管理的是当前 backend 进程的私有内存。

它不是这种模型：

```text
PostgreSQL 启动时切一大块 shared memory；
所有 MemoryContext 都从这块 shared memory 里分配。
```

更准确的模型是：

```text
操作系统 / libc malloc
        ↓
PostgreSQL MemoryContext 实现，例如 AllocSet
        ↓
palloc() 分配出来的小对象
```

某些 context 实现确实有“内存池”的味道。

例如常见的 `AllocSetContext` 会向底层申请较大的 block，然后在 block 里切出小 chunk 给 `palloc()`：

```text
MemoryContext
├── block
│   ├── chunk
│   ├── chunk
│   └── chunk
├── block
│   ├── chunk
│   └── chunk
└── block
```

但这个池通常是 backend 私有内存池，不是 shared memory。

PostgreSQL 的 shared memory 是另一套机制，常见于：

```text
shared buffers
lock table
proc array
WAL 相关共享状态
DSM 动态共享内存
```

这些地方通常会看到：

```text
ShmemInitStruct
ShmemAlloc
dsm_create
dsm_attach
LWLock
spinlock
```

而不是普通的 `palloc()` / `MemoryContext`。

所以可以这样区分：

```text
palloc / MemoryContext
  当前 backend 私有内存
  其他 backend 看不到
  主要用于 parse tree、plan、executor state、临时结构、缓存对象等

shared memory
  多个 backend 共享
  需要锁或原子操作保护
  用于 buffer pool、锁表、进程数组等全局共享状态
```

## 6. 常用 API

创建 context：

```c
AllocSetContextCreate(parent,
                      "ContextName",
                      ALLOCSET_DEFAULT_SIZES);
```

切换当前分配 context：

```c
MemoryContext oldcxt = MemoryContextSwitchTo(context);
...
MemoryContextSwitchTo(oldcxt);
```

清空 context，但保留 context 本身：

```c
MemoryContextReset(context);
```

删除 context，并释放其下所有内存：

```c
MemoryContextDelete(context);
```

改变父 context：

```c
MemoryContextSetParent(context, new_parent);
```

查看一块内存属于哪个 context：

```c
GetMemoryChunkContext(pointer);
```

打印 context 内存统计：

```c
MemoryContextStats(context);
```

## 7. plancache.c 里的例子

在 `src/backend/utils/cache/plancache.c` 中，`CreateCachedPlan()` 会为 `CachedPlanSource` 创建一个专门的 context：

```c
source_context = AllocSetContextCreate(CurrentMemoryContext,
                                       "CachedPlanSource",
                                       ALLOCSET_START_SMALL_SIZES);
```

然后切换到这个 context：

```c
oldcxt = MemoryContextSwitchTo(source_context);
```

接下来分配 `CachedPlanSource`：

```c
plansource = palloc0_object(CachedPlanSource);
```

以及复制 query string：

```c
plansource->query_string = pstrdup(query_string);
```

这些对象都会进入 `source_context`。

最后把 context 记录到 `plansource` 里：

```c
plansource->context = source_context;
```

这意味着 `CachedPlanSource` 和它的附属数据有了一个明确的生命周期边界。

当 cached plan source 被销毁时，`DropCachedPlan()` 可以直接：

```c
MemoryContextDelete(plansource->context);
```

这样就能释放 `CachedPlanSource` 及其子数据，不需要逐个字段手动 `pfree()`。

## 8. 读源码时的检查点

看到 `palloc()` 时，问：

```text
当前 CurrentMemoryContext 是谁？
```

看到 `MemoryContextSwitchTo()` 时，问：

```text
后续分配会进入哪个 context？
什么时候切回旧 context？
```

看到 `AllocSetContextCreate()` 时，问：

```text
这里新建了什么生命周期边界？
父 context 是谁？
```

看到 `MemoryContextSetParent()` 时，问：

```text
这个 context 为什么要换父节点？
是不是生命周期变长或变短了？
```

看到 `MemoryContextReset()` 时，问：

```text
context 还保留，但里面的数据为什么可以清空？
```

看到 `MemoryContextDelete()` 时，问：

```text
这个 context 以及它的子 context 是否都不再需要了？
```

## 9. 一句话总结

`MemoryContext` 是 PostgreSQL 用来表达和管理内存生命周期的树形结构。

它的重点是：

```text
让 palloc 出来的对象属于某个生命周期边界；
生命周期结束时整体 reset/delete；
减少泄漏风险；
简化错误路径清理；
通过父子树表达从属关系。
```

它有一定内存池实现细节，但通常管理的是 backend 私有内存，不是 PostgreSQL shared memory。
