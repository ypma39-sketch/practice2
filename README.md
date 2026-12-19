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
![屏幕截图1.png](./images/屏幕截图1.png)
## 三、实验原理
### 3.1 节点嵌入：Node2Vec
Node2Vec 通过带偏置的随机游走生成节点序列，再用 Skip-gram with Negative Sampling（SGNS）学习低维向量。核心是二阶随机游走转移权重：
- 若下一节点等于上一步节点：权重 1/p（返回上一步，Return）
- 若下一节点与上一步节点相连：权重 1（局部探索，BFS 倾向）
- 其他：权重 1/q（向外探索，DFS 倾向）
通过调整 p、q 可在同质性与结构性之间权衡。SGNS 对每条游走序列，以中心节点预测上下文节点，正样本更新 + 负样本采样更新输入/输出矩阵。
### 3.2 图遍历：广度优先搜索（BFS）
BFS 从给定起点出发，按层访问所有可达节点。用队列维护待访问节点，visited 集合去重，依次遍历出边邻居。BFS 可用于验证图连通性、层次结构及可达规模。
## 四、实验方法与过程
### 4.1 存储过程上传
在 Web 端“存储过程 → 新建”中配置：类型 py、版本 v1、执行时是否修改数据库选“否”。
上传两个文件：
ceshi_node2vec_5.py：Node2Vec 节点嵌入（全图随机采样起点 + 偏置游走 + SGNS 训练）
ceshi_BFS.py：BFS 遍历
