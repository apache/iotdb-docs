<!--

    Licensed to the Apache Software Foundation (ASF) under one or more
    contributor license agreements. See the NOTICE file distributed with
    this work for additional information regarding copyright ownership.
    The ASF licenses this file to you under the Apache License, Version 2.0
    (the "License"); you may not use this file except in compliance with
    the License. You may obtain a copy of the License at

        http://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing, software
    distributed under the License is distributed on an "AS IS" BASIS,
    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
    See the License for the specific language governing permissions and
    limitations under the License.

-->

# WAL 导入

## 1. 概述

WAL 导入工具 `import-wal.sh`（Windows 下为 `import-wal.bat`）位于发行包的 `tools` 目录下，自 V2.0.13 起支持。该工具可在 IoTDB 服务恢复后，将 WAL 文件或目录中的可恢复操作重新导入目标 IoTDB。对于表模型，WAL 可恢复单行、多行和 Tablet 写入，以及 MemTable 快照中尚未刷盘的数据。表模型执行删除时，工具会查询目标表结构并尝试将删除操作转换为 SQL，因此需预先准备目标数据库和数据表。

由 ElasticStrategy 或 RoundRobinStrategy 写入的 WAL 暂不支持回放，回放可能失败。

该工具适用于以下场景：

- **WAL 回放失败**：DataNode 因 WAL 回放错误、文件损坏或启动受阻而无法正常启动。可先移出问题 WAL，待服务恢复后导入其中尚未刷盘的数据。
- **磁盘空间不足**：临时移出 WAL 释放磁盘空间并恢复服务，待服务恢复后再导入其中尚未刷盘的数据。
- **恢复结果验证**：需要验证 WAL 恢复结果时，可先将其导入隔离实例，确认结果后再导入生产目标。

## 2. 详细说明

### 2.1 参数说明

| 参数缩写 | 参数全称 | 参数说明 | 是否必填 | 默认值 |
|---|---|---|---|---|
| `-f` | `--file` | 单个 `.wal` 文件或 WAL 根目录。指定目录时会递归查找 WAL 文件，并按 WAL 文件的直接父目录分组。 | 是 | - |
| `-db` | `--database` | 表模型的目标数据库。未指定时，工具会根据每个 WAL 文件的直接父目录名称分别推断数据库。无法推断时必须指定。显式指定后，该数据库应用于所有导入目录。 | 否 | - |
| - | `--skip_db_confirmation` | 自动接受根据 WAL 父目录名称推断出的数据库，不会为无法推断数据库的目录生成名称。 | 否 | `false` |
| `-h` | `--host` | 目标 IoTDB 主机地址。 | 否 | `127.0.0.1` |
| `-p` | `--port` | 目标 RPC 端口，范围为 1 到 65535。 | 否 | `6667` |
| `-u` | `--username` | 目标 IoTDB 用户名。 | 否 | `root` |
| `-pw` | `--password` | 目标 IoTDB 密码。未指定时会通过终端隐藏输入；无交互终端时必须显式提供。 | 否 | - |
| `-tn` | `--thread_num` | 并行回放线程数，必须为正整数。不同 WAL 目录可并行处理，实际线程数为 min(thread_num, WAL 目录数)；每个线程使用独立 Session。 | 否 | `1` |
| `-os` | `--on_success` | 整批 WAL 无错误完成后的源文件处理方式。`none` 保留源文件；`delete` 仅删除所有数据操作均已完整回放，且无跳过操作和损坏内容的 WAL。 | 否 | `none` |
| - | `--on_delete` | 树模型和表模型的删除策略：`ask` 请求确认，`execute` 执行，`skip` 跳过，`terminate` 终止。`ask` 模式下可输入 e/s/a/l/q，其中 a 或 l 会记住当前模型后续删除操作的选择。 | 否 | `ask` |
| - | `--on_object` | ObjectNode 条目处理策略：`ask` 请求确认，`skip` 跳过，`terminate` 终止；不支持 `execute`。 | 否 | `ask` |
| - | `--on_unsupported` | 不支持的操作处理策略，包括无法转换的表模型删除：`ask` 请求确认，`skip` 跳过，`terminate` 终止。 | 否 | `ask` |
| - | `--on_corrupted` | WAL 文件损坏处理策略。`ask` 模式下可跳过当前文件、跳过本次导入中的所有损坏文件或终止；`skip` 会自动跳过当前损坏文件的剩余内容；`terminate` 会终止导入。 | 否 | `ask` |

策略值不区分大小写。`ask` 仅在遇到相应条目时请求交互；无交互终端、空输入或无效输入会终止导入。显式策略优先于交互中记住的“全部”选择。无交互运行时需显式提供密码，并为可能遇到的策略类别设置非交互策略。

未指定 `-db` 时，工具会询问是否使用推断出的数据库：输入 y 确认当前目录，输入 a 接受本次导入中后续目录各自推断出的数据库。使用 `--skip_db_confirmation` 可跳过确认。

### 2.2 运行命令

```bash
# Linux：显式指定目标数据库
tools/import-wal.sh -f <wal-file-or-directory> -db <database> \
  [-h <host>] [-p <port>] [-u <username>] [-pw <password>] \
  [-tn <thread-num>] [-os <none|delete>] \
  [--on_delete <ask|execute|skip|terminate>] \
  [--on_object <ask|skip|terminate>] \
  [--on_unsupported <ask|skip|terminate>] \
  [--on_corrupted <ask|skip|terminate>]

# Windows：显式指定目标数据库
tools\windows\import-wal.bat -f <wal-file-or-directory> -db <database> ^
  [-h <host>] [-p <port>] [-u <username>] [-pw <password>] ^
  [-tn <thread-num>] [-os <none|delete>] ^
  [--on_delete <ask|execute|skip|terminate>] ^
  [--on_object <ask|skip|terminate>] ^
  [--on_unsupported <ask|skip|terminate>] ^
  [--on_corrupted <ask|skip|terminate>]

# 自动接受根据 WAL 父目录名称推断出的数据库
tools/import-wal.sh -f <wal-directory> --skip_db_confirmation
```

### 2.3 数据回放说明

- 指定目录时，工具会递归查找其中的 WAL 文件。同一目录里的文件按记录顺序依次处理；不同目录可并行处理，线程数由 `-tn` 控制。
- 工具会将 WAL 中支持的写入和未落盘数据恢复到目标表。目标数据库和表需预先创建，表列和 TAG 定义需与 WAL 数据匹配。
- 仅当 `--on_delete` 策略允许时才会执行删除操作。工具会根据目标表结构生成对应的删除语句；无法转换时，由 `--on_unsupported` 策略决定跳过或终止。
- 选择跳过时，普通操作仅跳过当前操作，损坏 WAL 则跳过该文件剩余内容；两种情况都会继续处理后续内容。工具会统计跳过操作，并单独汇总损坏文件。已恢复的数据不会回滚；包含跳过操作或损坏内容的 WAL 会保留。
- 导入过程中发生错误或主动终止时，已写入目标实例的数据不会自动回滚，工具也不会执行成功后的源 WAL 清理。导入完成后建议按数据库、表、时间范围、TAG 和业务统计核对数据。

### 2.4 运行示例

以下示例使用独立表模型测试数据库和数据表生成的 WAL 副本。目标数据库和表已预先创建；导入前已删除测试行并确认查询结果为空，源 WAL 保留。示例假设已将隔离 WAL 副本放置在 `/data/wal-import-validation`。将密码占位符替换为实际密码：

```bash
tools/import-wal.sh -f /data/wal-import-validation/table/codex_wal_import_tbl-34/_0-0-1.wal \
  -db codex_wal_import_tbl -h 127.0.0.1 -p 6667 -u root -pw <password> \
  -tn 1 -os none --on_delete skip --on_object skip \
  --on_unsupported skip --on_corrupted skip
```

工具实际输出：

```text
Progress: 1/1 WAL files completed, 143/143 bytes (100.0%), elapsed 0.2 s, rate 0.0 MB/s.
Replayed 1 operations from 1 WAL files; skipped 1 entries.
Import duration: 0.2 s; total size: 143 bytes; average rate: 0.0 MB/s.
```

导入后执行查询：

```sql
select * from codex_wal_import_tbl.wal_import_demo where time=1794500000000
```

查询结果：

```text
+-----------------------------+-----+-----------+
| time| site|temperature|
+-----------------------------+-----+-----------+
|2026-11-13T00:13:20.000+08:00|north| 36.5|
+-----------------------------+-----+-----------+
Total line number = 1
```

输出中的 `skipped 1 entries` 表示仍有一条 WAL 条目被跳过，不能仅凭导入成功或进度达到 100% 判断所有条目均已恢复。
