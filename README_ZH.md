 <h1 align="center">NebulaGraphd图数据库</h1>
  <p align="center">
    <a href="README.md"><strong>English</strong></a> | <strong>简体中文</strong>
  </p>


## 目录

- [仓库简介](#项目介绍)
- [前置条件](#前置条件)
- [镜像说明](#镜像说明)
- [获取帮助](#获取帮助)
- [如何贡献](#如何贡献)

## 项目介绍

[NebulaGraph](https://github.com/vesoft-inc/nebula) 是一款开源的、分布式的、易扩展的原生图数据库，能够承载包含数千亿个点和数万亿条边的超大规模数据集，并且提供毫秒级查询。本商品基于鲲鹏服务器的Huawei Cloud EulerOS 2.0 64bit系统，提供开箱即用的NebulaGraphd图数据库。

## 核心特性

- **‌高性能‌：** 采用分布式架构和深度优化的存储引擎（基于RocksDB），支持毫秒级查询，尤其擅长处理多跳遍历和复杂图分析任务‌。
- **灵活的数据模型：** 以“点-边-属性”结构存储数据，支持动态标签（Tag）和属性（Property），适应不同业务场景的建模需求‌。
- **‌可扩展性：** 通过水平扩展节点应对数据增长，支持跨数据中心部署，确保高可用性和容错性‌。
- **‌查询语言（nGQL）：** 提供类似SQL的图查询语言，支持路径查询、子图匹配等复杂操作，语法简洁且功能丰富‌。

本项目提供的开源镜像商品 [**NebulaGraphd图数据库**]() 已预先安装3.5.0版本的NebulaGraphd及其相关运行环境，并提供部署模板。快来参照使用指南，轻松开启“开箱即用”的高效体验吧。


> **系统要求如下：**
> - CPU: 2vCPUs 或更高
> - RAM: 4GB 或更大
> - Disk: 至少 40GB

## 前置条件
[注册华为账号并开通华为云](https://support.huaweicloud.com/usermanual-account/account_id_001.html)

## 镜像说明

| 镜像规格                                                                                                           | 特性说明 | 备注 |
|----------------------------------------------------------------------------------------------------------------| --- | --- |
| [NebulaGraphd-3.5.0-kunpeng](https://github.com/Francolinuszhegu/nebulaGraphd-image/tree/NebulaGraphd-3.5.0-kunpeng) | 基于鲲鹏服务器 + Huawei Cloud EulerOS 2.0 64bit 安装部署 |  |

## 获取帮助
- 更多问题可通过 [issue](https://github.com/HuaweiCloudDeveloper/nebulaGraphd-image/issues) 或 华为云云商店指定商品的服务支持 与我们取得联系
- 其他开源镜像可看 [open-source-image-repos](https://github.com/HuaweiCloudDeveloper/open-source-image-repos)

## 如何贡献
- Fork 此存储库并提交合并请求
- 基于您的开源镜像信息同步更新 README.md