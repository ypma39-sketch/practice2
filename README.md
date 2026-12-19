# 基于 TuGraph 的邮件通信图数据分析实验报告
## 一、实验背景与数据集说明
本实验选用邮件通信网络数据集（Enron Email Network），数据集包含 1 类点、1 类边，节点代表脱敏后的安然公司内部员工；有向边代表两名员工之间存在邮件发送通信关系。数据集共包含 36692 个节点，183831 条边，数据源自司法公开的企业内部邮件记录，具备真实职场通信拓扑特征。核心数据文件为文本边列表，每行记录一条邮件通信关系。
- 点类型：person，36692 个节点
- 边类型：email_send，起点/终点：均为 person，共367662 条边
![data_import.png](./images/data_import.png)
## 二、实验环境与 TuGraph 部署
### 2.1 环境搭建
使用 Docker 运行 TuGraph 单机版 runtime 镜像（tugraph/tugraph-runtime-centos7:4.5.1），挂载本地数据目录与日志目录,登录web端```http://localhost:7070```
```
docker run -d -p 7070:7070 -p 7687:7687 -p 9090:9090 \
--name tugraph_demo \
-v D:\tugraph\tugraph_data:/var/lib/lgraph/data \
-v D:\tugraph\tugraph_log:/var/log/lgraph_log \
tugraph/tugraph-runtime-centos7:4.5.1 \
lgraph_server -d run --enable_plugin true
```
### 2.2 数据模型定义
在 Web 端“创建新项目”中创建点类型 person，主键 id（INT64），并建立唯一索引；创建边类型 email_send，起点和终点均为 person。
导入数据后，首页卡片显示 default 项目节点数 36692、边数 367662。
