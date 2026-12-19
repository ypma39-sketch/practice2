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
查看数据的基本情况：
```
MATCH (n:person) RETURN count(n) AS 总人数;
MATCH ()-[r:email_send]->() RETURN count(r) AS 邮件通信边数;
MATCH (a:person)-[r:email_send]->(b:person)
RETURN a, r, b
LIMIT 200;
```
![111.png](./images/111.png)
![222.png](./images/222.png)
![333.png](./images/333.png)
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
- ceshi_node2vec_5.py：Node2Vec 节点嵌入（全图随机采样起点 + 偏置游走 + SGNS 训练）
```
# -*- coding: utf-8 -*-

# coding=gbk
import json
import random
import math

def Process(db, input):
    # 1. 解析输入参数（带默认值，支持按需调优）
    data = json.loads(input)
    p = float(data.get("p", 1.0))
    q = float(data.get("q", 1.0))
    walk_len = int(data.get("walk_len", 10))
    walks_per_start = int(data.get("num_walks", 5))
    max_starts = int(data.get("max_starts", 50))      # 方案2核心：从全图随机采样的起点数量
    vec_dim = int(data.get("vector_size", 64))
    epochs = int(data.get("epochs", 3))
    lr = float(data.get("learning_rate", 0.05))
    neg_samples = int(data.get("neg_samples", 5))
    window = int(data.get("window", 3))
    random.seed(42)

    # 2. 创建只读事务 & 邻居缓存
    txn = db.CreateReadTxn()
    neighbor_cache = {}

    def get_neighbors(vid):
        if vid not in neighbor_cache:
            # TuGraph 4.x 标准：精准获取顶点使用 GetVertex(vid)
            v = txn.GetVertexIterator(vid)
            nbrs = []
            if v.IsValid():
                eit = v.GetOutEdgeIterator()
                while eit.IsValid():
                    nbrs.append(eit.GetDst())
                    eit.Next()
            neighbor_cache[vid] = nbrs
        return neighbor_cache[vid]

    # 3. 方案2：自动获取全图顶点 ID 并随机采样起点
    all_vids = []
    it = txn.GetVertexIterator()
    while it.IsValid():
        all_vids.append(it.GetId())
        it.Next()
    
    if not all_vids:
        txn.Abort()
        return (True, "{}")

    # 随机采样起点（图较小时全量采样，较大时限制为 max_starts）
    start_nodes = random.sample(all_vids, min(len(all_vids), max_starts))

    # 4. Node2Vec 偏置随机游走核心逻辑
    def biased_walk(start_node, length):
        walk = [start_node]
        curr = start_node
        prev = start_node
        for _ in range(length - 1):
            nbrs = get_neighbors(curr)
            if not nbrs:
                break
            prev_nbrs_set = set(get_neighbors(prev))
            weights = []
            for n in nbrs:
                if n == prev:
                    weights.append(1.0 / p)      # Return
                elif n in prev_nbrs_set:
                    weights.append(1.0)          # In-Out (BFS倾向)
                else:
                    weights.append(1.0 / q)      # Explore (DFS倾向)
            total_w = sum(weights)
            probs = [w / total_w for w in weights]
            next_node = random.choices(nbrs, weights=probs, k=1)[0]
            walk.append(next_node)
            prev = curr
            curr = next_node
        return walk

    # 生成游走序列
    all_walks = []
    for s in start_nodes:
        for _ in range(walks_per_start):
            all_walks.append(biased_walk(s, walk_len))

    # 释放数据库事务（训练在内存中进行，无需锁）
    txn.Abort()

    # 5. 构建词表 & 初始化嵌入矩阵（纯 Python 实现）
    vocab = sorted(list(set(n for w in all_walks for n in w)))
    vid2idx = {vid: i for i, vid in enumerate(vocab)}
    vocab_size = len(vocab)
    if vocab_size == 0:
        return (True, "{}")

    #random.seed(42)
    W_in = [[random.gauss(0, 0.1) for _ in range(vec_dim)] for _ in range(vocab_size)]
    W_out = [[0.0] * vec_dim for _ in range(vocab_size)]
    neg_table = [random.randint(0, vocab_size - 1) for _ in range(vocab_size * max(neg_samples, 1))]

    def sigmoid(x):
        if x > 20: return 1.0
        if x < -20: return 0.0
        return 1.0 / (1.0 + math.exp(-x))

    # 6. Skip-gram with Negative Sampling (SGNS) 训练
    for epoch in range(epochs):
        cur_lr = lr * (1.0 - epoch / epochs)  # 线性学习率衰减
        for walk in all_walks:
            for i in range(len(walk)):
                center_idx = vid2idx[walk[i]]
                w = random.randint(1, window)
                # 动态上下文窗口
                for j in range(max(0, i - w), min(len(walk), i + w + 1)):
                    if i == j: continue
                    target_idx = vid2idx[walk[j]]

                    # 🔹 正样本更新
                    dot = sum(a*b for a, b in zip(W_in[center_idx], W_out[target_idx]))
                    sig = sigmoid(dot)
                    grad = (1.0 - sig) * cur_lr
                    old_in = W_in[center_idx][:]
                    for d in range(vec_dim):
                        W_in[center_idx][d] += grad * W_out[target_idx][d]
                        W_out[target_idx][d] += grad * old_in[d]

                    # 🔹 负样本更新
                    for _ in range(neg_samples):
                        neg_idx = neg_table[random.randint(0, len(neg_table)-1)]
                        if neg_idx == target_idx: continue
                        dot = sum(a*b for a, b in zip(W_in[center_idx], W_out[neg_idx]))
                        sig = sigmoid(dot)
                        grad = (0.0 - sig) * cur_lr
                        old_in = W_in[center_idx][:]
                        for d in range(vec_dim):
                            W_in[center_idx][d] += grad * W_out[neg_idx][d]
                            W_out[neg_idx][d] += grad * old_in[d]

    # 7. 提取最终向量并格式化输出
    embeddings = {}
    for vid, idx in vid2idx.items():
        embeddings[str(vid)] = [round(v, 4) for v in W_in[idx]]

    return (True, json.dumps(embeddings))
``` 

- ceshi_BFS.py：BFS 遍历
``` 
# coding=utf-8
import json

def Process(db, input):
    parsed_data = json.loads(input)
    # 兼容 times 或 start_vid，默认从 1 号节点开始
    start_vid = int(parsed_data.get("start_vid", parsed_data.get("times", 1)))

    txn = db.CreateReadTxn()
    visited = {start_vid}
    queue = [start_vid]
    bfs_order = []

    while queue:
        current_vid = queue.pop(0)
        bfs_order.append(current_vid)

        vertex = txn.GetVertexIterator(current_vid)
        if not vertex.IsValid():
            continue

        edge_it = vertex.GetOutEdgeIterator()
        while edge_it.IsValid():
            dst_vid = edge_it.GetDst()
            if dst_vid not in visited:
                visited.add(dst_vid)
                queue.append(dst_vid)
            edge_it.Next()

    txn.Abort()
    return (True, str(bfs_order))
```
### 4.2实验结果
- 节点嵌入
![node2vec.png](./images/node2vec.png)
- BFS
![bfs.png](./images/bfs.png)
