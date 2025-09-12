 <h1 align="center">NebulaGraph Database</h1>
  <p align="center">
    <strong>English</strong> | <a href="README.md"><strong>Simplified Chinese</strong></a>
  </p>


## Table of Contents

- [Repository Introduction](#repository-introduction)
- [Prerequisites](#prerequisites)
- [Image Description](#image-description)
- [Get Help](#get-help)
- [How to Contribute](#how-to-contribute)

## Repository Introduction

[NebulaGraph](https://github.com/vesoft-inc/nebula) is an open-source, distributed, and scalable native graph database. It can handle ultra-large-scale datasets containing hundreds of billions of vertices and trillions of edges, and provides millisecond-level queries. This product is based on the Huawei Cloud EulerOS 2.0 64-bit system for Kunpeng servers, offering an out-of-the-box NebulaGraph database.

## Core Features

- **High Performance**: Adopts a distributed architecture and a deeply optimized storage engine (based on RocksDB), supporting millisecond-level queries. It excels particularly in handling multi-hop traversals and complex graph analysis tasks.
- **Flexible Data Model**: Stores data in a "vertex-edge-property" structure, supporting dynamic tags and properties to meet modeling needs of different business scenarios.
- **Scalability**: Handles data growth through horizontal scaling of nodes, supports cross-data center deployment, and ensures high availability and fault tolerance.
- **Query Language (nGQL)**: Provides a SQL-like graph query language that supports complex operations such as path queries and subgraph matching, with a concise syntax and rich functionality.

The open-source image product [**NebulaGraph Database**]() provided by this project comes pre-installed with NebulaGraph 3.5.0 and its related runtime environment, along with deployment templates. Refer to the user guide to easily start your efficient "out-of-the-box" experience.


> **System Requirements:**
> - CPU: 2vCPUs or higher
> - RAM: 4GB or larger
> - Disk: At least 40GB

## Prerequisites
[Register a Huawei account and activate Huawei Cloud](https://support.huaweicloud.com/usermanual-account/account_id_001.html)

## Image Description

| Image Specification                                                                                                       | Feature Description | Remarks |
|------------------------------------------------------------------------------------------------------------------------| --- | --- |
| [NebulaGraphd-3.5.0-kunpeng](https://github.com/Francolinuszhegu/nebulaGraphd-image/tree/NebulaGraphd-3.5.0-kunpeng) | Installed and deployed based on Kunpeng server + Huawei Cloud EulerOS 2.0 64bit |  |

## Get Help
- For more questions, you can contact us through [issue](https://github.com/HuaweiCloudDeveloper/nebulaGraphd-image/issues) or the service support of the specified product in the Huawei Cloud Marketplace.
- For other open-source images, please refer to [open-source-image-repos](https://github.com/HuaweiCloudDeveloper/open-source-image-repos)

## How to Contribute
- Fork this repository and submit a pull request
- Synchronously update README.md based on your open-source image information