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

## 1. 功能简介

[CloudDM](https://www.cdmgr.com/) 是一款开源的数据库开发与管理工具，支持 MySQL、Oracle、PostgreSQL 等多种数据库，提供基于 Web 的数据库可视化访问界面，支持元数据浏览、SQL 编辑与执行、智能补全、权限控制、SQL 审核和数据脱敏等功能。

CloudDM 支持连接 IoTDB 表模型，可浏览数据库、表和列等元数据，并通过 SQL 查询和管理数据。

## 2. 前置条件

- 已安装并启动 CloudDM（>= V4.7.0）。安装说明参见 [CloudDM 快速开始](https://github.com/ClouGence/open-cdm/blob/main/docs/README.cn.md)
- 已安装并启动 IoTDB 2.x。下载地址：https://iotdb.apache.org/Download/

## 3. 创建连接

1. 进入工作台，点击 实例 > 新增，并选择 `Apache IoTDB`，点击`确定`。

![](/img/clouddm_tree_1.png)

2. 选择与 IoTDB 服务端兼容的 JDBC 驱动版本（本示例为 `2.0.11`）。如尚未下载驱动，可先点击`下载`。
3. 填写 IoTDB 的连接地址和端口、用户名及密码。
4. 点击`测试连接`。测试成功后，点击`新增数据源`。

![](/img/clouddm_tree_2.png)


## 4. 使用方式

1. 查看数据库和表结构

进入数据查询界面，在左侧可查看刚添加的 IoTDB 实例。点击 TABLE 可展开表模型下的数据库名称。

![](/img/clouddm_table_1.png)

双击某个数据库，可查看该数据库下的表和列信息。

![](/img/clouddm_table_2.png)

2. 查询数据

在 SQL 编辑器中编写查询语句，并点击`执行`，即可查看该表下存储的数据。

![](/img/clouddm_table_3.png)

3. 管理表结构和数据

在 SQL 编辑器中，可以通过 DDL 创建表或添加、删除列，也可以通过 DML 写入数据或按时间和标签条件删除记录等。

![](/img/clouddm_table_4.png)

如需语法帮助，可以借助内置 AI 助手编写 SQL。

![](/img/clouddm_table_5.png)
