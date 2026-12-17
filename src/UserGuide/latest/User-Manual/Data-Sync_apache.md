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

# Data Sync

Data synchronization is a typical requirement in industrial Internet of Things (IoT). Through data synchronization mechanisms, it is possible to achieve data sharing between IoTDB, and to establish a complete data link to meet the needs for internal and external network data interconnectivity, edge-cloud synchronization, data migration, and data backup.

## 1. Function Overview

### 1.1 Data Synchronization

A data synchronization task consists of three stages:

![](/img/data-sync-new.png)

- Source Stage：This part is used to extract data from the source IoTDB, defined in the source section of the SQL statement.
- Process Stage：This part is used to process the data extracted from the source IoTDB, defined in the processor section of the SQL statement.
- Sink Stage：This part is used to send data to the target IoTDB, defined in the sink section of the SQL statement.

By declaratively configuring the specific content of the three parts through SQL statements, flexible data synchronization capabilities can be achieved. Currently, data synchronization supports the synchronization of the following information, and you can select the synchronization scope when creating a synchronization task (the default is data.insert, which means synchronizing newly written data):

<table style="text-align: left;">
  <tbody>
     <tr>            <th>Synchronization Scope</th>
            <th>Synchronization Content	</th>        
            <th>Description</th>
      </tr>
      <tr>
            <td colspan="2">all</td>  
            <td>All scopes</td> 
      </tr>
      <tr>
            <td rowspan="2">data（Data）</td>
            <td>insert</td>
            <td>Synchronize newly written data</td>
      </tr>
      <tr>
            <td>delete</td>
            <td>Synchronize deleted data</td>
      </tr>
       <tr>
            <td rowspan="3">schema</td>
            <td>database</td>
            <td>Synchronize database creation, modification or deletion operations</td>
      </tr>
      <tr>
            <td>timeseries</td>
            <td>Synchronize the definition and attributes of time series</td>       
      </tr>
      <tr>
            <td>TTL</td>
            <td>Synchronize the data retention time</td>       
      </tr>
      <tr>
            <td>auth</td>
            <td>-</td>       
            <td>Synchronize user permissions and access control</td>
      </tr>
</tbody>
</table>

### 1.2 Functional limitations and instructions

1. The schema and auth synchronization functions have the following limitations:

- Since V2.0.12, the time series name at the sender can be modified after synchronization is established, and the synchronization link continues to run normally after the modification.

- When using schema synchronization, it is required that the consensus protocol for `Schema region` and `ConfigNode`  must be the default ratis protocol. This means that the `iotdb-system.properties` configuration file should contain the settings `config_node_consensus_protocol_class=org.apache.iotdb.consensus.ratis.RatisConsensus` and `schema_region_consensus_protocol_class=org.apache.iotdb.consensus.ratis.RatisConsensus`. If these are not specified, the default ratis protocol is used.

- To prevent potential conflicts, please disable the automatic creation of schema on the receiving end when enabling schema synchronization. This can be done by setting the `enable_auto_create_schema` configuration in the `iotdb-system.properties` file to false.

- When schema synchronization is enabled, the use of custom plugins is not supported.

- During data synchronization tasks, please avoid performing any deletion operations to prevent inconsistent states between the two ends.

2. Pipe Permission Control Specifications

- When creating a pipe, a username and password can be specified for the extraction/write‑back plugins. If the password is incorrect, creation is prohibited. If not specified, the current user is used for synchronization by default.

- During data/metadata synchronization, filtering is first performed according to the path pattern (pattern/path) configured in the Pipe, followed by authentication based on the user’s read permissions:
    - If the permission scope is greater than or equal to the write path: full synchronization.
    - If the permission scope has no intersection with the write path: no synchronization.
    - If the permission scope is smaller than the write path or overlaps partially: synchronize only the intersecting part.

- When encountering data for which the user lacks permission:
    - If the sender’s skipIf=no‑privileges, the unauthorized data is skipped.
    - If skipIf is left empty (unconfigured), the task reports an error (Error 803).
    - Note: This skipIf configuration is independent of the receiver’s skipIf setting (which defaults to empty).

- Data under root.__system and root.__audit will not be synchronized.

3. Automatic Type Conversion for Pipe Sink

When Pipe fails to write data to the sink due to field type mismatches, IoTDB automatically converts the data to the field types defined in the existing sink schema and retries the write operation to improve synchronization success rate. This feature is controlled by the parameter `sink.exception.data.convert-on-type-mismatch`. Refer to the subsequent sink parameter table for detailed parameter descriptions.

The conversion rules for type mismatches are as follows:

| Source Type         | Target Type | Conversion Rule                                                                 |
|---------------------|-------------|---------------------------------------------------------------------------------|
| Numeric Type        | Numeric Type| Convert to the target numeric type. Truncation, precision loss or overflow may occur. |
| Numeric Type        | BOOLEAN     | `0` is converted to `false`; non-zero values are converted to `true`.            |
| BOOLEAN             | Numeric Type| `true` is converted to `1`; `false` is converted to `0`.                          |
| TEXT, STRING, BLOB  | BOOLEAN     | Parse the string into a BOOLEAN value.                                           |
| TEXT, STRING, BLOB  | Numeric Type| Parse the string into the target numeric type. If parsing fails, write the default value `0`, `0L` or `0.0`. |
| TEXT, STRING, BLOB  | TIMESTAMP   | Parse the string into a TIMESTAMP value. If parsing fails, write the default value `0L`. |
| TEXT, STRING, BLOB  | DATE        | Parse the string into a DATE value. If parsing fails, write the default date `1970-01-01`. |
| Invalid Numeric Value | DATE      | If conversion to a valid DATE fails, write the default date `1970-01-01`.        |
| DATE                | TIMESTAMP   | Convert to the timestamp of 00:00 (UTC) on the same day.                          |
| TIMESTAMP           | DATE        | Convert to the corresponding date in UTC.                                        |

> **Note**: Automatic conversion is performed based on the existing sink schema and will **not** modify the sink schema. This feature prioritizes continuous data synchronization, which may result in precision loss or writing of default values.

## 2. Usage Instructions

Data synchronization tasks have three states: RUNNING, STOPPED, and DROPPED. The task state transitions are shown in the following diagram:

![](/img/Data-Sync02.png)

After creation, the task will start directly, and when the task stops abnormally, the system will automatically attempt to restart the task.

Provide the following SQL statements for state management of synchronization tasks.

### 2.1 Create Task

Use the `CREATE PIPE` statement to create a data synchronization task. The `PipeId` and `sink` attributes are required, while `source` and `processor` are optional. When entering the SQL, note that the order of the `SOURCE` and `SINK` plugins cannot be swapped.

The SQL example is as follows:

```SQL
CREATE PIPE [IF NOT EXISTS] <PipeId> -- PipeId is the name that uniquely identifies the task. 
-- Data extraction plugin, optional plugin
WITH SOURCE (
  [<parameter> = <value>,],
)
-- Data processing plugin, optional plugin
WITH PROCESSOR (
  [<parameter> = <value>,],
)
-- Data connection plugin, required plugin
WITH SINK (
  [<parameter> = <value>,],
)
```

**IF NOT EXISTS semantics**: Used in creation operations to ensure that the create command is executed when the specified Pipe does not exist, preventing errors caused by attempting to create an existing Pipe.

**Note**:

Starting from V2.0.8, when creating a full data synchronization Pipe (e.g. Pipeid: `alldatapipe`), the system will automatically split it into two independent Pipes:

* History Pipe: The PipeId is the original name plus the suffix `_history` (e.g. `alldatapipe_history`). The source parameter carries the default configurations: `'realtime.enable'='false', 'inclusion'='data.insert', 'inclusion.exclusion'=''`
* Realtime Pipe: The PipeId is the original name plus the suffix `_realtime` (e.g. `alldatapipe_realtime`). The source parameter carries the default configuration: `'history.enable'='false'`. If metadata synchronization is configured, the Realtime Pipe will be responsible for sending the data.

After successful creation, the original PipeId (e.g. `alldatapipe`) will no longer be a valid identifier. When performing task operations such as starting, stopping, deleting, or viewing, you must use the split independent PipeId (i.e. `*_history` or `*_realtime`). For operation examples, see the [View Task](./Data-Sync_apache.md#_2-5-view-task) section


### 2.2 Start Task

Start processing data:

```SQL
START PIPE<PipeId>
```

### 2.3 Stop Task

Stop processing data:

```SQL
STOP PIPE <PipeId>
```

### 2.4 Delete Task

Deletes the specified task:

```SQL
DROP PIPE [IF EXISTS] <PipeId>
```
**IF EXISTS semantics**: Used in deletion operations to ensure that when a specified Pipe exists, the delete command is executed to prevent errors caused by attempting to delete non-existent Pipes.

Deleting a task does not require stopping the synchronization task first.

### 2.5 View Task

View all tasks:

```SQL
SHOW PIPES
```

To view a specified task:

```SQL
SHOW PIPE <PipeId>
```

Example of the show pipes result for a pipe:

```SQL
+--------------------------------+-----------------------+-------+----------+-------------+-----------------------------------------------------------+----------------+-------------------+-------------------------+
|                              ID|           CreationTime|  State|PipeSource|PipeProcessor|                                                   PipeSink|ExceptionMessage|RemainingEventCount|EstimatedRemainingSeconds|
+--------------------------------+-----------------------+-------+----------+-------------+-----------------------------------------------------------+----------------+-------------------+-------------------------+
|59abf95db892428b9d01c5fa318014ea|2024-06-17T14:03:44.189|RUNNING|        {}|           {}|{sink=iotdb-thrift-sink, sink.ip=127.0.0.1, sink.port=6668}|                |                128|                     1.03|
+--------------------------------+-----------------------+-------+----------+-------------+-----------------------------------------------------------+----------------+-------------------+-------------------------+
```

The meanings of each column are as follows:

- **ID**：The unique identifier for the synchronization task
- **CreationTime**：The time when the synchronization task was created
- **State**：The state of the synchronization task
- **PipeSource**：The source of the synchronized data stream
- **PipeProcessor**：The processing logic of the synchronized data stream during transmission
- **PipeSink**：The destination of the synchronized data stream
- **ExceptionMessage**：Displays the exception information of the synchronization task
- **RemainingEventCount (Statistics with Delay)**: The number of remaining events, which is the total count of all events in the current data synchronization task, including data and schema synchronization events, as well as system and user-defined events.
- **EstimatedRemainingSeconds (Statistics with Delay)**: The estimated remaining time, based on the current number of events and the rate at the pipe, to complete the transfer.

Example:

In V2.0.8 and later versions, create a full data synchronization task and view the task details.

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

### 2.6 View Receiver Connections

Starting from V2.0.13, run `SHOW RECEIVERS` on the receiving cluster to view active connections between Pipe senders and receiver nodes, and the Pipes associated with those connections. This helps confirm whether a sender is connected, which receiver node it reached, and which Pipes currently use the connection.

```SQL
SHOW RECEIVERS;
```

Each row is a receiver-node view aggregated by sender. The columns include receiver node type and ID, protocol, sender cluster ID and address, authenticated user name, observable sender ports, active connection count, associated Pipe count and IDs, and the last successful handshake and transfer times. `PipeIDs` lists Pipe names and creation times in the form `pipe_name@creation_time`; multiple Pipes are separated by semicolons. Unavailable values may appear as `Unknown`. Passwords are not returned.

The result contains active connections only and does not provide history for disconnected connections. During a rolling upgrade, `PipeIDs` may show `Unknown` if the sender has not provided Pipe association information. This alone does not indicate a synchronization failure; check `SHOW PIPES` on the sender and the receiver status as well.

### 2.7 Modify Task

The `ALTER PIPE` statement dynamically updates an existing PIPE and supports modifying or replacing the configuration of source, processor, and sink.

```SQL
ALTER PIPE [IF EXISTS] <PipeId>
    MODIFY/REPLACE SOURCE(...)
    MODIFY/REPLACE PROCESSOR(...)
    MODIFY/REPLACE SINK(...)
```

Description:

* Executing this operation does not change the running state of the PIPE. It is equivalent to keeping the processing progress of the original PipeId and creating a new PIPE at the original progress position.
* The modify/replace parameters for source/processor/sink are all optional. If no modification parameter is specified, it is equivalent to deleting the current PIPE and recreating it with the original configuration and progress.
* For a plugin specified with modify, the plugin's other parameters are retained, and only the given parameters are replaced or added.
* For a plugin specified with replace, all parameters of the plugin are replaced directly.
* When the [IF EXISTS] keyword is used, execution succeeds even if no Pipe with the same name exists, but no operation is actually performed.

Example:

```SQL
ALTER PIPE A2B REPLACE SINK ('sink'='iotdb-thrift-sink', 'node-urls' = '127.0.0.1:6668');
```

### 2.8 Synchronization Plugins

To make the overall architecture more flexible to match different synchronization scenario requirements, we support plugin assembly within the synchronization task framework. The system comes with some pre-installed common plugins that you can use directly. At the same time, you can also customize processor plugins and Sink plugins, and load them into the IoTDB system for use. You can view the plugins in the system (including custom and built-in plugins) with the following statement:

```SQL
SHOW PIPEPLUGINS
```

The return result is as follows (version 1.3.2):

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

Detailed introduction of pre-installed plugins is as follows (for detailed parameters of each plugin, please refer to the [Parameter Description](#reference-parameter-description) section):


<table style="text-align: left;">
  <tbody>
     <tr>            <th>Type</th>
            <th>Custom Plugin</th>        
            <th>Plugin Name</th>
            <th>Description</th>
            <th>Applicable Version</th>
      </tr>
      <tr> 
            <td>source plugin</td>
            <td>Not Supported</td>
            <td>iotdb-source</td>
            <td>The default extractor plugin, used to extract historical or real-time data from IoTDB</td>
            <td>1.2.x</td>
      </tr>
      <tr>
            <td>processor plugin</td>
            <td>Supported</td>
            <td>do-nothing-processor</td>
            <td>The default processor plugin, which does not process the incoming data</td>
            <td>1.2.x</td>
      </tr>
      <tr>
            <td rowspan="3">sink plugin</td>
            <td rowspan="3">Supported</td>
            <td>do-nothing-sink</td>
            <td>Does not process the data that is sent out</td>
            <td>1.2.x</td>
      </tr>
      <tr>
            <td>iotdb-thrift-sink</td>
            <td>The default sink plugin ( V1.3.1+ ), used for data transfer between IoTDB ( V1.2.0+ ) and IoTDB( V1.2.0+ ) . It uses the Thrift RPC framework to transfer data, with a multi-threaded async non-blocking IO model, high transfer performance, especially suitable for scenarios where the target end is distributed</td>
            <td>1.2.x</td>
      </tr>
      <tr>
            <td>iotdb-thrift-ssl-sink</td>
            <td>Used for data transfer between IoTDB ( V1.3.1+ ) and IoTDB ( V1.2.0+ ). It uses the Thrift RPC framework to transfer data, with a single-threaded sync blocking IO model, suitable for scenarios with higher security requirements</td>
            <td>1.3.1+</td>
      </tr>
</tbody>
</table>

For importing custom plugins, please refer to the [Stream Processing](./Streaming_apache.md#custom-stream-processing-plugin-management) section.

## 3. Use examples

### 3.1 Full data synchronisation

This example is used to demonstrate the synchronisation of all data from one IoTDB to another IoTDB with the data link as shown below:

![](/img/pipe1.jpg)

In this example, we can create a synchronization task named A2B to synchronize the full data from A IoTDB to B IoTDB. The iotdb-thrift-sink plugin (built-in plugin) for the sink is required. The URL of the data service port of the DataNode node on the target IoTDB needs to be configured through node-urls, as shown in the following example statement:

```SQL
create pipe A2B
with sink (
  'sink'='iotdb-thrift-sink',
  'node-urls' = '127.0.0.1:6668',
```

```sql
create pipe A2B_IPV6
with sink (
  'sink'='iotdb-thrift-sink',
  'node-urls'='[DN_IPV6_ADDRESS]:6667,[DN_IPV6_ADDRESS_2]:6667'
)
```

Starting with V2.0.12, Pipe supports IPv6 endpoints for connecting to the destination IoTDB. `node-urls` includes both an address and port and uses `[ipv6]:port` for IPv6; separate multiple endpoints with commas. `DN_IPV6_ADDRESS` and `DN_IPV6_ADDRESS_2` in the independent example above represent the actual reachable IPv6 addresses of two destination DataNodes. Replace them before use; retain the existing Pipe examples.

### 3.2 Partial data synchronization

This example is used to demonstrate the synchronisation of data from a certain historical time range (8:00pm 23 August 2023 to 8:00pm 23 October 2023) to another IoTDB, the data link is shown below:

![](/img/pipe2.jpg)

In this example, we can create a synchronization task named A2B. First, we need to define the range of data to be transferred in the source. Since the data being transferred is historical data (historical data refers to data that existed before the creation of the synchronization task), we need to configure the start-time and end-time of the data and the transfer mode mode. The URL of the data service port of the DataNode node on the target IoTDB needs to be configured through node-urls.

The detailed statements are as follows:

```SQL
create pipe A2B
WITH SOURCE (
  'source'= 'iotdb-source',
  'realtime.mode' = 'stream',
  'path' = 'root.vehicle.**',
  'start-time' = '2023.08.23T08:00:00+00:00',
  'end-time' = '2023.10.23T08:00:00+00:00'
) 
with SINK (
  'sink'='iotdb-thrift-async-sink',
  'node-urls' = '127.0.0.1:6668',
)
```

Where:

- `realtime.mode`: The extraction mode for newly inserted data (after pipe creation)
- `path`: Scope of Data Synchronization
- `start-time`: The start event time for synchronizing all data, including start-time
- `end-time`: The end event time for synchronizing all data, including end-time

### 3.3 Edge-cloud data transfer

This example is used to demonstrate the scenario where data from multiple IoTDB is transferred to the cloud, with data from clusters B, C, and D all synchronized to cluster A, as shown in the figure below:

![](/img/sync_en_03.png)

In this example, to synchronize the data from clusters B, C, and D to A, the pipe between BA, CA, and DA needs to configure the `path` to limit the range, and to keep the edge and cloud data consistent, the pipe needs to be configured with `inclusion=all` to synchronize full data and metadata. The detailed statement is as follows:

On B IoTDB, execute the following statement to synchronize data from B to A:

```SQL
create pipe BA
with source (
   'inclusion'='all',
   'path'='root.db.**',
)
with sink (
  'sink'='iotdb-thrift-sink',
  'node-urls' = '127.0.0.1:6668',
)
)
```

On C IoTDB, execute the following statement to synchronize data from C to A:

```SQL
create pipe CA
with source (
   'inclusion'='all',
   'path'='root.db.**',
with sink (
  'sink'='iotdb-thrift-sink',
  'node-urls' = '127.0.0.1:6668',
)
)
```

On D IoTDB, execute the following statement to synchronize data from D to A:

```SQL
create pipe DA
with source (
   'inclusion'='all',
   'path'='root.db.**',
)
with sink (
  'sink'='iotdb-thrift-sink',
  'node-urls' = '127.0.0.1:6668',
)
)
```

The parameters in the preceding two examples have the same meanings as those below:

- `inclusion`: Indicates synchronization of full data, schema , and auth
- `path`: Limit the range
- `node-urls`: The URL of the data service port of the DataNode node on the target IoTDB

### 3.4 Cascading data transfer

This example is used to demonstrate the scenario where data is transferred in a cascading manner between multiple IoTDB, with data from cluster A synchronized to cluster B, and then to cluster C, as shown in the figure below:

![](/img/sync_en_04.png)

In this example, to synchronize the data from cluster A to C, the `forwarding-pipe-requests` needs to be set to `true` between BC. The detailed statement is as follows:

On A IoTDB, execute the following statement to synchronize data from A to B:

```SQL
create pipe AB
with sink (
  'sink'='iotdb-thrift-sink',
  'node-urls' = '127.0.0.1:6668',
)
)
```

On B IoTDB, execute the following statement to synchronize data from B to C:

```SQL
create pipe BC
with source (
  'forwarding-pipe-requests' = 'true'
)
with sink (
  'sink'='iotdb-thrift-sink',
  'node-urls' = '127.0.0.1:6669',
)
)
```

The `node-urls` parameter in the preceding example has the same meaning as below:

- `forwarding-pipe-requests`: Whether to forward data written by other Pipes
- `node-urls`: The URL of the data service port of the DataNode node on the target IoTDB

### 3.5 Compression Synchronization (V1.3.3+)

IoTDB supports specifying data compression methods during synchronization. Real time compression and transmission of data can be achieved by configuring the `compressor` parameter. `Compressor` currently supports 5 optional algorithms: snappy/gzip/lz4/zstd/lzma2, and can choose multiple compression algorithm combinations to compress in the order of configuration `rate-limit-bytes-per-second`(supported in V1.3.3 and later versions) is the maximum number of bytes allowed to be transmitted per second, calculated as compressed bytes. If it is less than 0, there is no limit.

For example, to create a synchronization task named A2B:

```SQL
create pipe A2B 
with sink (
 'node-urls' = '127.0.0.1:6668',
 'compressor' = 'snappy,lz4'
)
```

Where:

- `node-urls`: The URL of the data service port of the DataNode node on the target IoTDB

### 3.6 Encrypted Synchronization (V1.3.1+)

IoTDB supports the use of SSL encryption during the synchronization process, ensuring the secure transfer of data between different IoTDB instances. By configuring SSL-related parameters, such as the certificate address and password （`ssl.trust-store-path`）、（`ssl.trust-store-pwd`）, data can be protected by SSL encryption during the synchronization process.

For example, to create a synchronization task named A2B:

```SQL
create pipe A2B
with sink (
  'sink'='iotdb-thrift-ssl-sink',
  'node-urls'='127.0.0.1:6667',
  'ssl.trust-store-path'='pki/trusted',
  'ssl.trust-store-pwd'='root'
)
```

Where:

- `node-urls`: The URL of the data service port of the DataNode node on the target IoTDB
- `ssl.trust-store-path`: The trust store certificate path required to connect to the target DataNode
- `ssl.trust-store-pwd`: The trust store certificate password required to connect to the target DataNode

```sql
create pipe A2B_SSL_IPV6
with sink (
  'sink'='iotdb-thrift-ssl-sink',
  'node-urls'='[DN_IPV6_ADDRESS]:6667,[DN_IPV6_ADDRESS_2]:6667',
  'ssl.trust-store-path'='pki/trusted',
  'ssl.trust-store-pwd'='<trust_store_password>'
)
```

For TLS server identity verification over IPv6, the server certificate SAN must contain the actual IPv6 address used by the client as an unbracketed `IP Address`, without a port.

### 3.7 Region-Level Realtime Downgrading

Since V2.0.13, IoTDB supports Pipe region-level realtime downgrading and ordered file transfer through `source.realtime.region-level-downgrading`. The feature is disabled by default and is intended for scenarios where realtime data is complemented through TsFiles or newly generated realtime data is synchronized in file mode.

When multiple files contain different values for the same data point, their transfer order may affect the value retained by the receiver. When enabled, within a single Pipe and DataRegion, related pending files are sent in ascending order of the source-side data-overwrite priority. The system determines this priority; it is not the same as timestamp order or file arrival order.

**Hybrid mode example**

Run the following statement on the source. It synchronizes realtime data created after the Pipe is created. Replace `127.0.0.1:6668` with a reachable data-service address of a destination DataNode.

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

Set `history.enable` to `false` to exclude historical extraction. This feature does not add file-order guarantees to the historical synchronization phase. Set `source.realtime.region-level-downgrading` to `true` to enable the feature. Set `sink.serialize-by-region` to `true` to preserve send order within a DataRegion, and `sink.realtime-first` to `false` to disable realtime-first delivery. These Source and Sink settings must be used together.

**File mode example**

To always transfer newly generated realtime data as files, use `source.realtime.mode='file'`; the other settings are the same as the Hybrid example. Choose either configuration.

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

**Enable the settings on an existing Pipe**

For an existing Pipe using `hybrid`, `file`, or `batch` realtime extraction with the Thrift Sink described above, update both Source and Sink settings:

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

Replace `A2B_realtime` with the actual Pipe name. If a full synchronization task is split into historical and realtime Pipes, modify the realtime Pipe. `MODIFY` preserves other settings and existing progress; it does not reorder files that have already been sent. Use `SHOW PIPE <PipeId>` to check the effective configuration, state, and exceptions.

**Notes:**

- Ordering is limited to one Pipe and one DataRegion; there is no global order across Pipes or DataRegions.
- Ordering covers related data already captured by the Source and not yet sent. If a lower-priority file is captured only after a higher-priority file has been sent, the system does not reorder past transfers. Enabling this feature alone therefore does not guarantee that both sides retain the same value for every duplicate timestamp.
- Custom Processors and Sinks must preserve the order provided by the Source. Downstream reordering can affect the receiver's final overwrite order. This feature does not change the receiver's conflict-resolution rules.
- Ordered sending may wait for files to become ready or for the current file to finish, increasing synchronization latency. If writes continuously exceed synchronization throughput, files may accumulate or the Pipe may remain downgraded for an extended period. The feature does not set fixed bounds for memory use, backlog size, or recovery time.

## 4. Reference: Notes

You can adjust the parameters for data synchronization by modifying the IoTDB configuration file （`iotdb-system.properties`）, such as the directory for storing synchronized data. The complete configuration is as follows:

V1.3.3+:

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

## 5. Reference: parameter description

### 5.1 source  parameter 

| Key                      | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Value range                                                            | Required | Default value  |
|:-------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------|:---------|:---------------|
| source                   | iotdb-source                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | String: iotdb-source                                                   | Yes      | -              |
| inclusion                | Used to specify the range of data to be synchronized in the data synchronization task, including data, schema, and auth                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | String:all, data(insert,delete), schema(database,timeseries,ttl), auth | No       | data.insert    |
| inclusion.exclusion      | Used to exclude specific operations from the range specified by inclusion, reducing the amount of data synchronized                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | String:all, data(insert,delete), schema(database,timeseries,ttl), auth | No       | -              |
| source.realtime.mode | Realtime data extraction mode. `hybrid`: normally sends realtime writes as Tablets; when TsFile compensation is required, sends the related received files according to region-level downgrading rules, and resumes Tablet transmission after compensation is complete while the latest realtime data remains reliable. `file`: sends newly generated realtime data as files; when region-level realtime downgrading is enabled, orders received files that have not been sent. `batch`: sends newly generated realtime data as files in batches; when region-level realtime downgrading is enabled, orders received files that have not been sent. | String: hybrid / file / batch | No | hybrid |
| source.realtime.region-level-downgrading | Whether to enable region-level realtime downgrading and ordered file transfer. `true`: in `hybrid` mode, orders received related files when TsFile compensation is required; in `file` or `batch` mode, orders received files that have not been sent. `false`: keeps the existing behavior. Only `true` or `false` is accepted. When enabled, also set `sink.serialize-by-region=true` and `sink.realtime-first=false`. The compatible alias is `extractor.realtime.region-level-downgrading`. Available since V2.0.13. | Boolean: true / false | No | false |
| mode.strict              | Determines the strictness when filtering data using time/ path/ database-name/ table-nameparameters:- true: ​​Strict filtering.​​ The system strictly filters captured data according to the given conditions, ensuring only matching data is selected.- false: ​​Non-strict filtering.​​ The system may include some extra data during filtering. Suitable for performance-sensitive scenarios to reduce CPU and I/O consumption.                                                                                                                                                                                                                                                                                                                                                                                                                                       | Boolean: true / false                                                  | No       | true           |
| mode.snapshot            | Determines the capture mode for time-series data, affecting the dataspecified in inclusion. Offers two modes:- true: ​​Static data capture.​​ Upon pipe startup, a one-time data snapshot is captured. ​​The pipe will automatically terminate (DROP PIPE SQL is executed automatically) after the snapshot data is fully consumed.​​- false: ​​Dynamic data capture.​​ In addition to capturing a snapshot upon startup, the pipe continuously captures subsequent data changes. The pipe runs continuously to handle the dynamic data stream.                                                                                                                                                                                                                                                                                                                          | Boolean: true / false                                                  | No       | false          |
| path                     | Can be specified when the user connects with sql_dialectset to tree. For upgraded user pipes, the default sql_dialectis tree. This parameter determines the capture scope for time-series data, affecting the dataspecified in inclusion, as well as some sequence-related metadata. Data is selected into the streaming pipe if its tree model path matches the specified path.  <br> Starting from version V2.0.8, this parameter supports specifying multiple exact paths in a single pipe, e.g., `'path'='root.test.d0.s1,root.test.d0.s2,root.test.d0.s3'`.                                                                                                                                                                                                                                                                                                         | String: IoTDB-standard tree path pattern, wildcards allowed            | No       | root.**        |
| start-time               | The start event time for synchronizing all data, including start-time	                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Long: [Long.MIN_VALUE, Long.MAX_VALUE]                                 | No       | Long.MIN_VALUE |
| end-time                 | The end event time for synchronizing all data, including end-time                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | Long: [Long.MIN_VALUE, Long.MAX_VALUE]                                 | No       | Long.MAX_VALUE |
| forwarding-pipe-requests | Whether to forward data written by other Pipes (usually data synchronization)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | Boolean: true /false                                                   | No       | true           |
| mods                     | Same as mods.enable, whether to send the MODS file for TSFile.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Boolean: true / false                                                  | No       | false          |
| skipIf                   | Which errors can be skipped? Currently only the insufficient privileges error.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | String:no-privileges                                                   | No       | no-privileges  |


### 5.2 sink parameter


#### iotdb-thrift-sink

| **Parameter**                            | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Value Range                                                  | Required | Default Value |
|:-----------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------| :----------------------------------------------------------- | :------- | :------------ |
| sink                                     | iotdb-thrift-sink or iotdb-thrift-async-sink                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | String: iotdb-thrift-sink or iotdb-thrift-async-sink         | Yes      | -             |
| node-urls                                | Data service endpoints of multiple DataNodes on the destination IoTDB (synchronization tasks cannot forward to their own service). IPv6 uses `[ipv6]:port`; separate multiple endpoints with commas. IPv6 is supported from V2.0.12. | String. Examples: `'127.0.0.1:6667,127.0.0.1:6668'`, `'[DN_IPV6_ADDRESS]:6667,[DN_IPV6_ADDRESS_2]:6667'` | Yes      | -             |
| user/username                            | Username for connecting to the target IoTDB. Must have appropriate permissions.                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | String                                                       | No       | root          |
| password                                 | Password for the username.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | String                                                       | No       | root          |
| batch.enable                             | Enables batch mode for log transmission to improve throughput and reduce IOPS.                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Boolean: true, false                                         | No       | true          |
| batch.max-delay-seconds                  | Maximum delay (in seconds) for batch transmission.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | Integer                                                      | No       | 1             |
| batch.max-delay-ms                       | Maximum delay (in ms) for batch transmission. (Available since v2.0.5)                                                                                          | Integer                                                                          | No       | 1             |
| batch.size-bytes                         | Maximum batch size (in bytes) for batch  transmission.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | Long                                                         | No       | 16*1024*1024  |
| compressor                               | The selected RPC compression algorithm. Multiple algorithms can be configured and will be adopted in sequence for each request.                                                                                                                                                                                                                                                                                                                                                                                                                             | String: snappy / gzip / lz4 / zstd / lzma2                   | No       | ""            |
| compressor.zstd.level                    | When the selected RPC compression algorithm is zstd, this parameter can be used to additionally configure the compression level of the zstd algorithm.                                                                                                                                                                                                                                                                                                                                                                                                      | Int: [-131072, 22]                                           | No       | 3             |
| rate-limit-bytes-per-second              | The maximum number of bytes allowed to be transmitted per second. The compressed bytes (such as after compression) are calculated. If it is less than 0, there is no limit.                                                                                                                                                                                                                                                                                                                                                                                 | Double:  [Double.MIN_VALUE, Double.MAX_VALUE]                | No       | -1            |
| load-tsfile-strategy                     | When synchronizing file data, ​​whether the receiver waits for the local load tsfile operation to complete before responding to the sender​​:<br>​​sync​​: Wait for the local load tsfile operation to complete before returning the response.<br>​​async​​: Do not wait for the local load tsfile operation to complete; return the response immediately.                                                                                                                                                                                                  | String: sync / async                                                             | No       | sync           |
| format                                   | The payload formats for data transmission include the following options:<br>  - hybrid: The format depends on what is passed from the processor (either tsfile or tablet), and the sink performs no conversion.<br> - tsfile: Data is forcibly converted to tsfile format before transmission. This is suitable for scenarios like data file backup.<br> - tablet: Data is forcibly converted to tsfile format before transmission. This is useful for data synchronization when the sender and receiver have incompatible data types (to minimize errors). | String: hybrid / tsfile / tablet                                                 | No       | hybrid |
| exception.data.convert-on-type-mismatch  | Whether to enable automatic conversion when data types mismatch on the sink side | Boolean: true / false | No | true |

**Region-level realtime downgrading companion settings**

When `source.realtime.region-level-downgrading=true` is used, explicitly set the following options in `WITH SINK` so the Sink preserves send order within each DataRegion.

|Parameter|Description|Value for this feature|
|---|---|---|
|`sink.serialize-by-region`|Preserves send order within a DataRegion and works with the Source-side ordering feature.|`true`|
|`sink.realtime-first`|Whether realtime data is sent first. Disable realtime-first delivery when using this feature.|`false`|

These options must be used together with the Source setting. Sink ordering options alone do not sort pending files at the Source. See the Region-Level Realtime Downgrading examples for complete configurations.

#### iotdb-thrift-ssl-sink

| **Parameter**                            | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Value Range                                                                      | Required | Default Value |
|:-----------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------|:---------| :------------ |
| sink                                     | iotdb-thrift-ssl-sink                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | String: iotdb-thrift-ssl-sink                                                    | Yes      | -             |
| node-urls                                | Data service endpoints of multiple DataNodes on the destination IoTDB (synchronization tasks cannot forward to their own service). IPv6 uses `[ipv6]:port`; separate multiple endpoints with commas; the destination certificate SAN must cover the actual connection address. IPv6 is supported from V2.0.12. | String. Examples: `'127.0.0.1:6667,127.0.0.1:6668'`, `'[DN_IPV6_ADDRESS]:6667,[DN_IPV6_ADDRESS_2]:6667'` | Yes      | -             |
| user/username                            | Username for connecting to the target IoTDB. Must have appropriate permissions.                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | String                                                                           | No       | root          |
| password                                 | Password for the username.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | String                                                                           | No       | root          |
| batch.enable                             | Enables batch mode for log transmission to improve throughput and reduce IOPS.                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Boolean: true, false                                                             | No       | true          |
| batch.max-delay-seconds                  | Maximum delay (in seconds) for batch transmission.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | Integer                                                                          | No       | 1             |
| batch.max-delay-ms                       | Maximum delay (in ms) for batch transmission. (Available since v2.0.5)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | Integer                                                                          | No       | 1             |
| batch.size-bytes                         | Maximum batch size (in bytes) for batch  transmission.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | Long                                                                             | No       | 16*1024*1024  |
| compressor                               | The selected RPC compression algorithm. Multiple algorithms can be configured and will be adopted in sequence for each request.                                                                                                                                                                                                                                                                                                                                                                                                                             | String: snappy / gzip / lz4 / zstd / lzma2                                       | No       | ""            |
| compressor.zstd.level                    | When the selected RPC compression algorithm is zstd, this parameter can be used to additionally configure the compression level of the zstd algorithm.                                                                                                                                                                                                                                                                                                                                                                                                      | Int: [-131072, 22]                                                               | No       | 3             |
| rate-limit-bytes-per-second              | Maximum bytes allowed per second for transmission (calculated after compression). Set to a value less than 0 for no limit.                                                                                                                                                                                                                                                                                                                                                                                                                                  | Double:  [Double.MIN_VALUE, Double.MAX_VALUE]                                    | No       | -1            |
| load-tsfile-strategy                     | When synchronizing file data, ​​whether the receiver waits for the local load tsfile operation to complete before responding to the sender​​:<br>​​sync​​: Wait for the local load tsfile operation to complete before returning the response.<br>​​async​​: Do not wait for the local load tsfile operation to complete; return the response immediately.                                                                                                                                                                                                  | String: sync / async                                                             | No       | sync           |
| ssl.trust-store-path                     | Path to the trust store certificate for SSL connection.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | String: 'pki/trusted' | Yes      | -             |
| ssl.trust-store-pwd                      | Password for the trust store certificate.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | String: 'root'                                                                          | Yes      | -             |
| format                                   | The payload formats for data transmission include the following options:<br>  - hybrid: The format depends on what is passed from the processor (either tsfile or tablet), and the sink performs no conversion.<br> - tsfile: Data is forcibly converted to tsfile format before transmission. This is suitable for scenarios like data file backup.<br> - tablet: Data is forcibly converted to tsfile format before transmission. This is useful for data synchronization when the sender and receiver have incompatible data types (to minimize errors). | String: hybrid / tsfile / tablet                                                 | No       | hybrid |
| exception.data.convert-on-type-mismatch  | Whether to enable automatic conversion when data types mismatch on the sink side                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | Boolean: true / false                                                            | No | true |
