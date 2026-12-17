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

# 数据同步
数据同步是工业物联网的典型需求，通过数据同步机制，可实现 IoTDB 之间的数据共享，搭建完整的数据链路来满足内网外网数据互通、端边云同步、数据迁移、数据备份等需求。

## 1. 功能概述

### 1.1 数据同步

一个数据同步任务包含 3 个阶段：

![](/img/data-sync-new.png)

- 抽取（Source）阶段：该部分用于从源 IoTDB 抽取数据，在 SQL 语句中的 source 部分定义
- 处理（Process）阶段：该部分用于处理从源 IoTDB 抽取出的数据，在 SQL 语句中的 processor 部分定义
- 发送（Sink）阶段：该部分用于向目标 IoTDB 发送数据，在 SQL 语句中的 sink 部分定义

通过 SQL 语句声明式地配置 3 个部分的具体内容，可实现灵活的数据同步能力。目前数据同步支持以下信息的同步，您可以在创建同步任务时对同步范围进行选择（默认选择 data.insert，即同步新写入的数据）：

<table style="text-align: left;">
  <tbody>
     <tr>            <th>同步范围</th>
            <th>同步内容</th>        
            <th>说明</th>
      </tr>
      <tr>
            <td colspan="2">all</td>  
            <td>所有范围</td> 
      </tr>
      <tr>
            <td rowspan="2">data（数据）</td>
            <td>insert（增量）</td>
            <td>同步新写入的数据</td>
      </tr>
      <tr>
            <td>delete（删除）</td>
            <td>同步被删除的数据</td>
      </tr>
     <tr>
            <td rowspan="3">schema（元数据）</td>
            <td>database（数据库）</td>
            <td>同步数据库的创建、修改或删除操作</td>
      </tr>
      <tr>
            <td>table（表）</td>
            <td>同步表的创建、修改或删除操作</td>       
      </tr>
      <tr>
            <td>TTL（数据到期时间）</td>
            <td>同步数据的存活时间</td>       
      </tr>
      <tr>
            <td>auth（权限）</td>
            <td>-</td>       
            <td>同步用户权限和访问控制</td>
      </tr>
  </tbody>
</table>

### 1.2 功能限制及说明

- 不支持 1.x 系列版本 IoTDB 与 2.x 以及以上系列版本的 IoTDB 之间进行数据同步。
- 在进行数据同步任务时，请避免执行任何删除操作，防止两端状态不一致。
- 树模型与表模型的`pipe`及`pipe plugins`在设计上相互隔离，建议在创建`pipe`前先通过`show`命令查询当前`-sql_dialect`参数配置下可用的内置插件，以确保语法兼容性和功能支持。
- 当 Pipe 向接收端写入数据因字段类型不匹配而失败时，IoTDB 可按照目标端已有 schema 的字段类型对数据进行转换，并重试写入，以提高同步成功率。该能力由 `sink.exception.data.convert-on-type-mismatch` 控制，参数说明见后文 sink 参数表。

  * 类型不匹配时的转换规则如下：
    
    | 源类型             | 目标类型  | 转换规则                                                                       |
    | -------------------- | ----------- | -------------------------------------------------------------------------------- |
    | 数值类型           | 数值类型  | 按目标数值类型进行转换，可能发生截断、精度损失或溢出。                         |
    | 数值类型           | BOOLEAN   | `0`转换为`false`，非`0`转换为`true`。                          |
    | BOOLEAN            | 数值类型  | `true`转换为`1`，`false`转换为`0`。                            |
    | TEXT、STRING、BLOB | BOOLEAN   | 按字符串解析为 BOOLEAN。                                                       |
    | TEXT、STRING、BLOB | 数值类型  | 按字符串解析为目标数值类型；解析失败时写入默认值`0`、`0L`或`0.0`。 |
    | TEXT、STRING、BLOB | TIMESTAMP | 按字符串解析为 TIMESTAMP；解析失败时写入默认值`0L`。                       |
    | TEXT、STRING、BLOB | DATE      | 按字符串解析为 DATE；解析失败时写入默认日期`1970-01-01`。                  |
    | 非法数值           | DATE      | 若无法转换为合法 DATE，则写入默认日期`1970-01-01`。                        |
    | DATE               | TIMESTAMP | 按 UTC 转换为当天零点对应的时间戳。                                            |
    | TIMESTAMP          | DATE      | 按 UTC 转换为对应日期。                                                        |
    
    >   注意：自动转换基于目标端已有 schema 执行，不会自动修改目标端 schema；该能力优先保证同步继续进行，可能导致精度损失或默认值写入。

    
## 2. 使用说明

数据同步任务有三种状态：RUNNING、STOPPED 和 DROPPED。任务状态转换如下图所示：

![](/img/Data-Sync01.png)

创建后任务会直接启动，同时当任务发生异常停止后，系统会自动尝试重启任务。

提供以下 SQL 语句对同步任务进行状态管理。

### 2.1 创建任务

使用 `CREATE PIPE` 语句来创建一条数据同步任务，下列属性中`PipeId`和`sink`必填，`source`和`processor`为选填项，输入 SQL 时注意  `SOURCE`与 `SINK` 插件顺序不能替换。

SQL 示例如下：

```SQL
CREATE PIPE [IF NOT EXISTS] <PipeId> -- PipeId 是能够唯一标定任务的名字
-- 数据抽取插件，可选插件
WITH SOURCE (
  [<parameter> = <value>,],
)
-- 数据处理插件，可选插件
WITH PROCESSOR (
  [<parameter> = <value>,],
)
-- 数据连接插件，必填插件
WITH SINK (
  [<parameter> = <value>,],
)
```

**IF NOT EXISTS 语义**：用于创建操作中，确保当指定 Pipe 不存在时，执行创建命令，防止因尝试创建已存在的 Pipe 而导致报错。

**注意**：V2.0.8 起，创建一个全量数据同步 Pipe （例如 Pipeid : `alldatapipe`）时，系统会自动将其拆分为两个独立的 Pipe：

* 历史 Pipe：PipeId 为原名称加 _history后缀（如 `alldatapipe_history`），source 参数默认携带 `'realtime.enable'='false', 'inclusion'='data.insert', 'inclusion.exclusion'=''`

* 实时 Pipe：PipeId 为原名称加 _realtime后缀（如 `alldatapipe_realtime`），source 参数默认携带 `'history.enable'='false'` ，若配置了元数据同步，则由实时 Pipe 负责发送

创建成功后，原 PipeId（如 `alldatapipe`）将不再作为有效标识符。在进行启动、停止、删除、查看等任务操作时，必须使用拆分后的独立 PipeId（即 `*_history`或 `*_realtime`）。操作示例见[查看任务](./Data-Sync_apache.md#_2-5-查看任务)小节


### 2.2 开始任务

创建之后，任务直接进入运行状态，不需要执行启动任务。当使用`STOP PIPE`语句停止任务时需手动使用`START PIPE`语句来启动任务，PIPE 发生异常情况停止后会自动重新启动任务，从而开始处理数据：

```SQL
START PIPE<PipeId>
```

### 2.3 停止任务

停止处理数据：

```SQL
STOP PIPE <PipeId>
```

### 2.4 删除任务

删除指定任务：

```SQL
DROP PIPE [IF EXISTS] <PipeId>
```

**IF EXISTS 语义**：用于删除操作中，确保当指定 Pipe 存在时，执行删除命令，防止因尝试删除不存在的 Pipe 而导致报错。

删除任务不需要先停止同步任务。

### 2.5 查看任务

查看全部任务：

```SQL
SHOW PIPES
```

查看指定任务：

```SQL
SHOW PIPE <PipeId>
```

 pipe 的 show pipes 结果示例：

```SQL
+--------------------------------+-----------------------+-------+----------+-------------+-----------------------------------------------------------+----------------+-------------------+-------------------------+
|                              ID|           CreationTime|  State|PipeSource|PipeProcessor|                                                   PipeSink|ExceptionMessage|RemainingEventCount|EstimatedRemainingSeconds|
+--------------------------------+-----------------------+-------+----------+-------------+-----------------------------------------------------------+----------------+-------------------+-------------------------+
|59abf95db892428b9d01c5fa318014ea|2024-06-17T14:03:44.189|RUNNING|        {}|           {}|{sink=iotdb-thrift-sink, sink.ip=127.0.0.1, sink.port=6668}|                |                128|                     1.03|
+--------------------------------+-----------------------+-------+----------+-------------+-----------------------------------------------------------+----------------+-------------------+-------------------------+
```

其中各列含义如下：

- **ID**：同步任务的唯一标识符
- **CreationTime**：同步任务的创建的时间
- **State**：同步任务的状态
- **PipeSource**：同步数据流的来源
- **PipeProcessor**：同步数据流在传输过程中的处理逻辑
- **PipeSink**：同步数据流的目的地
- **ExceptionMessage**：显示同步任务的异常信息
- **RemainingEventCount（统计存在延迟）**：剩余 event 数，当前数据同步任务中的所有 event 总数，包括数据同步的 event，以及系统和用户自定义的 event。
- **EstimatedRemainingSeconds（统计存在延迟）**：剩余时间，基于当前 event 个数和 pipe 处速率，预估完成传输的剩余时间。

示例：

在 V2.0.8 及之后的版本中，创建一个全量数据同步任务，并查看该任务详情

```sql
IoTDB> create pipe alldatapipe with source('inclusion'='all','exclusion'='auth') with sink('node-urls'='127.0.0.1:6668')

IoTDB> show pipe alldatapipe_history
+-------------------+-----------------------+-------+---------------------------------------------------------------------------------------------------------+-------------+--------------------------+----------------+-------------------+-------------------------+
|                 ID|           CreationTime|  State|                                                                                               PipeSource|PipeProcessor|                  PipeSink|ExceptionMessage|RemainingEventCount|EstimatedRemainingSeconds|
+-------------------+-----------------------+-------+---------------------------------------------------------------------------------------------------------+-------------+--------------------------+----------------+-------------------+-------------------------+
|alldatapipe_history|2025-12-18T15:06:16.697|RUNNING|{exclusion=auth, history.enable=true, inclusion=data.insert, inclusion.exclusion=, realtime.enable=false}|           {}|{node-urls=127.0.0.1:6668}|                |                  0|                     0.00|
+-------------------+-----------------------+-------+---------------------------------------------------------------------------------------------------------+-------------+--------------------------+----------------+-------------------+-------------------------+

IoTDB> show pipe alldatapipe_realtime
+--------------------+-----------------------+-------+---------------------------------------------------------------------------+-------------+--------------------------+----------------+-------------------+-------------------------+
|                  ID|           CreationTime|  State|                                                                 PipeSource|PipeProcessor|                  PipeSink|ExceptionMessage|RemainingEventCount|EstimatedRemainingSeconds|
+--------------------+-----------------------+-------+---------------------------------------------------------------------------+-------------+--------------------------+----------------+-------------------+-------------------------+
|alldatapipe_realtime|2025-12-18T15:06:16.312|RUNNING|{exclusion=auth, history.enable=false, inclusion=all, realtime.enable=true}|           {}|{node-urls=127.0.0.1:6668}|                |                  0|                     0.00|
+--------------------+-----------------------+-------+---------------------------------------------------------------------------+-------------+--------------------------+----------------+-------------------+-------------------------+
```


### 2.6 查看接收端连接

自 V2.0.13 版本起，支持在接收数据的集群上执行 `SHOW RECEIVERS`，来查看当前 Pipe 发送端与接收端节点之间的活跃连接，以及这些连接关联的 Pipe。该信息可用于确认发送端是否已接入、连接落在哪个节点，以及连接当前承载的 Pipe。

```SQL
SHOW RECEIVERS;
```

返回结果示例：

```SQL
IoTDB> SHOW RECEIVERS;
+------------------+----------------+----------+-------------------+---------------+-----------+-------------------+-----------------+-----------+---------+-------------------------+-------------------------+
| ReceiverNodeType | ReceiverNodeId | Protocol | SenderClusterId   | SenderAddress | UserName  | SenderPorts       | ConnectionCount | PipeCount | PipeIDs | LastHandshakeTime       | LastTransferTime        |
+------------------+----------------+----------+-------------------+---------------+-----------+-------------------+-----------------+-----------+---------+-------------------------+-------------------------+
| DataNode         | 1              | thrift   | <cluster-id>      | 127.0.0.1     | <user>    | 49784,49785,49786 | 3               | 0         | Unknown | 2026-11-19 16:32:51.531 | 2026-11-19 16:32:53.131 |
+------------------+----------------+----------+-------------------+---------------+-----------+-------------------+-----------------+-----------+---------+-------------------------+-------------------------+
Total line number = 1
```

每行表示一个接收端节点上、按发送端信息聚合的连接视图。主要列说明如下：

|列名|说明|
|---|---|
|`ReceiverNodeType`、`ReceiverNodeId`|接收端节点类型及其集群内节点 ID。|
|`Protocol`|接收连接使用的协议类型，例如 `thrift`、`air_gap` 或 `writeback`。|
|`SenderClusterId`|发送端集群标识；如果发送端未提供该信息，可能显示为 `Unknown`。|
|`SenderAddress`|接收端观测到的发送端 IP 地址。|
|`UserName`|建立连接时使用的鉴权用户名。结果不包含密码。|
|`SenderPorts`|当前活跃连接可观测到的发送端源端口，以逗号分隔；端口不可用时可能显示为 `Unknown`。|
|`ConnectionCount`|该行对应的当前活跃连接数。|
|`PipeCount`|该行关联的 Pipe 数量。|
|`PipeIDs`|当前关联的 Pipe 名称及创建时间，格式为 `Pipe名称@创建时间`；多个 Pipe 以分号分隔。关联信息不可用时可能显示为 `Unknown`。|
|`LastHandshakeTime`|该连接最近一次成功握手的时间。|
|`LastTransferTime`|接收端最近一次收到有效数据、文件或配置传输请求的时间。|

例如，`PipeIDs` 中的 `pipe_a@2026-05-20 10:00:00.000+08:00` 表示名为 `pipe_a`、创建时间为该时间的 Pipe。

查询结果反映当前活跃连接，不提供已断开连接的历史记录。滚动升级期间，若发送端尚未提供 Pipe 关联信息，`PipeIDs` 可能显示为 `Unknown`；这只表示关联信息暂不可用，不能单独据此判断同步是否失败。可结合发送端的 `SHOW PIPES` 结果和接收端状态继续排查。

### 2.7 查看任务的创建信息

用于获取指定同步任务的创建语句，自 V2.0.12 版本起支持该功能。

**语法：**

```SQL
SHOW CREATE PIPE <PipeId>;
```

**返回结果：**

| **列名**      | **类型** | **含义**                         |
| :------------ | :------- | :------------------------------- |
| Pipe          | TEXT     | 同步任务名称。                   |
| Create Pipe   | TEXT     | 可用于重建任务静态定义的 `CREATE PIPE` 语句。 |

**说明：**

1. 仅返回表模型可见的 Pipe。任务不存在或当前用户不可见时，返回任务不存在或权限相关错误。
2. Pipe 名称统一使用双引号；属性名和值以字符串字面量输出，并进行单引号转义，属性按属性名稳定排序。
3. `WITH SOURCE`、`WITH PROCESSOR`、`WITH SINK` 中没有用户可见属性时，省略对应子句。
4. 不输出 `__system`、`__audit` 前缀属性及系统自动注入的认证上下文；用户显式配置、用于重建连接语义的认证属性会保留。
5. 仅返回任务静态定义，不包含运行状态、历史错误、剩余 event 数、传输进度等运行信息。

**示例：**

查看已存在任务 `table1_pipe_realtime` 的创建信息：

```SQL
SHOW CREATE PIPE table1_pipe_realtime;
```

返回结果如下：

```text
+--------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
|                Pipe|                                                                                                                                                                                                                                                                                   Create Pipe|
+--------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
|table1_pipe_realtime|CREATE PIPE "table1_pipe_realtime" WITH SOURCE ('database-name'='database1','end-time'='2024-11-28T11:00:00+08:00','history.enable'='false','mode.strict'='true','realtime.enable'='true','start-time'='2024-11-28T08:00:00+08:00','table-name'='table1') WITH SINK ('sink'='do-nothing-sink')|
+--------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
```

### 2.8 修改任务

`ALTER PIPE` 语句用于动态更新已存在的 PIPE，支持修改或替换 source、processor 及 sink 的配置。

```SQL
ALTER PIPE [IF EXISTS] <PipeId>
    MODIFY/REPLACE SOURCE(...)
    MODIFY/REPLACE PROCESSOR(...)
    MODIFY/REPLACE SINK(...)
```

说明：

* 执行操作不会改变 PIPE 的运行状态，等价于保留原 PipeId 的处理进度，在原进度位置创建新 PIPE。
* source/processor/sink 的 modify/replace 参数均为非必填；若未指定任何修改参数，等价于删除当前 PIPE 后，按原配置和进度重新创建。
* 对于指定 modify 的插件，保留该插件其他参数，仅替换或新增给定的参数。
* 对于指定 replace 的插件，直接替换该插件所有参数。
* 当使用 [IF EXISTS] 关键字时，即使不存在同名的 Pipe 也会返回执行成功，但是实际未执行任何操作。

示例：

```SQL
ALTER PIPE A2B REPLACE SINK ('sink'='iotdb-thrift-sink', 'node-urls' = '127.0.0.1:6668');
```

### 2.9 同步插件

为了使得整体架构更加灵活以匹配不同的同步场景需求，我们支持在同步任务框架中进行插件组装。系统为您预置了一些常用插件可直接使用，同时您也可以自定义 processor 插件 和 Sink 插件，并加载至 IoTDB 系统进行使用。查看系统中的插件（含自定义与内置插件）可以用以下语句：

```SQL
SHOW PIPEPLUGINS
```

返回结果如下：

```SQL
IoTDB> SHOW PIPEPLUGINS
+------------------------------+----------+--------------------------------------------------------------------------------------------------+----------------------------------------------------+
|                    PluginName|PluginType|                                                                                         ClassName|                                           PluginJar|
+------------------------------+----------+--------------------------------------------------------------------------------------------------+----------------------------------------------------+
|          DO-NOTHING-PROCESSOR|   Builtin|               org.apache.iotdb.commons.pipe.plugin.builtin.processor.donothing.DoNothingProcessor|                                                    |
|               DO-NOTHING-SINK|   Builtin|               org.apache.iotdb.commons.pipe.plugin.builtin.connector.donothing.DoNothingConnector|                                                    |
|                  IOTDB-SOURCE|   Builtin|                       org.apache.iotdb.commons.pipe.plugin.builtin.extractor.iotdb.IoTDBExtractor|                                                    |
|             IOTDB-THRIFT-SINK|   Builtin|          org.apache.iotdb.commons.pipe.plugin.builtin.connector.iotdb.thrift.IoTDBThriftConnector|                                                    |
|         IOTDB-THRIFT-SSL-SINK|   Builtin|       org.apache.iotdb.commons.pipe.plugin.builtin.connector.iotdb.thrift.IoTDBThriftSslConnector|                                                    |
+------------------------------+----------+--------------------------------------------------------------------------------------------------+----------------------------------------------------+

```

预置插件详细介绍如下(各插件的详细参数可参考本文[参数说明](#参考参数说明))：

<table style="text-align: left;">
  <tbody>
     <tr>          
            <th>类型</th>
            <th>自定义插件</th>        
            <th>插件名称</th>
            <th>介绍</th>
      </tr>
      <tr> 
            <td>source 插件</td>
            <td>不支持</td>
            <td>iotdb-source</td>
            <td>默认的 extractor 插件，用于抽取 IoTDB 历史或实时数据</td>
      </tr>
      <tr>
            <td>processor 插件</td>
            <td>支持</td>
            <td>do-nothing-processor</td>
            <td>默认的 processor 插件，不对传入的数据做任何的处理</td>
      </tr>
      <tr>
            <td rowspan="3">sink 插件</td>
            <td rowspan="3">支持</td>
            <td>do-nothing-sink</td>
            <td>不对发送出的数据做任何的处理</td>
      </tr>
      <tr>
            <td>iotdb-thrift-sink</td>
            <td>默认的 sink 插件，用于 IoTDB 到 IoTDB（V2.0.0 及以上）之间的数据传输。使用 Thrift RPC 框架传输数据，多线程 async non-blocking IO 模型，传输性能高，尤其适用于目标端为分布式时的场景</td>
      </tr>
      <tr>
            <td>iotdb-thrift-ssl-sink</td>
            <td>用于 IoTDB 与 IoTDB（V2.0.0 及以上）之间的数据传输。使用 Thrift RPC 框架传输数据，多线程 sync blocking IO 模型，适用于安全需求较高的场景 </td>
      </tr> 
  </tbody>
</table>


## 3. 使用示例

### 3.1 全量数据同步

本例子用来演示将一个 IoTDB 的所有数据同步至另一个 IoTDB，数据链路如下图所示：

![](/img/%E6%95%B0%E6%8D%AE%E5%90%8C%E6%AD%A51.png)

在这个例子中，我们可以创建一个名为 A2B 的同步任务，用来同步 A IoTDB 到 B IoTDB 间的全量数据，这里需要用到用到 sink 的 iotdb-thrift-sink 插件（内置插件），需通过 node-urls 配置目标端 IoTDB 中 DataNode 节点的数据服务端口的 url，如下面的示例语句：

```SQL
create pipe A2B
with sink (
  'sink'='iotdb-thrift-sink',
  'node-urls' = '127.0.0.1:6668',
)
```

```sql
create pipe A2B_IPV6
with sink (
  'sink'='iotdb-thrift-sink',
  'node-urls'='[DN_IPV6_ADDRESS]:6667,[DN_IPV6_ADDRESS_2]:6667'
)
```

自 V2.0.12 起，Pipe 支持使用 IPv6 endpoint 连接目标端 IoTDB。`node-urls` 同时包含地址和端口，IPv6 使用 `[ipv6]:port`；多个 endpoint 使用英文逗号分隔。上方独立示例中的 `DN_IPV6_ADDRESS` 和 `DN_IPV6_ADDRESS_2` 分别表示目标端两个 DataNode 的实际可达 IPv6 地址，使用前须替换；原有 Pipe 示例不变。

### 3.2 部分数据同步

本例子用来演示同步某个历史时间范围（ 2023 年 8 月 23 日 8 点到 2023 年 10 月 23 日 8 点）的数据至另一个 IoTDB，数据链路如下图所示：

![](/img/%E6%95%B0%E6%8D%AE%E5%90%8C%E6%AD%A51.png)

在这个例子中，我们可以创建一个名为 A2B 的同步任务。首先我们需要在 source 中定义传输数据的范围，由于传输的是历史数据（历史数据是指同步任务创建之前存在的数据），需要配置数据的起止时间 start-time 和 end-time。通过 node-urls 配置目标端 IoTDB 中 DataNode 节点的数据服务端口的 url。

详细语句如下：

```SQL
create pipe A2B
WITH SOURCE (
  'source'= 'iotdb-source',
  'database-name'='testdb.*',
  'start-time' = '2023.08.23T08:00:00+00:00',
  'end-time' = '2023.10.23T08:00:00+00:00'
) 
with SINK (
  'sink'='iotdb-thrift-async-sink',
  'node-urls' = '127.0.0.1:6668',
)
```

其中：

- `database-name`: 同步数据的范围
- `start-time`: 同步所有数据的开始 event time，包含 start-time
- `end-time`: 同步所有数据的结束 event time，包含 end-time

### 3.3 边云数据传输

本例子用来演示多个 IoTDB 之间边云传输数据的场景，数据由 B 、C、D 集群分别都同步至 A 集群，数据链路如下图所示：

![](/img/dataSync03.png)

在这个例子中，为了将 B 、C、D 集群的数据同步至 A，在 BA 、CA、DA 之间的 pipe 需要配置database-name 和 table-name 限制范围，详细语句如下：

在 B IoTDB 上执行下列语句，将 B 中数据同步至 A：

```SQL
create pipe BA
with source (
   'database-name'='db_b.*',
   'table-name'='.*',
)
with sink (
  'sink'='iotdb-thrift-sink',
  'node-urls' = '127.0.0.1:6667',
)
```

在 C IoTDB 上执行下列语句，将 C 中数据同步至 A：

```SQL
create pipe CA
with source (
   'database-name'='db_c.*',
   'table-name'='.*',
)
with sink (
  'sink'='iotdb-thrift-sink',
  'node-urls' = '127.0.0.1:6668',
)
```

在 D IoTDB 上执行下列语句，将 D 中数据同步至 A：

```SQL
create pipe DA
with source (
   'database-name'='db_d.*',
   'table-name'='.*',
)
with sink (
  'sink'='iotdb-thrift-sink',
  'node-urls' = '127.0.0.1:6669',
)
```

前两个示例中的参数含义与此处相同：

- `database-name`: 限制范围
- `table-name`: 可选择匹配所有
- `node-urls`: 目标端 IoTDB 中 DataNode 节点的数据服务端口的 url

### 3.4 级联数据传输

本例子用来演示多个 IoTDB 之间级联传输数据的场景，数据由 A 集群同步至 B 集群，再同步至 C 集群，数据链路如下图所示：

![](/img/1706698610134.jpg)

在 A IoTDB 上执行下列语句，将 A 中数据同步至 B：

```SQL
create pipe AB
with sink (
  'sink'='iotdb-thrift-sink',
  'node-urls' = '127.0.0.1:6668',
)
```

在 B IoTDB 上执行下列语句，将 B 中数据同步至 C：

```SQL
create pipe BC
with source (
)
with sink (
  'sink'='iotdb-thrift-sink',
  'node-urls' = '127.0.0.1:6669',
)
```

前一个示例中的参数含义与此处相同：

- `node-urls`: 目标端 IoTDB 中 DataNode 节点的数据服务端口的 url

### 3.5 压缩同步

IoTDB 支持在同步过程中指定数据压缩方式。可通过配置 `compressor` 参数，实现数据的实时压缩和传输。`compressor`目前支持 snappy / gzip / lz4 / zstd / lzma2 5 种可选算法，且可以选择多种压缩算法组合，按配置的顺序进行压缩。`rate-limit-bytes-per-second`（V1.3.3 及以后版本支持）每秒最大允许传输的byte数,计算压缩后的byte，若小于0则不限制。

如创建一个名为 A2B 的同步任务：

```SQL
create pipe A2B 
with sink (
 'node-urls' = '127.0.0.1:6668',
 'compressor' = 'snappy,lz4',
 'rate-limit-bytes-per-second'='1048576'
)
```

其中：

- `node-urls`: 目标端 IoTDB 中 DataNode 节点的数据服务端口的 url

### 3.6 加密同步

IoTDB 支持在同步过程中使用 SSL 加密，从而在不同的 IoTDB 实例之间安全地传输数据。通过配置 SSL 相关的参数，如证书地址和密码（`ssl.trust-store-path`）、（`ssl.trust-store-pwd`）可以确保数据在同步过程中被 SSL 加密所保护。

如创建名为 A2B 的同步任务：

```SQL
create pipe A2B
with sink (
  'sink'='iotdb-thrift-ssl-sink',
  'node-urls'='127.0.0.1:6667',
  'ssl.trust-store-path'='pki/trusted',
  'ssl.trust-store-pwd'='root'
)
```

其中：

- `node-urls`: 目标端 IoTDB 中 DataNode 节点的数据服务端口的 url
- `ssl.trust-store-path`: 连接目标端 DataNode 所需的 trust store 证书路径
- `ssl.trust-store-pwd`: 连接目标端 DataNode 所需的 trust store 证书密码

```sql
create pipe A2B_SSL_IPV6
with sink (
  'sink'='iotdb-thrift-ssl-sink',
  'node-urls'='[DN_IPV6_ADDRESS]:6667,[DN_IPV6_ADDRESS_2]:6667',
  'ssl.trust-store-path'='pki/trusted',
  'ssl.trust-store-pwd'='<trust_store_password>'
)
```

通过 IPv6 地址进行 TLS 主机身份校验时，目标 DataNode 的服务端证书 SAN 必须包含客户端实际访问的裸 IPv6 `IP Address`，不包含方括号和端口。

### 3.7 区域级实时降级

自 V2.0.13 起，IoTDB 支持通过 `source.realtime.region-level-downgrading` 参数，开启 Pipe 区域级实时降级及有序文件发送。该功能适用于实时数据需要通过 TsFile 补偿，或采用文件模式同步实时新增数据的场景，默认关闭。

当多个文件包含同一数据点的不同值时，文件发送顺序可能影响接收端最终保留的值。开启后，系统在单个 Pipe、单个数据区域（DataRegion）内，按源端查询的数据覆盖优先级从低到高发送相关待发送文件。这里的优先级由系统确定，不等同于数据时间戳或文件到达顺序。

**示例一：Hybrid 模式下开启区域级实时降级**

在源端 IoTDB 上执行以下语句。示例只同步任务创建后的实时新增数据，`127.0.0.1:6668` 为目标端 DataNode 的数据服务地址，使用前请替换为源端可访问的实际地址。如需指定接收端用户及密码，可按 sink 参数说明补充配置。

```SQL
CREATE PIPE A2B_REALTIME_HYBRID
WITH SOURCE (
  'source' = 'iotdb-source',
  'history.enable' = 'false',
  'source.realtime.mode' = 'hybrid',
  'source.realtime.region-level-downgrading' = 'true'
)
WITH SINK (
  'sink' = 'iotdb-thrift-sink',
  'node-urls' = '127.0.0.1:6668',
  'sink.serialize-by-region' = 'true',
  'sink.realtime-first' = 'false'
);
```

其中：

- `history.enable`：设置为 `false`，关闭历史数据抽取，仅同步 Pipe 创建后的实时新增数据。本功能不为历史数据同步阶段增加新的文件排序保证。
- `source.realtime.region-level-downgrading`：设置为 `true`，启用区域级实时降级；未配置或设置为 `false` 时，保持原有实时同步行为。
- `sink.serialize-by-region`：设置为 `true`，使 Sink 按 DataRegion 保持发送顺序。
- `sink.realtime-first`：设置为 `false`，关闭实时数据优先发送。该配置需与上述 Source 开关及 Sink 区域级保序配置配套使用。

**示例二：文件模式下开启有序发送**

如果希望实时新增数据始终以文件方式传输，可使用以下配置。该任务与示例一为两种配置方式，按需选择其中一种。

```SQL
CREATE PIPE A2B_REALTIME_FILE
WITH SOURCE (
  'source' = 'iotdb-source',
  'history.enable' = 'false',
  'source.realtime.mode' = 'file',
  'source.realtime.region-level-downgrading' = 'true'
)
WITH SINK (
  'sink' = 'iotdb-thrift-sink',
  'node-urls' = '127.0.0.1:6668',
  'sink.serialize-by-region' = 'true',
  'sink.realtime-first' = 'false'
);
```

本示例将实时抽取模式设置为 `file`；其余参数与示例一相同。

**已有任务开启配置**

对于使用 `hybrid`、`file` 或 `batch` 实时抽取模式，且使用上述 Thrift Sink 的已有任务，可以通过 `ALTER PIPE` 同时补充 Source 和 Sink 配置。例如，已有实时任务名为 `A2B_realtime`：

```SQL
ALTER PIPE A2B_realtime
MODIFY SOURCE (
  'source.realtime.region-level-downgrading' = 'true'
)
MODIFY SINK (
  'sink.serialize-by-region' = 'true',
  'sink.realtime-first' = 'false'
);
```

执行前请将 `A2B_realtime` 替换为实际任务名。若全量同步任务已拆分为历史任务和实时任务，应对实际的实时任务执行配置修改。`MODIFY` 保留其他配置和已有处理进度，修改不会回溯调整已发送文件的顺序。

创建或修改后，可使用 `SHOW PIPE <PipeId>` 查看实际任务的 `PipeSource`、`PipeSink`、运行状态及异常信息。例如，查看示例一的任务：

```SQL
SHOW PIPE A2B_REALTIME_HYBRID;
```

**注意：**

- 顺序控制的范围为单个 Pipe、单个 DataRegion，不提供跨 Pipe、跨 DataRegion 的全局顺序保证。
- 排序仅覆盖 Source 已捕获且尚未发送的相关数据。若较低优先级文件在较高优先级文件已发送后才被 Source 接收，系统不会回溯重排。因此，不能仅凭开启本功能就认为所有重复时间戳数据在两端的最终值必然一致。
- 自定义 Processor 和 Sink 需要保持 Source 给出的先后顺序；下游主动重排时，源端排序不能单独保证接收端的数据覆盖顺序。本功能也不改变接收端已有的冲突处理规则。
- 有序发送可能等待文件准备就绪或当前文件处理结束，从而增加同步延迟。持续写入速度长期高于同步处理速度时，可能产生文件积压，或长时间处于降级状态；本功能不提供固定的内存占用、积压文件数量或恢复时长上限。

## 参考：注意事项

可通过修改 IoTDB 配置文件（`iotdb-system.properties`）以调整数据同步的参数，如同步数据存储目录等。完整配置如下：：

```Properties
# pipe_receiver_file_dir
# If this property is unset, system will save the data in the default relative path directory under the IoTDB folder(i.e., %IOTDB_HOME%/${cn_system_dir}/pipe/receiver).
# If it is absolute, system will save the data in the exact location it points to.
# If it is relative, system will save the data in the relative path directory it indicates under the IoTDB folder.
# Note: If pipe_receiver_file_dir is assigned an empty string(i.e.,zero-size), it will be handled as a relative path.
# effectiveMode: restart
# For windows platform
# If its prefix is a drive specifier followed by "\\", or if its prefix is "\\\\", then the path is absolute. Otherwise, it is relative.
# pipe_receiver_file_dir=data\\confignode\\system\\pipe\\receiver
# For Linux platform
# If its prefix is "/", then the path is absolute. Otherwise, it is relative.
pipe_receiver_file_dir=data/confignode/system/pipe/receiver

####################
### Pipe Configuration
####################

# Uncomment the following field to configure the pipe lib directory.
# effectiveMode: first_start
# For Windows platform
# If its prefix is a drive specifier followed by "\\", or if its prefix is "\\\\", then the path is
# absolute. Otherwise, it is relative.
# pipe_lib_dir=ext\\pipe
# For Linux platform
# If its prefix is "/", then the path is absolute. Otherwise, it is relative.
pipe_lib_dir=ext/pipe

# The maximum number of threads that can be used to execute the pipe subtasks in PipeSubtaskExecutor.
# The actual value will be min(pipe_subtask_executor_max_thread_num, max(1, CPU core number / 2)).
# effectiveMode: restart
# Datatype: int
pipe_subtask_executor_max_thread_num=5

# The connection timeout (in milliseconds) for the thrift client.
# effectiveMode: restart
# Datatype: int
pipe_sink_timeout_ms=900000

# The maximum number of selectors that can be used in the sink.
# Recommend to set this value to less than or equal to pipe_sink_max_client_number.
# effectiveMode: restart
# Datatype: int
pipe_sink_selector_number=4

# The maximum number of clients that can be used in the sink.
# effectiveMode: restart
# Datatype: int
pipe_sink_max_client_number=16

# The total bytes that all pipe sinks can transfer per second.
# When given a value less than or equal to 0, it means no limit.
# default value is -1, which means no limit.
# effectiveMode: hot_reload
# Datatype: double
pipe_all_sinks_rate_limit_bytes_per_second=-1
```

## 参考：参数说明

### source  参数

| **参数**              | **描述**                                                                                                                                                                                                                                                                                                                                    | **value 取值范围**                                                                 | **是否必填** | **默认取值**                    |
|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------| ------------ | ------------------------------- |
| source              | iotdb-source                                                                                                                                                                                                                                                                                                                              | String: iotdb-source                                                           | 必填         | -                               |
| inclusion           | 用于指定数据同步任务中需要同步范围，分为数据，元数据和权限                                                                                                                                                                                                                                                                                                             | String:all, data(insert,delete),  schema(database,table,ttl), auth             | 选填     | data.insert    |
| inclusion.exclusion | 用于从 inclusion 指定的同步范围内排除特定的操作，减少同步的数据量                                                                                                                                                                                                                                                                                                    | String:all, data(insert,delete), schema(database,table,ttl), auth         | 选填     | 空字符串       |
| source.realtime.mode | 实时数据抽取模式。`hybrid`：正常通过 Tablet 发送实时写入；需要 TsFile 补偿时，按区域级降级规则发送已接收的相关文件，补偿完成且最新实时数据仍可靠时恢复 Tablet 发送。`file`：实时新增数据通过文件发送；开启区域级实时降级后，对已接收且尚未发送的文件排序。`batch`：按批次通过文件发送实时新增数据；开启区域级实时降级后，对已接收且尚未发送的文件排序。 | String: hybrid / file / batch | 否 | hybrid |
| source.realtime.region-level-downgrading | 是否开启区域级实时降级及有序文件发送。`true`：在 `hybrid` 模式下，需要 TsFile 补偿时对已接收的相关文件排序；在 `file` 或 `batch` 模式下，对已接收且尚未发送的文件排序。`false`：保持原有行为。仅接受 `true` 或 `false`。开启时需配套设置 `sink.serialize-by-region=true`、`sink.realtime-first=false`。兼容别名为 `extractor.realtime.region-level-downgrading`。自 V2.0.13 起支持。 | Boolean: true / false | 否 | false |
| mode.strict         | 在使用 time / path / database-name / table-name 参数过滤数据时，是否需要严格按照条件筛选：`true`： 严格筛选。系统将完全按照给定条件过滤筛选被捕获的数据，确保只有符合条件的数据被选中。`false`：非严格筛选。系统在筛选被捕获的数据时可能会包含一些额外的数据，适用于性能敏感的场景，可降低 CPU 和 IO 消耗。                                                                                                                                                    | Boolean: true / false                                                          | 否           | true                            |
| mode.snapshot       | 此参数决定时序数据的捕获方式，影响`inclusion`中的`data`数据。提供两种模式：`true`：静态数据捕获。启动 pipe 时，会进行一次性的数据快照捕获。当快照数据被完全消费后，**pipe 将自动终止（DROP PIPE SQL 会自动执行）**。`false`：动态数据捕获。除了在 pipe 启动时捕获快照数据外，还会持续捕获后续的数据变更。pipe 将持续运行以处理动态数据流。                                                                                                                                  | Boolean: true / false                                                          | 否           | false                           |
| database-name       | 当用户连接指定的 sql_dialect 为 table 时可以指定。此参数决定时序数据的捕获范围，影响`inclusion`中的`data`数据。表示要过滤的数据库的名称。它可以是具体的数据库名，也可以是 Java 风格正则表达式来匹配多个数据库。默认情况下，匹配所有的库。                                                                                                                                                                                                | String：数据库名或数据库正则模式串，可以匹配未创建的、不存在的库                                            | 否           | ".*"                            |
| table-name          | 当用户连接指定的 sql_dialect 为 table 时可以指定。此参数决定时序数据的捕获范围，影响`inclusion`中的`data`数据。表示要过滤的表的名称。它可以是具体的表名，也可以是 Java 风格正则表达式来匹配多个表。默认情况下，匹配所有的表。                                                                                                                                                                                                      | String：数据表名或数据表正则模式串，可以是未创建的、不存在的表                                             | 否           | ".*"                            |
| start-time          | 此参数决定时序数据的捕获范围，影响`inclusion`中的`data`数据。当数据的 event time 大于等于该参数时，数据会被筛选出来进入流处理 pipe。                                                                                                                                                                                                                                                       | Long: [Long.MIN_VALUE， Long.MAX_VALUE] （unix 裸时间戳）或 String：IoTDB 支持的 ISO 格式时间戳 | 否           | Long.MIN_VALUE（unix 裸时间戳） |
| end-time            | 此参数决定时序数据的捕获范围，影响`inclusion`中的`data`数据。当数据的 event time 小于等于该参数时，数据会被筛选出来进入流处理 pipe。                                                                                                                                                                                                                                                       | Long: [Long.MIN_VALUE, Long.MAX_VALUE]（unix 裸时间戳）或String：IoTDB 支持的 ISO 格式时间戳   | 否           | Long.MAX_VALUE（unix 裸时间戳） |
| mods                | 同 mods.enable，是否发送 tsfile 的 mods 文件                                                                                                                                                                                                                                                                                                       | Boolean: true / false                                        | 选填     | false          |
| skipIf              | 出现哪些错误可以跳过，当前只有无权限的错误                                                                                                                                                                                                                                                                                                                       | String:no-privileges                                                      | 选填   | no-privileges  |

### sink 参数

#### iotdb-thrift-sink

| **参数**                                     | **描述**                                                                                                                                                                                       | **value 取值范围**                                                             | **是否必填** | **默认取值**     |
|--------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------|----------|--------------|
| sink                                       | iotdb-thrift-sink 或 iotdb-thrift-async-sink                                                                                                                                                  | String: iotdb-thrift-sink 或 iotdb-thrift-async-sink                        | 必填       | -            |
| node-urls                                  | 目标端 IoTDB 任意多个 DataNode 节点的数据服务 endpoint（同步任务不支持向自身服务转发）。IPv6 使用 `[ipv6]:port`，多个 endpoint 使用英文逗号分隔。IPv6 自 V2.0.12 起支持。 | String。示例：`'127.0.0.1:6667,127.0.0.1:6668'`、`'[DN_IPV6_ADDRESS]:6667,[DN_IPV6_ADDRESS_2]:6667'` | 必填       | -            |
| user/username                              | 连接接收端使用的用户名，同步要求该用户具备相应的操作权限                                                                                                                                                                 | String                                                                     | 选填       | root         |
| password                                   | 连接接收端使用的用户名对应的密码，同步要求该用户具备相应的操作权限                                                                                                                                                            | String                                                                     | 选填       | root         |
| batch.enable                               | 是否开启日志攒批发送模式，用于提高传输吞吐，降低 IOPS                                                                                                                                                                | Boolean: true, false                                                       | 选填       | true         |
| batch.max-delay-seconds                    | 在开启日志攒批发送模式时生效，表示一批数据在发送前的最长等待时间（单位：s）                                                                                                                                                       | Integer                                                                    | 选填       | 1            |
| batch.max-delay-ms                         | 在开启日志攒批发送模式时生效，表示一批数据在发送前的最长等待时间（单位：ms） (V2.0.5及以后版本支持）                                                                                                                                    | Integer                                                                    | 选填     | 1            |
| batch.size-bytes                           | 在开启日志攒批发送模式时生效，表示一批数据最大的攒批大小（单位：byte）                                                                                                                                                        | Long                                                                       | 选填       | 16*1024*1024 |
| compressor                                 | 所选取的 rpc 压缩算法，可配置多个，对每个请求顺序采用                                                                                                                                                                | String: snappy / gzip / lz4 / zstd / lzma2                                 | 选填       | ""           |
| compressor.zstd.level                      | 所选取的 rpc 压缩算法为 zstd 时，可使用该参数额外配置 zstd 算法的压缩等级                                                                                                                                                | Int: [-131072, 22]                                                         | 选填       | 3            |
| rate-limit-bytes-per-second                | 每秒最大允许传输的 byte 数，计算压缩后的 byte（如压缩），若小于 0 则不限制                                                                                                                                                 | Double:  [Double.MIN_VALUE, Double.MAX_VALUE]                              | 选填       | -1           |
| load-tsfile-strategy                       | 文件同步数据时，接收端请求返回发送端前，是否等待接收端本地的 load tsfile 执行结果返回。<br>sync：等待本地的 load tsfile 执行结果返回；<br>async：不等待本地的 load tsfile 执行结果返回。                                                                     | String: sync / async                        | 选填      | sync     |
| format                                     | 数据传输的payload格式， 可选项包括：<br>  - hybrid： 取决于 processor 传递过来的格式（tsfile或tablet），sink不做任何转换。<br> - tsfile：强制转换成tsfile发送，可用于数据文件备份等场景。<br> - tablet：强制转换成tsfile发送，可用于发送端/接收端数据类型不完全兼容时的数据同步（以减少报错）。 | String: hybrid / tsfile / tablet      | 选填    | hybrid |
| exception.data.convert-on-type-mismatch    | 接收端类型不同时是否转换                                                                                                                                                                                             | Boolean: true / false                                                      | 选填       | true       |


**区域级实时降级配套配置**

使用 `source.realtime.region-level-downgrading=true` 时，还需在 `WITH SINK` 中显式设置以下参数，使 Sink 保持 DataRegion 内的发送顺序。

|参数|描述|本功能配套配置值|
|---|---|---|
|`sink.serialize-by-region`|按 DataRegion 保持发送顺序，与 Source 的区域级有序发送配套使用。|`true`|
|`sink.realtime-first`|是否优先发送实时数据；使用本功能时关闭实时数据优先发送。|`false`|

上述参数需要与 Source 开关配套配置。仅配置 Sink 顺序参数不能替代 Source 对相关待发送文件的排序。完整配置见“区域级实时降级”使用示例。

#### iotdb-thrift-ssl-sink

| **参数**                                     | **描述**                                                                                                                                                                                       | **value 取值范围**                                                                   | **是否必填** | **默认取值**     |
|--------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------| -------- | ------------ |
| sink                                       | iotdb-thrift-ssl-sink                                                                                                                                                                        | String: iotdb-thrift-ssl-sink                                                    | 必填     | -            |
| node-urls                                  | 目标端 IoTDB 任意多个 DataNode 节点的数据服务 endpoint（同步任务不支持向自身服务转发）。IPv6 使用 `[ipv6]:port`，多个 endpoint 使用英文逗号分隔；目标证书 SAN 必须覆盖实际连接地址。IPv6 自 V2.0.12 起支持。 | String。示例：`'127.0.0.1:6667,127.0.0.1:6668'`、`'[DN_IPV6_ADDRESS]:6667,[DN_IPV6_ADDRESS_2]:6667'` | 必填     | -            |
| user/username                              | 连接接收端使用的用户名，同步要求该用户具备相应的操作权限                                                                                                                                                                 | String                                                                           | 选填     | root         |
| password                                   | 连接接收端使用的用户名对应的密码，同步要求该用户具备相应的操作权限                                                                                                                                                            | String                                                                           | 选填     | root         |
| batch.enable                               | 是否开启日志攒批发送模式，用于提高传输吞吐，降低 IOPS                                                                                                                                                                | Boolean: true, false                                                             | 选填     | true         |
| batch.max-delay-seconds                    | 在开启日志攒批发送模式时生效，表示一批数据在发送前的最长等待时间（单位：s）                                                                                                                                                       | Integer                                                                          | 选填     | 1            |
| batch.max-delay-ms                         | 在开启日志攒批发送模式时生效，表示一批数据在发送前的最长等待时间（单位：ms）(V2.0.5及以后版本支持）                                                                                                                                                      | Integer                                                                    | 选填     | 1            |
| batch.size-bytes                           | 在开启日志攒批发送模式时生效，表示一批数据最大的攒批大小（单位：byte）                                                                                                                                                        | Long                                                                             | 选填     | 16*1024*1024 |
| compressor                                 | 所选取的 rpc 压缩算法，可配置多个，对每个请求顺序采用                                                                                                                                                                | String: snappy / gzip / lz4 / zstd / lzma2                                       | 选填     | ""           |
| compressor.zstd.level                      | 所选取的 rpc 压缩算法为 zstd 时，可使用该参数额外配置 zstd 算法的压缩等级                                                                                                                                                | Int: [-131072, 22]                                                               | 选填     | 3            |
| rate-limit-bytes-per-second                | 每秒最大允许传输的 byte 数，计算压缩后的 byte（如压缩），若小于 0 则不限制                                                                                                                                                 | Double:  [Double.MIN_VALUE, Double.MAX_VALUE]                                    | 选填     | -1           |
| load-tsfile-strategy                       | 文件同步数据时，接收端请求返回发送端前，是否等待接收端本地的 load tsfile 执行结果返回。<br>sync：等待本地的 load tsfile 执行结果返回；<br>async：不等待本地的 load tsfile 执行结果返回。                                                                     | String: sync / async                        | 选填      | sync     |
| ssl.trust-store-path                       | 连接目标端 DataNode 所需的 trust store 证书路径                                                                                                                                                          | String: 'pki/trusted' | 必填     | -            |
| ssl.trust-store-pwd                        | 连接目标端 DataNode 所需的 trust store 证书密码                                                                                                                                                          | String: 'root'                                                                          | 必填     | -            |
| format                                     | 数据传输的payload格式， 可选项包括：<br>  - hybrid： 取决于 processor 传递过来的格式（tsfile或tablet），sink不做任何转换。<br> - tsfile：强制转换成tsfile发送，可用于数据文件备份等场景。<br> - tablet：强制转换成tsfile发送，可用于发送端/接收端数据类型不完全兼容时的数据同步（以减少报错）。 | String: hybrid / tsfile / tablet                                                 | 选填    | hybrid |
| exception.data.convert-on-type-mismatch    | 接收端类型不同时是否转换                                                                                                                                                                                             | Boolean: true / false                                                      | 选填       | true       |
