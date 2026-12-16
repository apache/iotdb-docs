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

# WAL Import

## 1. Overview

The WAL import tool `import-wal.sh` (`import-wal.bat` on Windows) is located in the `tools` directory of the distribution package and is supported since V2.0.13. The tool re-imports the recoverable operations in WAL files or directories into the target IoTDB after the IoTDB service has recovered. For the table model, WALs can restore row, multi-row, and tablet writes, as well as the data in MemTable snapshots that has not been flushed to disk. When deleting in the table model, the tool queries the schema of the target table and tries to convert the deletion into SQL; the target database and tables must be prepared in advance.

WALs written with the ElasticStrategy or RoundRobinStrategy are not supported. Replaying them may fail.

The tool applies to the following scenarios:

- **WAL replay failure**: A DataNode cannot start normally because of a WAL replay error, corrupted files, or a blocked startup. You can move the problematic WALs out first, and import the data that was not yet flushed to disk after the service recovers.
- **Insufficient disk space**: WALs must be moved out temporarily to free disk space and restore the service, and the data that was not yet flushed to disk is imported after the service recovers.
- **Restore verification**: When you need to verify the WAL restore result, import into an isolated instance first, and then import into the production target after the result is confirmed.

## 2. Details

### 2.1 Parameters

| Short | Full Parameter | Description | Required | Default |
|---|---|---|---|---|
| `-f` | `--file` | A single `.wal` file or a WAL root directory. When a directory is specified, WAL files are searched recursively and grouped by the direct parent directory of each WAL file. | Yes | - |
| `-db` | `--database` | Target database of the table model. When omitted, the tool infers it separately from the direct parent directory name of each WAL file; **it must be specified when the database cannot be inferred.** Once specified, it applies to all import directories. | No | - |
| - | `--skip_db_confirmation` | Automatically accepts the database inferred from the WAL parent directory name; does not generate a name for a directory whose database cannot be inferred. | No | `false` |
| `-h` | `--host` | Target IoTDB host. | No | `127.0.0.1` |
| `-p` | `--port` | Target RPC port, in the range 1 to 65535. | No | `6667` |
| `-u` | `--username` | Target IoTDB username. | No | `root` |
| `-pw` | `--password` | Target IoTDB password. When omitted, it is entered through a hidden terminal prompt; it must be provided explicitly when there is no interactive terminal. | No | - |
| `-tn` | `--thread_num` | Number of parallel replay threads, which must be a positive integer. Different WAL directories can be processed in parallel, and the actual number of threads is min(thread_num, number of WAL directories); each thread uses an independent Session. | No | `1` |
| `-os` | `--on_success` | What to do with the source WALs after the whole batch finishes without errors. `none` keeps the source files; `delete` deletes only the WALs whose data operations were replayed completely, with no skipped data operation and no corrupted content. | No | `none` |
| - | `--on_delete` | Deletion policy for the tree model and the table model: `ask` asks for confirmation, `execute` executes, `skip` skips, and `terminate` terminates. In `ask` mode you can enter e/s/a/l/q, where a or l remembers the choice for subsequent deletions of the current model. | No | `ask` |
| - | `--on_object` | ObjectNode entry policy: `ask` asks for confirmation, `skip` skips, and `terminate` terminates; `execute` is not supported. | No | `ask` |
| - | `--on_unsupported` | Policy for unsupported operations, including table-model deletions that cannot be converted: `ask` asks for confirmation, `skip` skips, and `terminate` terminates. | No | `ask` |
| - | `--on_corrupted` | WAL file corruption policy. In `ask` mode you can skip the current file, skip all corrupted files in this import, or terminate; `skip` automatically skips the remaining content of the current corrupted file; `terminate` terminates the import. | No | `ask` |

Policy values are case-insensitive. `ask` only prompts when the corresponding entry is encountered; a non-interactive terminal, empty input, or invalid input terminates the import. An explicit policy takes precedence over the "all" choice remembered during the interaction. When running without an interactive terminal, provide the password explicitly and set non-interactive policies for the policy categories that may be encountered.

When `-db` is not specified, the tool asks whether to use the inferred database: enter y to confirm the current directory, or a to accept the database inferred for each of the following directories in this import. Use `--skip_db_confirmation` to skip the confirmation.

### 2.2 Command

```bash
# Linux: specify the target database explicitly
tools/import-wal.sh -f <wal-file-or-directory> -db <database> \
  [-h <host>] [-p <port>] [-u <username>] [-pw <password>] \
  [-tn <thread-num>] [-os <none|delete>] \
  [--on_delete <ask|execute|skip|terminate>] \
  [--on_object <ask|skip|terminate>] \
  [--on_unsupported <ask|skip|terminate>] \
  [--on_corrupted <ask|skip|terminate>]

# Windows: specify the target database explicitly
tools\windows\import-wal.bat -f <wal-file-or-directory> -db <database> ^
  [-h <host>] [-p <port>] [-u <username>] [-pw <password>] ^
  [-tn <thread-num>] [-os <none|delete>] ^
  [--on_delete <ask|execute|skip|terminate>] ^
  [--on_object <ask|skip|terminate>] ^
  [--on_unsupported <ask|skip|terminate>] ^
  [--on_corrupted <ask|skip|terminate>]

# Automatically accept the database inferred from the WAL parent directory name
tools/import-wal.sh -f <wal-directory> --skip_db_confirmation
```

### 2.3 Data Replay Notes

- When a directory is specified, the tool searches it recursively for WAL files. Files in the same directory are processed one by one in their recorded order; different directories can be processed in parallel, and the number of threads is controlled by `-tn`.
- The tool restores the supported writes and unflushed data from the WALs into the target tables. The target database and tables must be created in advance, and the columns and TAG definitions of the tables must match the WAL data.
- Deletion operations are executed only when the `--on_delete` policy allows them. The tool generates the corresponding delete statement from the target table structure; if it cannot be converted, the `--on_unsupported` policy decides whether to skip or terminate.
- When skipping is selected, a normal operation skips only the current operation, while a corrupted WAL skips the remaining content of that file; in both cases, the tool continues with the subsequent content. The tool counts skipped operations and separately summarizes corrupted files. Replayed data is not rolled back; WALs containing skipped operations or corrupted content are kept.
- If an error occurs or the import is terminated during the process, data already written to the target instance is not rolled back automatically, and the tool does not clean up the source WALs after success. After import, verify the data by database, table, time range, TAG, and business statistics.

### 2.4 Example

The following example uses a WAL copy generated by an independent table-model test database and table. The target database and table have been created in advance; test rows have been deleted and the query result confirmed empty before import, and the source WAL is kept. The example assumes the isolated WAL copy is located in `/data/wal-import-validation`. Replace the password placeholder with the actual password:

```bash
tools/import-wal.sh -f /data/wal-import-validation/table/codex_wal_import_tbl-34/_0-0-1.wal \
  -db codex_wal_import_tbl -h 127.0.0.1 -p 6667 -u root -pw <password> \
  -tn 1 -os none --on_delete skip --on_object skip \
  --on_unsupported skip --on_corrupted skip
```

The actual tool output:

```text
Progress: 1/1 WAL files completed, 143/143 bytes (100.0%), elapsed 0.2 s, rate 0.0 MB/s.
Replayed 1 operations from 1 WAL files; skipped 1 entries.
Import duration: 0.2 s; total size: 143 bytes; average rate: 0.0 MB/s.
```

After import, execute a query:

```sql
select * from codex_wal_import_tbl.wal_import_demo where time=1794500000000
```

The query result:

```text
+-----------------------------+-----+-----------+
| time| site|temperature|
+-----------------------------+-----+-----------+
|2026-11-13T00:13:20.000+08:00|north| 36.5|
+-----------------------------+-----+-----------+
Total line number = 1
```

The `skipped 1 entries` in the output means that one WAL entry was still skipped, so a successful import or 100% progress alone does not mean all entries were restored.
