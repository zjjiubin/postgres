# Cached Plan 学习笔记

## DropCachedPlan 入口

入口函数：

```c
DropCachedPlan(CachedPlanSource *plansource)
```

源码位置：

```text
src/backend/utils/cache/plancache.c
```

当前关注点：`DropCachedPlan` 是销毁 cached plan source 的入口。

函数注释里说明得很关键：它实际销毁的是 `CachedPlanSource`，如果里面引用了 `CachedPlan`，会先 release 引用；真正的 `CachedPlan` 要等引用计数归零后才会被销毁。这样可以处理 `DropCachedPlan` 被调用时 plan 仍在使用中的情况。

关键动作：

1. 检查 `plansource->magic`，确认传入的是合法 `CachedPlanSource`。
2. 如果 `plansource` 已经被保存到全局 saved plan list，就从链表中删除。
3. 调用 `ReleaseGenericPlan(plansource)` 释放 generic cached plan 的引用。
4. 将 `plansource->magic` 置为 `0`，标记为不再有效。
5. 如果不是 one-shot cached plan，就删除 `plansource->context`，释放 `CachedPlanSource` 及其子数据。

后续调试建议断点：

```lldb
b DropCachedPlan
b ReleaseGenericPlan
b ReleaseCachedPlan
```

可以继续追的问题：

- 哪些调用路径会触发 `DropCachedPlan`？
- `CachedPlanSource` 和 `CachedPlan` 的生命周期分别由谁管理？
- saved plan list 中的 plan source 什么时候会被加入和移除？
- generic plan 的引用计数什么时候增加、什么时候减少？
- one-shot cached plan 为什么不能在这里直接释放 memory context？
