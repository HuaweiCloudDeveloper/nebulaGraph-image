# NebulaGraphd部署指南

## ‌一、环境准备
### 系统配置
> -  服务器：鲲鹏服务器
> -  操作系统：Huawei Cloud EulerOS 2.0 64bit 
> - CPU: 2vCPUs 或更高
> - RAM: 4GB 或更大
> - Disk: 至少 40GrB

## ‌二、安装部署部署

### 1.安装docker
参考：[安装Docker](https://support.huaweicloud.com/bestpractice-hce/hce_bp_0002.html)

### 2.拉取官方镜像
```bash
docker pull vesoft/nebula-graphd:latest
docker pull vesoft/nebula-metad:latest
docker pull vesoft/nebula-storaged:latest
```

### 3.容器启动
```bash
docker run -d --name nebula-graphd -p 9669:9669 vesoft/nebula-graphd:latest
docker run -d --name nebula-metad -p 9559:9559 vesoft/nebula-metad:latest
docker run -d --name nebula-storaged -p 9779:9779 vesoft/nebula-storaged:latest
```
