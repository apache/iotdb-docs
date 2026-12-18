<!--

    Licensed to the Apache Software Foundation (ASF) under one
    or more contributor license agreements.  See the NOTICE file
    distributed with this work for additional information
    regarding copyright ownership.  The ASF licenses this file
    to you under the Apache License, Version 2.0 (the
    "License"); you may not use this file except in compliance
    with the License.  You may obtain a copy of the License at

        http://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing,
    software distributed under the License is distributed on an
    "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
    KIND, either express or implied.  See the License for the
    specific language governing permissions and limitations
    under the License.

-->
# 运维语句

## 1.  状态查看

### 1.1 查看连接的模型

**含义**：返回当前连接的 sql_dialect 是树模型/表模型。

#### 语法：

```SQL
showCurrentSqlDialectStatement
    : SHOW CURRENT_SQL_DIALECT
    ;
```

#### 示例：

```SQL
IoTDB> SHOW CURRENT_SQL_DIALECT
```

执行结果如下：

```SQL
+-----------------+
|CurrentSqlDialect|
+-----------------+
|             TREE|
+-----------------+
```

### 1.2 查看集群版本

**含义**：返回当前集群的版本。

#### 语法：

```SQL
showVersionStatement
    : SHOW VERSION
    ;
```

#### 示例：

```SQL
IoTDB> SHOW VERSION
```

执行结果如下：

```SQL
+-------+---------+
|Version|BuildInfo|
+-------+---------+
|2.0.1.2|  1ca4008|
+-------+---------+
```

### 1.3 查看集群关键参数

**含义**：返回当前集群的关键参数。

#### 语法：

```SQL
showVariablesStatement
    : SHOW VARIABLES
    ;
```

关键参数如下：

1. **ClusterName**：当前集群的名称。
2. **DataReplicationFactor**：数据副本的数量，表示每个数据分区（DataRegion）的副本数。
3. **SchemaReplicationFactor**：元数据副本的数量，表示每个元数据分区（SchemaRegion）的副本数。
4. **DataRegionConsensusProtocolClass**：数据分区（DataRegion）使用的共识协议类。
5. **SchemaRegionConsensusProtocolClass**：元数据分区（SchemaRegion）使用的共识协议类。
6. **ConfigNodeConsensusProtocolClass**：配置节点（ConfigNode）使用的共识协议类。
7. **TimePartitionOrigin**：数据库时间分区的起始时间戳。
8. **TimePartitionInterval**：数据库的时间分区间隔（单位：毫秒）。
9. **ReadConsistencyLevel**：读取操作的一致性级别。
10. **SchemaRegionPerDataNode**：数据节点（DataNode）上的元数据分区（SchemaRegion）数量。
11. **DataRegionPerDataNode**：数据节点（DataNode）上的数据分区（DataRegion）数量。
12. **SeriesSlotNum**：数据分区（DataRegion）的序列槽（SeriesSlot）数量。
13. **SeriesSlotExecutorClass**：序列槽的实现类。
14. **DiskSpaceWarningThreshold**：磁盘空间告警阈值（单位：百分比）。
15. **TimestampPrecision**：时间戳精度。

#### 示例：

```SQL
IoTDB> SHOW VARIABLES
```

执行结果如下：

```SQL
+----------------------------------+-----------------------------------------------------------------+
|                          Variable|                                                            Value|
+----------------------------------+-----------------------------------------------------------------+
|                       ClusterName|                                                   defaultCluster|
|             DataReplicationFactor|                                                                1|
|           SchemaReplicationFactor|                                                                1|
|  DataRegionConsensusProtocolClass|                      org.apache.iotdb.consensus.iot.IoTConsensus|
|SchemaRegionConsensusProtocolClass|                  org.apache.iotdb.consensus.ratis.RatisConsensus|
|  ConfigNodeConsensusProtocolClass|                  org.apache.iotdb.consensus.ratis.RatisConsensus|
|               TimePartitionOrigin|                                                                0|
|             TimePartitionInterval|                                                        604800000|
|              ReadConsistencyLevel|                                                           strong|
|           SchemaRegionPerDataNode|                                                                1|
|             DataRegionPerDataNode|                                                                0|
|                     SeriesSlotNum|                                                             1000|
|           SeriesSlotExecutorClass|org.apache.iotdb.commons.partition.executor.hash.BKDRHashExecutor|
|         DiskSpaceWarningThreshold|                                                             0.05|
|                TimestampPrecision|                                                               ms|
+----------------------------------+-----------------------------------------------------------------+
```

### 1.4 查看数据库当前时间

#### 语法：

**含义**：返回数据库当前时间。

```SQL
showCurrentTimestampStatement
    : SHOW CURRENT_TIMESTAMP
    ;
```

#### 示例：

```SQL
IoTDB> SHOW CURRENT_TIMESTAMP
```

执行结果如下：

```SQL
+-----------------------------+
|             CurrentTimestamp|
+-----------------------------+
|2025-02-17T11:11:52.987+08:00|
+-----------------------------+
```

### 1.5 查看正在执行的查询信息

**含义**：用于显示所有正在执行的查询信息。

#### 语法：

```SQL
showQueriesStatement
    : SHOW (QUERIES | QUERY PROCESSLIST)
        (WHERE where=booleanExpression)?
        (ORDER BY sortItem (',' sortItem)*)?
        limitOffsetClause
    ;
```

**参数解释**：

1. **WHERE** 子句：需保证过滤的目标列是结果集中存在的列
2. **ORDER BY** 子句：需保证`sortKey`是结果集中存在的列
3. **limitOffsetClause**：
   - **含义**：用于限制结果集的返回数量。
   - **格式**：`LIMIT <offset>, <row_count>`， `<offset>` 是偏移量，`<row_count>` 是返回的行数。
4. **QUERIES** 表中的列：
   - **time**：查询开始的时间戳，时间戳精度与系统精度一致
   - **queryid**：查询语句的 ID
   - **datanodeid**：发起查询语句的 DataNode 的ID
   - **elapsedtime**：查询的执行耗时，单位是秒
   - **statement**：查询的 SQL 语句
   - **WaitTimeInServer**：客户端请求在 server 等待结果返回的累计耗时，单位 s（V2.0.10 起支持）
   - **ClientIp**：发起查询的客户端 ip（V2.0.10 起支持）
   - **Timeout**：该查询的超时时间，单位 ms（V2.0.10 起支持）


#### 示例：

```SQL
IoTDB> SHOW QUERIES WHERE elapsedtime > 0.003
```

执行结果如下：

```SQL
+-----------------------------+-----------------------+----------+-----------+--------------------------------------+----------------+---------+-------+
|                         Time|                QueryId|DataNodeId|ElapsedTime|                             Statement|WaitTimeInServer| ClientIp|Timeout|
+-----------------------------+-----------------------+----------+-----------+--------------------------------------+----------------+---------+-------+
|2026-06-01T11:13:39.057+08:00|20260601_031339_00003_1|         1|      0.074|SHOW QUERIES WHERE elapsedtime > 0.003|       0.0736961|127.0.0.1|  60000|
+-----------------------------+-----------------------+----------+-----------+--------------------------------------+----------------+---------+-------+
```


### 1.6 查看分区信息

**含义**：返回当前集群的分区信息。

#### 语法：

```SQL
showRegionsStatement
    : SHOW REGIONS
    ;
```

#### 示例：

```SQL
IoTDB> SHOW REGIONS
```

执行结果如下：

```SQL
+--------+------------+-------+-------------+-------------+-----------+----------+----------+-------+---------------+------+-----------------------+----------+
|RegionId|        Type| Status|     Database|SeriesSlotNum|TimeSlotNum|DataNodeId|RpcAddress|RpcPort|InternalAddress|  Role|             CreateTime|TsFileSize|
+--------+------------+-------+-------------+-------------+-----------+----------+----------+-------+---------------+------+-----------------------+----------+
|       9|SchemaRegion|Running|root.__system|           21|          0|         1|   0.0.0.0|   6667|      127.0.0.1|Leader|2025-08-01T17:37:01.555|          |
|      10|  DataRegion|Running|root.__system|           21|         21|         1|   0.0.0.0|   6667|      127.0.0.1|Leader|2025-08-01T17:37:01.556|   8.27 KB|
|      65|SchemaRegion|Running|      root.ln|            1|          0|         1|   0.0.0.0|   6667|      127.0.0.1|Leader|2025-08-25T14:46:50.113|          |
|      66|  DataRegion|Running|      root.ln|            1|          1|         1|   0.0.0.0|   6667|      127.0.0.1|Leader|2025-08-25T14:46:50.425|     524 B|
+--------+------------+-------+-------------+-------------+-----------+----------+----------+-------+---------------+------+-----------------------+----------+
```

### 1.7 查看可用节点

**含义**：返回当前集群所有可用的 DataNode 的 RPC 地址和端口。注意：这里对于“可用”的定义为：处于非 REMOVING 状态的 DN 节点。

> V2.0.8 起支持该功能

#### 语法：

```SQL
showAvailableUrlsStatement
    : SHOW AVAILABLE URLS
    ;
```

#### 示例：

```SQL
IoTDB> SHOW AVAILABLE URLS
```

执行结果如下：

```SQL
+----------+-------+
|RpcAddress|RpcPort|
+----------+-------+
|   0.0.0.0|   6667|
+----------+-------+
```

### 1.8 查看服务信息

**含义**：返回当前集群所有正常工作（RUNNING 或 READ-ONLY） DN 上的服务信息（MQTT 服务、REST 服务）。

> V2.0.8 起支持该功能

#### 语法：

```SQL
showServicesStatement
    : SHOW SERVICES <ON dataNodeId>
    ;
```

#### 示例：

```SQL
IoTDB> SHOW SERVICES
IoTDB> SHOW SERVICES ON 1
```

执行结果如下：

```SQL
+------------+-----------+-------+
|service_name|datanode_id|  state|
+------------+-----------+-------+
|        MQTT|          1|STOPPED|
|        REST|          1|RUNNING|
+------------+-----------+-------+
```

### 1.9 查看磁盘空间占用情况

含义：返回指定  pattern 的磁盘空间占用情况，包括 ChunkGroup 的大小和 Metadata 大小。

注意：统计基于 TsFile 中数据的真实大小，因此不会考虑 mods 删除的情况。

> V2.0.10 起支持该功能

#### 语法：

```SQL
showDiskUsageStatement
    : SHOW DISK_USAGE FROM pathPattern
    whereClause?
    orderByClause?
    rowPaginationClause?
    ;
pathPattern
    : ROOT (DOT nodeName)*
    ;
```

说明：Pattern 用于匹配设备，需要使用 root 作为开头，路径的中间节点支持 * 或 **。

#### 结果集

| 列名          | 列类型 | 含义               |
| --------------- | -------- | -------------------- |
| Database      | string | Database 名        |
| DataNodeId    | int32  | DataNode 节点 id   |
| RegionId      | int32  | Region id          |
| TimePartition | int64  | 时间分区 id        |
| SizeInBytes   | int64  | 占用磁盘空间(byte) |

#### 示例：

```SQL
SHOW DISK_USAGE FROM root.ln.**；
```

执行结果如下：

```Bash
+--------+----------+--------+-------------+-----------+
|Database|DataNodeId|RegionId|TimePartition|SizeInBytes|
+--------+----------+--------+-------------+-----------+
| root.ln|         1|      13|         2932|        203|
+--------+----------+--------+-------------+-----------+
```


### 1.10 查看集群节点状态

**含义**：返回集群中各节点（ConfigNode / DataNode）的节点 ID、类型、状态。当集群中存在处于只读状态的 DataNode 时，结果中会额外出现 StatusReason 列，用来说明该节点只读的原因。

> V2.0.13 起，状态列支持 Stopped，结果中可返回只读原因。

#### 语法：

```SQL
showClusterStatement
    : SHOW CLUSTER
    ;

showClusterDetailsStatement
    : SHOW CLUSTER DETAILS
    ;

showDataNodesStatement
    : SHOW DATANODES
    ;

showConfigNodesStatement
    : SHOW CONFIGNODES
    ;
```

#### 状态说明：

| 状态 | 含义 | 典型场景 |
| ---------------- | -------- | ------------------ |
| Running | 节点正常运行 | 节点已加入集群并正常提供服务 |
| Unknown | 节点失联 | 节点宕机、断网、掉电，或启动后始终未能接入集群 |
| Removing | 节点正在被移除 | 已执行移除节点的操作，流程尚未结束 |
| ReadOnly | 节点只读（仅 DataNode） | 磁盘空间不足、管理员手动设置、发生不可恢复错误、节点正在停止 |
| Stopped | 节点被主动停止 | 计划内停机，如版本升级、日常维护、缩容 |

#### 只读原因说明（StatusReason 列）：

| 原因 | 含义 | 出现场景 |
| ---------------- | -------- | ------------------ |
| DiskFull | 磁盘空间不足 | 数据目录所在磁盘可用空间低于阈值（默认 5%） |
| Manual | 管理员手动设置只读 | 执行了 SET SYSTEM TO READONLY |
| Stopping | 节点正在停止 | 节点停止过程中拒绝新写入，属正常保护行为 |
| UnrecoverableError, &lt;发生时间&gt;, &lt;异常信息&gt; | 不可恢复错误 | 节点内部发生无法自动恢复的错误，如写入磁盘失败 |

#### 结果说明：

- StatusReason 列追加在查询结果的最后一列；只有 SHOW CLUSTER、SHOW CLUSTER DETAILS、SHOW DATANODES 可能返回该列，SHOW CONFIGNODES 不返回；
- 本次查询结果中只要有任意一个节点带有只读原因，所有节点行都会显示 StatusReason 列；没有原因的节点，该列显示为 null；
- 本次查询结果中所有节点都没有原因（例如全部为 Running）时，不显示该列，结果与旧版本完全一致；
- 原因内容最长 256 字符，超出部分截断并以 `...` 结尾。

#### 示例：

示例 1：所有节点正常（无 StatusReason 列）

```SQL
IoTDB> SHOW CLUSTER
```

执行结果如下：

```SQL
+------+----------+-------+---------------+------------+---------------+---------+
|NodeID|  NodeType| Status|InternalAddress|InternalPort|        Version|BuildInfo|
+------+----------+-------+---------------+------------+---------------+---------+
|     0|ConfigNode|Running|      127.0.0.1|       10710|         2.0.13|  xxxxxxx|
|     1|  DataNode|Running|      127.0.0.1|       10730|         2.0.13|  xxxxxxx|
+------+----------+-------+---------------+------------+---------------+---------+
```

示例 2：手动设置只读（Manual）

```SQL
IoTDB> SET SYSTEM TO READONLY
IoTDB> SHOW CLUSTER
```

执行结果如下：

```SQL
+------+----------+--------+---------------+------------+---------------+---------+------------+
|NodeID|  NodeType|  Status|InternalAddress|InternalPort|        Version|BuildInfo|StatusReason|
+------+----------+--------+---------------+------------+---------------+---------+------------+
|     0|ConfigNode| Running|      127.0.0.1|       10710|         2.0.13|  xxxxxxx|        null|
|     1|  DataNode|ReadOnly|      127.0.0.1|       10730|         2.0.13|  xxxxxxx|      Manual|
+------+----------+--------+---------------+------------+---------------+---------+------------+
```

示例 3：磁盘不足导致只读（DiskFull）

```SQL
IoTDB> SHOW DATANODES
```

执行结果如下：

```SQL
+------+--------+----------+-------+-------------+---------------+------------+
|NodeID|  Status|RpcAddress|RpcPort|DataRegionNum|SchemaRegionNum|StatusReason|
+------+--------+----------+-------+-------------+---------------+------------+
|     1|ReadOnly| 127.0.0.1|   6667|            1|              1|    DiskFull|
+------+--------+----------+-------+-------------+---------------+------------+
```

#### 注意事项：

- 节点重新启动后状态恢复为 Running，只读原因清空；
- 状态为 Stopped 或 Unknown 的节点均不对外提供服务；
- 执行 SET SYSTEM TO RUNNING 可解除任意原因的只读（包括 UnrecoverableError）。

## 2. 状态设置

### 2.1 设置连接的模型

**含义**：将当前连接的 sql_dialect 置为树模型/表模型，在树模型和表模型中均可使用该命令。

#### 语法：

```SQL
SET SQL_DIALECT EQ (TABLE | TREE)
```

#### 示例：

```SQL
IoTDB> SET SQL_DIALECT=TREE
IoTDB> SHOW CURRENT_SQL_DIALECT
```

执行结果如下：

```SQL
+-----------------+
|CurrentSqlDialect|
+-----------------+
|            TREE|
+-----------------+
```

### 2.2 更新配置项

**含义**：用于更新配置项，执行完成后会进行配置项的热加载，对于支持热修改的配置项会立即生效。

#### 语法：

```SQL
setConfigurationStatement
    : SET CONFIGURATION propertyAssignments (ON INTEGER_VALUE)?
    ;

propertyAssignments
    : property (',' property)*
    ;

property
    : identifier EQ propertyValue
    ;

propertyValue
    : DEFAULT
    | expression
    ;
```

**参数解释**：

1. **propertyAssignments**
   - **含义**：更新的配置列表，由多个 `property` 组成。
   - 可以更新多个配置列表，用逗号分隔。
   - **取值**：
      - `DEFAULT`：将配置项恢复为默认值。
      - `expression`：具体的值，必须是一个字符串。
2. **ON INTEGER_VALUE**
   - **含义**：指定要更新配置的节点 ID。
   - **可选性**：可选。如果不指定或指定的值低于 0，则更新所有 ConfigNode 和 DataNode 的配置。

#### 示例：

```SQL
IoTDB> SET CONFIGURATION 'disk_space_warning_threshold'='0.05' ON 1;
```

### 2.3 读取手动修改的配置文件

**含义**：用于读取手动修改过的配置文件，并对配置项进行热加载，对于支持热修改的配置项会立即生效。

#### 语法：

```SQL
loadConfigurationStatement
    : LOAD CONFIGURATION localOrClusterMode?
    ;

localOrClusterMode
    : (ON (LOCAL | CLUSTER))
    ;
```

**参数解释**：

1. **localOrClusterMode**
   - **含义**：指定配置热加载的范围。
   - **可选性**：可选。默认值为 `CLUSTER`。
   - **取值**：
      - `LOCAL`：只对客户端直连的 DataNode 进行配置热加载。
      - `CLUSTER`：对集群中所有 DataNode 进行配置热加载。

#### 示例：

```SQL
IoTDB> LOAD CONFIGURATION ON LOCAL;
```

### 2.4 设置系统的状态

**含义**：用于设置系统的状态。

#### 语法：

```SQL
setSystemStatusStatement
    : SET SYSTEM TO (READONLY | RUNNING) localOrClusterMode?
    ;

localOrClusterMode
    : (ON (LOCAL | CLUSTER))
    ;
```

**参数解释**：

1. **RUNNING | READONLY**
   - **含义**：指定系统的新状态。
   - **取值**：
      - `RUNNING`：将系统设置为运行状态，允许读写操作。
      - `READONLY`：将系统设置为只读状态，只允许读取操作，禁止写入操作。
2. **localOrClusterMode**
   - **含义**：指定状态变更的范围。
   - **可选性**：可选。默认值为 `CLUSTER`。
   - **取值**：
      - `LOCAL`：仅对客户端直连的 DataNode 生效。
      - `CLUSTER`：对集群中所有 DataNode 生效。

#### 示例：

```SQL
IoTDB> SET SYSTEM TO READONLY ON CLUSTER;
```


## 3. 数据管理

### 3.1 刷写内存表中的数据到磁盘

**含义**：将内存表中的数据刷写到磁盘上。

#### 语法：

```SQL
flushStatement
    : FLUSH identifier? (',' identifier)* booleanValue? localOrClusterMode?
    ;

booleanValue
    : TRUE | FALSE
    ;

localOrClusterMode
    : (ON (LOCAL | CLUSTER))
    ;
```

**参数解释**：

1.  **identifier**
    - **含义**：指定要刷写的路径名称。
    - **可选性**：可选。如果不指定，则默认刷写所有路径。
    - **多个路径**：可以指定多个路径名称，用逗号分隔。例如：`FLUSH root.ln, root.lnm`。
2. **booleanValue**
   - **含义**：指定刷写的内容。
   - **可选性**：可选。如果不指定，则默认刷写顺序和乱序空间的内存。
   - **取值**：
      - `TRUE`：只刷写顺序空间的内存表。
      - `FALSE`：只刷写乱序空间的MemTable。
3. **localOrClusterMode**
   - **含义**：指定刷写的范围。
   - **可选性**：可选。默认值为 `CLUSTER`。
   - **取值**：
      - `ON LOCAL`：只刷写客户端直连的 DataNode 上的内存表。
      - `ON CLUSTER`：刷写集群中所有 DataNode 上的内存表。

#### 示例：

```SQL
IoTDB> FLUSH root.ln TRUE ON LOCAL;
```

## 4. 数据修复

### 4.1 启动后台扫描并修复 tsfile 任务

**含义**：启动一个后台任务，开始扫描并修复 tsfile，能够修复数据文件内的时间戳乱序类异常。

#### 语法：

```SQL
startRepairDataStatement
    : START REPAIR DATA localOrClusterMode?
    ;

localOrClusterMode
    : (ON (LOCAL | CLUSTER))
    ;
```

**参数解释**：

1. **localOrClusterMode**
   - **含义**：指定数据修复的范围。
   - **可选性**：可选。默认值为 `CLUSTER`。
   - **取值**：
      - `ON LOCAL`：仅对客户端直连的 DataNode 执行。
      - `ON CLUSTER`：对集群中所有 DataNode 执行。

#### 示例：

```SQL
IoTDB> START REPAIR DATA ON CLUSTER;
```

### 4.2 暂停后台修复 tsfile 任务

**含义**：暂停后台的修复任务，暂停中的任务可通过再次执行 start repair data 命令恢复。

#### 语法：

```SQL
stopRepairDataStatement
    : STOP REPAIR DATA localOrClusterMode?
    ;

localOrClusterMode
    : (ON (LOCAL | CLUSTER))
    ;
```

**参数解释**：

1. **localOrClusterMode**
   - **含义**：指定数据修复的范围。
   - **可选性**：可选。默认值为 `CLUSTER`。
   - **取值**：
      - `ON LOCAL`：仅对客户端直连的 DataNode 执行。
      - `ON CLUSTER`：对集群中所有 DataNode 执行。

#### 示例：

```SQL
IoTDB> STOP REPAIR DATA ON CLUSTER;
```

## 5. 副本修复

> 该功能从 V2.0.11 起支持传入 regionId list ，一次处理多个 region。

### 5.1 手动扩容

**含义**：将指定 Region 扩容到指定 DataNode 上。

#### 语法：

```SQL
extendRegionStatement
    : EXTEND REGION <region_id>(, <region_id>)* TO <data_node_id>
    ;
```

#### 示例：

```SQL
IoTDB> EXTEND REGION 1,2,3 TO 3;
```

### 5.2 手动缩容

**含义**：从指定 DataNode 上移除指定 Region。

> 注意：手动缩容至多将副本数缩减至 1 ，不能缩减至 0 。

#### 语法：

```SQL
removeRegionStatement
    : REMOVE REGION <region_id>(, <region_id>)* FROM <data_node_id>
    ;
```

#### 示例：

```SQL
IoTDB> REMOVE REGION 1,2,3 FROM 2;
```

## 6. 终止查询

### 6.1 主动终止查询

**含义**：使用该命令主动地终止查询。

#### 语法：

```SQL
killQueryStatement
    : KILL (QUERY queryId=string | ALL QUERIES)
    ;
```

**参数解释**：

1. **QUERY queryId=string**
   - **含义**：指定要终止的查询的 ID。 `<queryId>` 是正在执行的查询的唯一标识符。
   - **获取查询 ID**：可以通过 `SHOW QUERIES` 命令获取所有正在执行的查询及其 ID。
2. **ALL QUERIES**
   - **含义**：终止所有正在执行的查询。

#### 示例：

通过指定 `queryId` 可以中止指定的查询，为了获取正在执行的查询 id，用户可以使用 show queries 命令，该命令将显示所有正在执行的查询列表。

```SQL
IoTDB> KILL QUERY 20250108_101015_00000_1; -- 终止指定query
IoTDB> KILL ALL QUERIES; -- 终止所有query
```


## 7. 调试查询

### 7.1 DEBUG SQL


**​含义：​**在 SQL 查询语句开头添加 debug 关键字，执行时将输出 debug 日志，包括涉及到的底层文件 scan 信息。

> V2.0.10 起支持该功能

#### 语法：

```SQL
debugSQLStatement
    : DEBUG ? query
    ;
```

**说明：**

* 日志输出目录为： `logs/log_datanode_query_debug.log`

#### 示例：

1. 执行以下 SQL 进行 DEBUG 查询

```SQL
debug select * from root.ln.**;
```

2. 观察`log_datanode_query_debug.log` 的日志内容，查看查询涉及到的文件 scan 信息。

```Bash
2026-03-24 10:06:18,755 [Query-Worker-Thread-3$20260324_020618_00052_1.1.0.0] INFO  o.a.i.d.s.b.TimeSeriesMetadataCache:159 - Cache miss: root.ln.wf01.wt01.temperature in file: /home/iotdb/apache-iotdb/data/datanode/data/sequence/root.ln/13/2932/1773824951611-1-0-0.tsfile
2026-03-24 10:06:18,757 [Query-Worker-Thread-3$20260324_020618_00052_1.1.0.0] INFO  o.a.i.d.s.b.TimeSeriesMetadataCache:160 - Device: root.ln.wf01.wt01, all sensors: [temperature]
2026-03-24 10:06:18,758 [Query-Worker-Thread-3$20260324_020618_00052_1.1.0.0] INFO  o.a.i.d.s.b.BloomFilterCache:110 - get bloomFilter from cache where filePath is: /home/iotdb/apache-iotdb/data/datanode/data/sequence/root.ln/13/2932/1773824951611-1-0-0.tsfile
2026-03-24 10:06:18,759 [Query-Worker-Thread-3$20260324_020618_00052_1.1.0.0] INFO  o.a.i.d.s.b.TimeSeriesMetadataCache:227 - Get timeseries: root.ln.wf01.wt01.temperature  metadata in file: /home/iotdb/apache-iotdb/data/datanode/data/sequence/root.ln/13/2932/1773824951611-1-0-0.tsfile  from cache: TimeseriesMetadata{timeSeriesMetadataType=0, chunkMetaDataListDataSize=8, measurementId='temperature', dataType=DOUBLE, statistics=startTime: 1773824951259 endTime: 1773824951259 count: 1 [minValue:12.9,maxValue:12.9,firstValue:12.9,lastValue:12.9,sumValue:12.9], modified=false, isSeq=true, chunkMetadataList=[measurementId: temperature, datatype: DOUBLE, version: 0, Statistics: startTime: 1773824951259 endTime: 1773824951259 count: 1 [minValue:12.9,maxValue:12.9,firstValue:12.9,lastValue:12.9,sumValue:12.9], deleteIntervalList: null]}.
2026-03-24 10:06:18,759 [Query-Worker-Thread-3$20260324_020618_00052_1.1.0.0] INFO  o.a.i.d.s.d.r.r.c.m.DiskChunkMetadataLoader:97 - Modifications size is 0 for file Path: /home/iotdb/apache-iotdb/data/datanode/data/sequence/root.ln/13/2932/1773824951611-1-0-0.tsfile
2026-03-24 10:06:18,759 [Query-Worker-Thread-3$20260324_020618_00052_1.1.0.0] INFO  o.a.i.d.s.d.r.r.c.m.DiskChunkMetadataLoader:109 - After modification Chunk meta data list is:
2026-03-24 10:06:18,759 [Query-Worker-Thread-3$20260324_020618_00052_1.1.0.0] INFO  o.a.i.d.s.d.r.r.c.m.DiskChunkMetadataLoader:110 - measurementId: temperature, datatype: DOUBLE, version: 0, Statistics: startTime: 1773824951259 endTime: 1773824951259 count: 1 [minValue:12.9,maxValue:12.9,firstValue:12.9,lastValue:12.9,sumValue:12.9], deleteIntervalList: null
2026-03-24 10:06:18,760 [Query-Worker-Thread-3$20260324_020618_00052_1.1.0.0] INFO  o.a.i.d.s.b.ChunkCache:167 - get chunk from cache whose key is: ChunkCacheKey{filePath='/home/iotdb/apache-iotdb/data/datanode/data/sequence/root.ln/13/2932/1773824951611-1-0-0.tsfile', regionId=13, timePartitionId=2932, tsFileVersion=1, compactionVersion=0, offsetOfChunkHeader=27}
2026-03-24 10:06:18,761 [pool-69-IoTDB-ClientRPC-Processor-1$20260324_020618_00052_1] INFO  o.a.i.d.q.p.Coordinator:902 - debug select * from root.ln.**
```
