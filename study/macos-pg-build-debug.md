# macOS 下编译 PostgreSQL 源码并开始调试

本文档说明如何在当前源码目录 `/Users/chenshuxun/Documents/postgresql` 下编译 PostgreSQL，并启动一个本地调试用数据库实例。

## 1. 进入源码目录

```bash
cd /Users/chenshuxun/Documents/postgresql
```

当前目录已经是 PostgreSQL 源码树，里面包含 `configure`、`meson.build`、`src/`、`contrib/` 等文件和目录，因此不需要重新 clone 源码。

## 2. 安装编译依赖

```bash
xcode-select --install

brew install meson ninja pkg-config openssl@3 readline zlib bison flex icu4c perl
```

如果后续配置时提示找不到 OpenSSL 或 ICU，可以先设置 `PKG_CONFIG_PATH`：

```bash
export PKG_CONFIG_PATH="$(brew --prefix openssl@3)/lib/pkgconfig:$(brew --prefix icu4c)/lib/pkgconfig:$PKG_CONFIG_PATH"
```

## 3. 配置 Debug 编译目录

推荐使用 Meson 构建。下面的命令会在当前源码目录下创建：

- `build-debug/`：编译目录
- `inst-debug/`：安装目录

```bash
cd /Users/chenshuxun/Documents/postgresql

meson setup build-debug \
  --buildtype=debug \
  -Dcassert=true \
  -Dssl=openssl \
  --prefix="$PWD/inst-debug"
```

参数说明：

- `--buildtype=debug`：生成带调试信息的二进制文件，方便 lldb 调试。
- `-Dcassert=true`：开启 PostgreSQL 内部断言。
- `-Dssl=openssl`：启用 OpenSSL 支持。
- `--prefix="$PWD/inst-debug"`：把安装结果放到当前源码目录下的 `inst-debug/`。

如果 `build-debug/` 已经存在，并且只是想重新配置：

```bash
meson setup build-debug --reconfigure \
  --buildtype=debug \
  -Dcassert=true \
  -Dssl=openssl \
  --prefix="$PWD/inst-debug"
```

如果想完全重新开始：

```bash
rm -rf build-debug inst-debug data-debug pg-debug.log
```

然后重新执行 `meson setup`。

## 4. 编译并安装

```bash
meson compile -C build-debug
meson install -C build-debug
```

安装完成后，PostgreSQL 可执行文件会位于：

```text
/Users/chenshuxun/Documents/postgresql/inst-debug/bin
```

例如：

```bash
./inst-debug/bin/postgres --version
./inst-debug/bin/psql --version
```

## 5. 初始化本地调试数据库

```bash
cd /Users/chenshuxun/Documents/postgresql

./inst-debug/bin/initdb -D ./data-debug
```

该命令会在当前源码目录下创建调试用数据目录：

```text
/Users/chenshuxun/Documents/postgresql/data-debug
```

## 6. 启动 PostgreSQL

建议使用非默认端口，避免和本机已有 PostgreSQL 实例冲突。这里使用 `55432`：

```bash
./inst-debug/bin/pg_ctl -D ./data-debug -l ./pg-debug.log -o "-p 55432" start
```

日志文件位于：

```text
/Users/chenshuxun/Documents/postgresql/pg-debug.log
```

连接数据库：

```bash
./inst-debug/bin/psql -p 55432 postgres
```

## 7. 使用 lldb 调试 PostgreSQL backend

PostgreSQL 是多进程模型。`postmaster` 负责监听和派生子进程，真正执行 SQL 的通常是每个连接对应的 backend 进程。

因此，最推荐的调试方式是先连接数据库，再 attach 到当前连接对应的 backend 进程。

在 `psql` 中执行：

```sql
select pg_backend_pid();
```

假设返回：

```text
12345
```

另开一个终端，执行：

```bash
lldb -p 12345
```

进入 lldb 后，可以设置常用断点：

```lldb
b exec_simple_query
b standard_ExecutorRun
b heap_insert
continue
```

然后回到 `psql` 执行 SQL：

```sql
create table t(id int);
insert into t values (1);
select * from t;
```

命中断点后，常用 lldb 命令：

```lldb
bt
frame variable
next
step
continue
```

## 8. 常用源码断点

```text
exec_simple_query        简单 SQL 查询入口
pg_parse_query           SQL 解析
pg_analyze_and_rewrite   语义分析和 rewrite
pg_plan_queries          生成执行计划
standard_ExecutorStart   执行器启动
standard_ExecutorRun     执行器运行
heap_insert              堆表插入
heap_update              堆表更新
heap_delete              堆表删除
XLogInsert               WAL 写入入口
```

初次调试建议从 `exec_simple_query` 开始，这是最容易观察 SQL 如何进入后端执行流程的位置。

## 9. 停止数据库

```bash
cd /Users/chenshuxun/Documents/postgresql

./inst-debug/bin/pg_ctl -D ./data-debug stop
```

## 10. VS Code 调试提示

Meson 会生成编译数据库文件：

```text
/Users/chenshuxun/Documents/postgresql/build-debug/compile_commands.json
```

如果使用 VS Code 或 clangd，可以让它们读取这个文件，以获得更准确的跳转、补全和诊断。

调试时仍然建议 attach 到 backend PID，而不是直接调试 `postmaster`，因为执行 SQL 的通常是连接对应的 backend 进程。

## 11. macOS 权限问题

如果 `lldb -p <pid>` 被 macOS 拒绝，可以打开：

```text
System Settings -> Privacy & Security -> Developer Tools
```

然后给正在使用的终端、iTerm、VS Code 或 Codex 开启权限。开启后重启对应应用，再重新 attach。

## 12. 最终目录结构

完成上述步骤后，当前源码目录下会多出这些调试相关目录和文件：

```text
build-debug/     编译目录
inst-debug/      安装目录
data-debug/      数据库数据目录
pg-debug.log     PostgreSQL 日志
```
