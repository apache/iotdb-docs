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

# CloudDM

## 1. Overview

[CloudDM](https://www.cdmgr.com/) is an open-source database development and management tool that supports MySQL, Oracle, PostgreSQL, and other databases. It provides a web-based interface with features including metadata browsing, SQL editing and execution, intelligent completion, access control, SQL review, and data masking.

CloudDM supports the IoTDB tree model, allowing you to browse metadata such as databases, devices, and measurements, and query and manage data using SQL.

## 2. Prerequisites

- CloudDM (>= V4.7.0) is installed and running. For installation instructions, see the [CloudDM Quick Start](https://github.com/ClouGence/open-cdm).
- IoTDB 2.x is installed and running. Download it from https://iotdb.apache.org/Download/.

## 3. Create a Connection

1. Open the Workspace, click Instances > New, and select Apache IoTDB, then click `Submit`.

![](/img/clouddm_tree_1_en.png)

2. Select a JDBC driver version compatible with the IoTDB server (`2.0.11` in this example). If the driver has not been downloaded, click `Download` first.
3. Enter the IoTDB connection address and port, username, and password. 
4. Click `Test Connection`, then click `Add DataSource` after the test succeeds.

![](/img/clouddm_tree_2_en.png)


## 4. Usage Guide

1. View Databases and Measurements

Open the SQL Query page and locate the newly added IoTDB instance in the left panel. Expand TREE to view the databases in the tree model.

![](/img/clouddm_tree_3_en.png)

Double-click a database to view the full paths of its time series, which include device and measurement names.

![](/img/clouddm_tree_4_en.png)

2. Query Data

Write a query in the SQL editor and click `Run` to view the data stored for the measurement.

![](/img/clouddm_tree_5_en.png)

3. Manage Measurements and Data

In the SQL editor, use DDL statements to create non-aligned or aligned time series. Use DML statements to insert data or delete data within a specified time range.

![](/img/clouddm_tree_6_en.png)

For syntax help, open the built-in SQL examples (`E`) to find examples for the relevant operation.

![](/img/clouddm_tree_7_en.png)

You can also use the built-in AI assistant to help write SQL.

![](/img/clouddm_tree_8_en.png)
