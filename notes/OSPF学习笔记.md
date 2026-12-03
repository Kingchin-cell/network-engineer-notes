# OSPF 学习笔记

> 整理自 2026-12-03 的学习问答，覆盖 HCIA 阶段 OSPF 的核心概念、验收标准、命令输出解读与排障实例。

## 目录

- [第一部分：六个核心知识点](#第一部分六个核心知识点)
- [第二部分：三个验收标准](#第二部分三个验收标准)
- [第三部分：怎么读 display ospf lsdb](#第三部分怎么读-display-ospf-lsdb)
- [第四部分：怎么读 display ospf routing](#第四部分怎么读-display-ospf-routing)
- [第五部分：排障实例 — 认证不匹配](#第五部分排障实例--认证不匹配)

---

# 第一部分：六个核心知识点

## 1.1 链路状态 vs 距离矢量（本质区别）

### 一句话

```
距离矢量 = 听别人说（二手信息）
链路状态 = 自己看地图（一手信息）
```

### 详细对比

| 维度 | 距离矢量（RIP） | 链路状态（OSPF） |
|---|---|---|
| **知道什么** | 到每个目的地的「距离 + 方向」 | **全网拓扑图** |
| **信息从哪来** | 邻居告诉我的 | **自己收集**（每台都发 LSA） |
| **路由算法** | Bellman-Ford | **Dijkstra（SPF）** |
| **有没有环** | 有（需要水平分割、毒性逆转） | **无**（每台有完整地图） |
| **收敛速度** | 慢（30s+） | 快（秒级） |
| **CPU/内存** | 省 | 费 |
| **典型协议** | RIP、IGRP | OSPF、IS-IS |

### 为什么链路状态不会产生环路

```
链路状态 = 每台路由器都有完整地图
→ 算出来的最短路径树是唯一的
→ 不存在「互相指路」的环

距离矢量 = 只有邻居的说法
→ R1 说「到 X 走 R2」，R2 说「到 X 走 R1」
→ 形成环路（计数到无穷）
```

---

## 1.2 Hello 报文参数

### 完整字段

| 字段 | 作用 | 默认值 |
|---|---|---|
| **Router ID** | 发送者的 RID | — |
| **Area ID** | 所在区域 | 0.0.0.0 |
| **Hello Interval** | 发 Hello 的间隔 | 广播/P2P：**10s**；NBMA/P2MP：**30s** |
| **Router Dead Interval** | 多久没收到就认为邻居死 | 通常 **4 倍 Hello**：广播/P2P **40s**；NBMA/P2MP **120s** |
| **Neighbor** | 已看到的邻居 RID 列表 | — |
| **Priority** | DR 选举优先级 | **1** |
| **DR / BDR** | 当前 DR/BDR 的接口 IP | — |
| **Authentication** | 认证信息 | 无 |
| **Stub Area Flag** | 是否 Stub 区域 | 0 |
| **Network Mask** | 接口掩码（仅广播网） | — |

### 五项必须一致

```
Hello 报文里这五项必须两端一致，否则邻居建不起来（卡在 Down）：
① Hello Interval
② Dead Interval
③ Area ID
④ 认证（类型 + 密码）
⑤ Stub Area Flag
```

**这是「卡在 Down」的头号原因。**

### 验证命令

```bash
display ospf interface GigabitEthernet0/0/0
```

输出里关注：

```
Hello: 10s, Dead: 40s
Area: 0.0.0.0
```

---

## 1.3 邻居状态机（7 个状态）

```
Down ──→ Init ──→ 2-Way ──→ ExStart ──→ Exchange ──→ Loading ──→ Full
 │        │        │          │            │             │          │
初始    收到     双向确认   协商主从    交换DD摘要    请求LSA    完全同步
       Hello    （选DR）   （选Master）
```

| 状态 | 触发条件 | 报文 |
|---|---|---|
| **Down** | 初始状态，没收到任何 Hello | — |
| **Init** | 收到对方 Hello，但里面**没有我的 RID** | Hello |
| **2-Way** | 双方 Hello 里**都有对方** | Hello |
| **ExStart** | 开始协商主从（谁先发 DD） | DD（空） |
| **Exchange** | 正在交换 DD（数据库摘要） | DD |
| **Loading** | 请求缺失的 LSA | LSR / LSU / LSAck |
| **Full** | LSDB 完全一致 | — |

### ⚠️ 2-Way 的两种含义

**含义 A：正常（设计如此）**

```
广播网络：
  非 DR/BDR 之间就停在 2-Way
  这是正常的，不是故障

例：R1=DR, R2=BDR, R3=DROther, R4=DROther
  R3 ↔ R4  → 2-Way（正常）
  R3 ↔ R1  → Full
  R3 ↔ R2  → Full
```

**含义 B：异常（真故障）**

```
应该建 Full 却停在 2-Way
常见原因：
① 两端都配了 ospf dr-priority 0（都不参与选举 → 没有 DR）
② 网络类型不一致（一端 broadcast，一端 p2p）
③ 单向通信
```

---

## 1.4 DR / BDR 选举规则

### 选举顺序

```
第 1 轮：比 Priority（0-255，默认 1）
         ↓ 谁大谁赢
第 2 轮：Priority 相同时，比 Router ID（大的赢）
         ↓
第 3 轮：Priority = 0 的【不参与选举】
         ↓
结果：第 1 名 = DR，第 2 名 = BDR，其余 = DROther
```

### 三个关键特性

**① 无抢占**

```
DR 一旦选出：
  后来加入的高优先级路由器【抢不走】
  除非：DR 挂了 / 重启 OSPF 进程 / 重启设备
```

**② BDR 是备胎**

```
DR 挂了 → BDR 立刻接替（不用重新选举）
BDR 挂了 → 从 DROther 里重新选
```

**③ 每台路由器独立计算，但结果一致**

```
因为所有路由器看到的 Priority + RID 信息一样
→ 算出来的结果必然一样
```

### 验证命令

```bash
display ospf peer
```

输出：

```
Neighbor 2.2.2.2, State: Full, DR: 3.3.3.3, BDR: 4.4.4.4
```

---

## 1.5 网络类型对邻居建立的影响

| 类型 | 例子 | 选 DR？ | Hello | Dead |
|---|---|---|---|---|
| **Broadcast** | 以太网 | ✅ 选 | 10s | 40s |
| **P2P** | 串口（PPP/HDLC） | ❌ 不选 | 10s | 40s |
| **NBMA** | 帧中继 | ✅ 选 | 30s | 120s |
| **P2MP** | 手动配 | ❌ 不选 | 30s | 120s |

### 两端必须一致

```
R1 配 broadcast，R2 配 p2p
→ 行为不一致
→ 邻居可能卡在 2-Way 或 ExStart
```

典型现象：

```
broadcast 一端会选 DR
p2p 一端不选 DR
→ broadcast 端说「我是 DR」
→ p2p 端不认
→ 卡在 ExStart（协商主从失败）
```

### 解决方法

```bash
interface GigabitEthernet0/0/0
 ospf network-type broadcast      # 或 p2p / p2mp
```

---

## 1.6 OSPF 开销怎么算

### 华为的公式

```
Cost = 参考带宽 / 接口带宽

参考带宽默认 = 100 Mbps（bandwidth-reference 100）
结果 < 1 时，取 1
```

### 举例

| 接口带宽 | 计算 | Cost |
|---|---|---|
| 10 Mbps | 100 / 10 | **10** |
| 100 Mbps | 100 / 100 | **1** |
| 1 Gbps | 100 / 1000 = 0.1 | **1**（取整） |
| 10 Gbps | 100 / 10000 = 0.01 | **1**（取整） |

### ⚠️ 问题：GE 和 10GE 都是 1

```
1000M 和 10000M 的 Cost 都是 1
→ OSPF 分不出哪个更快
→ 可能选了慢的那条路
```

### 解决方法：改参考带宽

```bash
ospf 1
 bandwidth-reference 10000     # 改成 10 Gbps
```

改后：

| 带宽 | Cost |
|---|---|
| 10 Mbps | 1000 |
| 100 Mbps | 100 |
| 1 Gbps | 10 |
| 10 Gbps | 1 |

**⚠️ 全网所有路由器必须改成一样的带宽基准，否则 Cost 不可比。**

### 手动改接口 Cost

```bash
interface GigabitEthernet0/0/0
 ospf cost 20
```

### Loopback 的 Cost

```
Loopback 接口的 Cost 永远是 0（不参与转发，只是标识）
```

### 验证命令

```bash
display ospf interface
```

---

# 第二部分：三个验收标准

## 2.1 验收一：卡在 2-Way 和卡在 ExStart 各是什么情况

### 卡在 2-Way

**正常情况（不用管）**

```
广播网络上，DROther 之间就是 2-Way
```

判断方法：

```bash
display ospf peer
```

如果看到：

```
Neighbor 1.1.1.1  State: Full     ← 和 DR/BDR 是 Full
Neighbor 2.2.2.2  State: 2-Way    ← 和 DROther 是 2-Way
Neighbor 3.3.3.3  State: 2-Way
```

**→ 正常，不用处理。**

**异常情况（要排查）**

症状：所有邻居都是 2-Way，没有一个 Full。

原因 1：两端都配了 dr-priority 0

```bash
interface GE0/0/0
 ospf dr-priority 0        # 两端都配 0
```

结果：

```
没有 DR，没有 BDR
所有人都是 DROther
→ 全部卡在 2-Way
→ 永远到不了 Full
```

解决：

```bash
interface GE0/0/0
 ospf dr-priority 1
quit
reset ospf process
```

原因 2：网络类型不一致

```
R1: broadcast（会选 DR）
R2: p2p（不选 DR）
→ R1 说「我是 DR」，R2 说「我不需要 DR」
→ 行为冲突
```

原因 3：单向通信

```
R1 能收到 R2 的 Hello
R2 收不到 R1 的 Hello
→ R1 进 Init，R2 一直 Down
```

### 卡在 ExStart

**核心原因：MTU 不匹配**

原理：

```
ExStart 阶段：双方交换 DD 报文（数据库摘要）
DD 报文里有 MTU 字段

如果 R1 的 MTU = 1500，R2 的 MTU = 9000：
→ R1 发的 DD 报文超过 R2 的 MTU
→ 被丢弃
→ 永远卡在 ExStart
```

验证：

```bash
display interface GigabitEthernet0/0/0
```

看 `MTU: 1500`，两端必须一样。

解决：

```bash
# 方法 1：统一 MTU
interface GE0/0/0
 mtu 1500

# 方法 2：让 OSPF 忽略 MTU 检查（推荐）
interface GE0/0/0
 ospf mtu-ignore
```

其他 ExStart 原因：

```
① Router ID 冲突（两台 RID 相同）
② 认证配置不一致
③ 单向通信
```

### 两个状态的区分表

| 卡在 | 核心原因 | 验证命令 | 解决 |
|---|---|---|---|
| **2-Way** | 优先级都是 0；网络类型不一致 | `display ospf interface` | 改优先级；统一网络类型 |
| **ExStart** | **MTU 不匹配**；RID 冲突 | `display interface`；`display ospf brief` | 统一 MTU 或 `ospf mtu-ignore` |

---

## 2.2 验收二：手动推 DR / BDR

### 四步推理法

**步骤 1：收集信息**

```bash
display ospf interface    # 看 Priority
display ospf brief        # 看 Router ID
```

**步骤 2：列表排序**

以 4 台路由器为例：

| 路由器 | Priority | Router ID |
|---|---|---|
| R1 | 1 | 1.1.1.1 |
| R2 | 1 | 2.2.2.2 |
| R3 | 100 | 3.3.3.3 |
| R4 | 1 | 4.4.4.4 |

**步骤 3：按规则推理**

```
① 排除 Priority = 0 的（本题没有）

② 按 Priority 排序：
   R3(100) > R1(1) = R2(1) = R4(1)

③ Priority 最大的 → DR：
   R3 是 DR ✅

④ 剩下的按 Router ID 排序：
   R4(4.4.4.4) > R2(2.2.2.2) > R1(1.1.1.1)

⑤ Router ID 最大的 → BDR：
   R4 是 BDR ✅

⑥ 其余是 DROther：
   R1、R2 是 DROther
```

**步骤 4：验证**

```bash
display ospf peer
```

在 R1 上应该看到：

```
Neighbor 3.3.3.3, State: Full, DR: 3.3.3.3
Neighbor 4.4.4.4, State: Full, DR: 3.3.3.3, BDR: 4.4.4.4
Neighbor 2.2.2.2, State: 2-Way
```

### 三次练习实验

**实验 A：优先级不同**

```bash
interface GE0/0/0
 ospf dr-priority 100
# 预期：R1 是 DR
```

**实验 B：优先级相同**

```bash
# 所有都是 1
# 预期：RID 最大的当 DR，第二大的当 BDR
```

**实验 C：优先级都是 0**

```bash
# 所有都是 0
# 预期：没有 DR/BDR，全部卡在 2-Way
```

---

## 2.3 验收三：从邻居建立到路由收敛的完整过程

### 八步全流程

```
┌──────────────────────────────────────────────────────────┐
│ 第 1 步：发现邻居（Hello）                                │
│   R1 发 Hello（组播 224.0.0.5）                          │
│   R2 收到，把 R1 的 RID 加进自己的 Hello 的 Neighbor 字段 │
│   R1 收到 R2 的 Hello，看到自己的 RID                    │
│   → 状态：Down → Init → 2-Way                            │
└──────────────────────────────────────────────────────────┘
                          ↓
┌──────────────────────────────────────────────────────────┐
│ 第 2 步：选 DR / BDR（仅广播网络）                        │
│   比较 Priority → Router ID                              │
│   选出 DR、BDR                                           │
│   → DR/BDR 和所有人建 Full                               │
│   → DROther 之间停在 2-Way                               │
└──────────────────────────────────────────────────────────┘
                          ↓
┌──────────────────────────────────────────────────────────┐
│ 第 3 步：协商主从（ExStart）                              │
│   比较 Router ID                                         │
│   RID 大的当 Master，先发 DD                             │
│   → 状态：2-Way → ExStart                                │
└──────────────────────────────────────────────────────────┘
                          ↓
┌──────────────────────────────────────────────────────────┐
│ 第 4 步：交换 DD（Exchange）                              │
│   双方互发 DD 报文（LSDB 的摘要）                         │
│   DD 内容：LSA 的 Header（类型、LS ID、序列号）          │
│   → 对比出差异                                          │
│   → 状态：ExStart → Exchange                             │
└──────────────────────────────────────────────────────────┘
                          ↓
┌──────────────────────────────────────────────────────────┐
│ 第 5 步：请求缺失 LSA（Loading）                          │
│   R1 发现缺 LSA X → 发 LSR（请求）                      │
│   R2 收到 → 发 LSU（更新，含 LSA X）                    │
│   R1 收到 → 发 LSAck（确认）                            │
│   → 循环直到双方 LSDB 一致                               │
│   → 状态：Exchange → Loading                             │
└──────────────────────────────────────────────────────────┘
                          ↓
┌──────────────────────────────────────────────────────────┐
│ 第 6 步：LSDB 同步完成（Full）                            │
│   双方 LSDB 完全一致                                     │
│   → 状态：Loading → Full ✅                              │
└──────────────────────────────────────────────────────────┘
                          ↓
┌──────────────────────────────────────────────────────────┐
│ 第 7 步：SPF 计算                                        │
│   每台路由器独立执行：                                    │
│     ① 把自己当根                                        │
│     ② 用 LSDB 里的 LSA 拼出拓扑图                        │
│     ③ Dijkstra 算最短路径树（SPT）                       │
│     ④ 生成路由表                                        │
└──────────────────────────────────────────────────────────┘
                          ↓
┌──────────────────────────────────────────────────────────┐
│ 第 8 步：路由收敛                                        │
│   所有路由器的路由表都计算完毕                            │
│   → 收敛完成                                            │
│   → 数据可以正常转发                                     │
└──────────────────────────────────────────────────────────┘
```

### 收敛后的维护

| 事件 | 动作 |
|---|---|
| **每 10 秒** | 发 Hello（保持邻居） |
| **每 40 秒没收到 Hello** | 邻居判定 Down |
| **每 30 分钟** | LSA 刷新（防老化，LS Age 到 3600 秒失效） |
| **拓扑变化** | 变化的 LSA 立即泛洪 → 收到者重算 SPF |

### 拓扑变化时的收敛

```
第 1 步：检测到变化
  · 接口 Down → 立即感知
  · 或者邻居 40 秒没发 Hello

第 2 步：生成新 LSA
  变化的路由器生成新的 Type-1 LSA
  序列号 +1

第 3 步：泛洪
  把新 LSA 发给所有邻居
  邻居再转发（LSR/LSU/LSAck）

第 4 步：重算 SPF
  收到新 LSA 的路由器：
    · 如果变化影响拓扑 → 重算 SPF
    · 如果只是外部路由 → 部分重算

第 5 步：更新路由表
  SPF 算完 → 更新路由 → 转发恢复
```

### 完整时间线（小网络）

```
t=0.0s   R1 发第一个 Hello
t=0.1s   R2 收到，回 Hello
t=0.2s   双方进 2-Way
t=0.3s   选 DR/BDR
t=0.4s   进 ExStart，协商主从
t=0.5s   进 Exchange，交换 DD
t=0.6s   进 Loading，请求 LSA
t=0.7s   进 Full
t=0.8s   SPF 计算
t=1.0s   路由表生成，收敛完成
```

---

# 第三部分：怎么读 display ospf lsdb

## 3.1 先看表头（6 个字段）

```
Type      LinkState ID    AdvRouter          Age  Len   Sequence   Metric
 ↑            ↑              ↑                ↑    ↑      ↑          ↑
类型       标识什么       谁产生的          老化  长度   序列号      开销
```

| 字段 | 含义 | 关键点 |
|---|---|---|
| **Type** | LSA 类型 | Router(1) / Network(2) / Sum-Net(3) |
| **LinkState ID** | 这条 LSA 标识的**对象** | 看类型不同，含义不同 |
| **AdvRouter** | **谁**产生了这条 LSA | 永远的「作者」 |
| **Age** | 老化时间（秒） | 0-3600，到 3600 就失效 |
| **Len** | LSA 总长度（字节） | 能反推链路数 |
| **Sequence** | 序列号 | 越大越新 |
| **Metric** | 开销 | Type 1/2 固定值，Type 3 才有意义 |

### LinkState ID 的含义（因类型而异）

| LSA 类型 | LinkState ID 是什么 |
|---|---|
| **Router（1）** | 路由器的 **Router ID**（如 7.7.7.7） |
| **Network（2）** | **DR 的接口 IP**（如 10.10.30.1） |
| **Sum-Net（3）** | **被汇总的网段**（如 10.10.10.0） |

---

## 3.2 Len 长度能反推拓扑

### 公式

```
Type 1（Router LSA）：
  Len = 20（LSA 头）+ 4（固定字段）+ 12 × 链路数

Type 2（Network LSA）：
  Len = 20 + 4 + 4 × 路由器数

Type 3（Sum-Net LSA）：
  Len = 28（固定，没有额外内容）
```

### 验算（来自实验五）

| Router ID | Len | 链路数 |
|---|---|---|
| 7.7.7.7 | 60 | (60-24)/12 = **3 个链路** |
| 6.6.6.6 | 60 | **3 个链路** |
| 8.8.8.8 | 36 | (36-24)/12 = **1 个链路** |
| 5.5.5.5 | 48 | **2 个链路** |

对回拓扑：

| 路由器 | 在 area 0 的接口 | 链路数 | 匹配？ |
|---|---|---|---|
| **AR7 (7.7.7.7)** | GE0/0/0、GE0/0/1、Loopback0 | **3** | ✅ |
| **AR6 (6.6.6.6)** | GE0/0/0、GE0/0/1、GE0/0/2 | **3** | ✅ |
| **AR8 (8.8.8.8)** | GE0/0/0（只有这个在 area 0） | **1** | ✅ |
| **AR5 (5.5.5.5)** | GE0/0/1、GE0/0/2 | **2** | ✅ |

---

## 3.3 三类 LSA 逐条解读

### ① Router LSA（Type 1）— 「我是谁，我连了谁」

```
Router    7.7.7.7    7.7.7.7    298  60  8000000B   1
          ↑          ↑
      LinkState ID  AdvRouter（同一个人）
```

含义：

```
AR7（RID 7.7.7.7）说：
  「我在 area 0 有 3 个链路」
  （具体是哪些链路，要看 LSA 详情，不是这张汇总表）
```

- **Age = 298**：这条 LSA 已存在 298 秒（每 30 分钟刷新一次）
- **Sequence = 8000000B**：十六进制序列号，基数 0x80000001，越大越新
- **Metric = 1**：对 Type 1 固定为 1，**没有实际意义**

### ② Network LSA（Type 2）— 「这个广播网段上有谁」

```
Network   10.10.30.1   5.5.5.5   306  32  80000001   0
          ↑            ↑
      DR接口IP     DR的Router ID
```

含义：

```
AR5（5.5.5.5）作为 10.10.30.0/24 网段的 DR：
  「这个网段上有这些路由器：...」
```

对应关系（实验五）：

| LinkState ID | AdvRouter | 网段 | DR 是谁 |
|---|---|---|---|
| 10.10.30.1 | 5.5.5.5 | 10.10.30.0/24 | **AR5** |
| 10.10.40.2 | 7.7.7.7 | 10.10.40.0/24 | **AR7** |
| 10.10.60.2 | 8.8.8.8 | 10.10.60.0/24 | **AR8** |
| 10.10.50.2 | 7.7.7.7 | 10.10.50.0/24 | **AR7** |

DR 选举结果验证：

```
10.10.40.0/24：AR5(.1) vs AR7(.2)
  → 优先级相同（都 1）
  → RID 大的赢：7.7.7.7 > 5.5.5.5 → AR7 当 DR ✅

10.10.50.0/24：AR6(.1) vs AR7(.2)
  → 7.7.7.7 > 6.6.6.6 → AR7 当 DR ✅
```

### ③ Sum-Net LSA（Type 3）— ABR 替别的区域「代言」

```
Sum-Net   10.10.10.0   5.5.5.5   506  28  80000001   2
          ↑            ↑                            ↑
       被汇总网段   ABR的RID                    开销
```

含义：

```
AR5（ABR）对 area 0 说：
  「我这边（area 1）有 10.10.10.0/24 这个网段，
   从我这过去要 2 跳（Metric = 2）」
```

验算 Metric：

```
AR5 到 10.10.20.0/24：
  AR5 的 GE0/0/0 = 10.10.20.2（直连）
  → Metric 1 ✅

AR5 到 10.10.10.0/24：
  AR5 → AR4（10.10.20.0/24，开销 1）→ 10.10.10.0/24（开销 1）
  → 总 Metric 2 ✅
```

---

## 3.4 四步读 LSDB 法

**第 1 步：看有几个区域**

```
Area: 0.0.0.0    ← 骨干
Area: 0.0.0.1    ← 普通区域
```

**第 2 步：数 Router LSA（Type 1）有几个**

```
area 0 有 4 条 Router LSA
→ area 0 里有 4 台路由器
```

**第 3 步：数 Network LSA（Type 2）有几个**

```
area 0 有 4 条 Network LSA
→ area 0 里有 4 个广播网段
```

**第 4 步：看 Sum-Net（Type 3）谁通告的**

```
area 0 的 Type 3：
  · 5.5.5.5（AR5）→ 来自 area 1
  · 8.8.8.8（AR8）→ 来自 area 2

→ 说明有两个 ABR（AR5 和 AR8）
```

---

## 3.5 LSDB 和路由表的关系

```
LSDB（数据库）→ SPF 计算 → 路由表
  ↑                            ↑
原材料                     成品
```

验证：

```bash
display ip routing-table protocol ospf
```

---

## 3.6 练习：看 LSA 完整内容

```bash
display ospf lsdb router 5.5.5.5 verbose
```

会展开成：

```
Link ID    : 10.10.30.1      ← 链路另一端
Link Data  : 10.10.30.1      ← 本端接口 IP
Link Type  : TransNet        ← 传输网络（广播网）
Metric     : 1
```

---

# 第四部分：怎么读 display ospf routing

## 4.1 这张表是什么

| 命令 | 看的是什么 |
|---|---|
| `display ospf routing` | **OSPF 自己算出来的路由**（只有 OSPF 的） |
| `display ip routing-table` | **全局路由表**（直连 + 静态 + OSPF + 其他） |

OSPF 算完后，会把自己的路由交给全局路由表。

---

## 4.2 六个字段

```
Destination        Cost  Type       NextHop         AdvRouter       Area
    ↑               ↑     ↑           ↑                ↑             ↑
 目的网段          总开销 路由类型   下一跳          谁告诉我的     属于哪个区域
```

### Type 的四种含义

| Type | 含义 | 怎么来的 |
|---|---|---|
| **Transit** | 传输网络（广播网段） | 区域内的 Type 1/2 LSA |
| **Stub** | 末梢网络（没有其他路由器） | 区域内的 Type 1 LSA（Loopback、PC 网段） |
| **Inter-area** | 区域间路由 | Type 3 LSA（ABR 给的） |
| **ASE** | 外部路由 | Type 5 LSA（ASBR 引入的） |
| **NSSA** | NSSA 外部路由 | Type 7 LSA |

### NextHop 的两种情况

```
① 直连网段 → 显示【自己的接口 IP】（占位，不是真的下一跳）
② 非直连   → 显示【真正的下一跳】
```

---

## 4.3 逐条解读（实验五 AR5 的实际输出）

### 组 1：AR5 自己直连的网段（Cost 1）

```
10.10.20.0/24   1   Transit   10.10.20.2   5.5.5.5   0.0.0.1
10.10.30.0/24   1   Transit   10.10.30.1   5.5.5.5   0.0.0.0
10.10.40.0/24   1   Transit   10.10.40.1   5.5.5.5   0.0.0.0
```

含义：

```
AR5 的这三个接口直连这三个网段
Cost = 1（默认接口开销）
NextHop = 自己的接口 IP
AdvRouter = 自己（5.5.5.5）
```

注意 Area 字段：

- 10.10.20.0 → **Area 0.0.0.1**（GE0/0/0 在 area 1）
- 10.10.30.0 → **Area 0.0.0.0**（GE0/0/1 在 area 0）
- 10.10.40.0 → **Area 0.0.0.0**（GE0/0/2 在 area 0）

**✅ 印证了 AR5 是 ABR（跨两个区域）。**

### 组 2：区域内的「末梢」路由（Stub）

```
7.7.7.7/32      1   Stub      10.10.40.2   7.7.7.7   0.0.0.0
10.10.10.0/24   2   Stub      10.10.20.1   4.4.4.4   0.0.0.1
```

**7.7.7.7/32** = AR7 的 Loopback

```
AR5 → AR7（10.10.40.0/24，Cost 1）
    → 7.7.7.7/32（Cost 0，Loopback 不打开销）
总 Cost = 1
```

为什么是 Stub？因为 Loopback 是 /32，只有一个地址。

**10.10.10.0/24** = AR4 直连 PC4 的网段（area 1 内）

```
AR5 → AR4（10.10.20.0/24，Cost 1）
    → 10.10.10.0/24（Cost 1）
总 Cost = 2
```

`AdvRouter = 4.4.4.4`，`Area = 0.0.0.1`。

为什么不是 Inter-area？因为 AR5 也在 area 1 里，这是区域内路由。

### 组 3：等价多路径（ECMP）

```
10.10.50.0/24   2   Transit   10.10.40.2   7.7.7.7   0.0.0.0
10.10.50.0/24   2   Transit   10.10.30.2   7.7.7.7   0.0.0.0
```

同一个网段两行 = ECMP。

**路径 A（走 AR7）**：`AR5 → AR7（1）→ 10.10.50.0/24（1）= 2`，NextHop 10.10.40.2

**路径 B（走 AR6）**：`AR5 → AR6（1）→ 10.10.50.0/24（1）= 2`，NextHop 10.10.30.2

拓扑上是三角形（AR5-AR6-AR7），所以有两条等价路径。

验证：

```bash
display ip routing-table 10.10.50.0
```

会看到两条并存的 OSPF 路由。

华为默认最多 4 条等价路径：

```bash
ospf 1
 maximum load-balancing 8
```

### 组 4：区域间路由（Inter-area）

```
9.9.9.9/32        3   Inter-area 10.10.30.2   8.8.8.8   0.0.0.0
10.10.70.0/24     3   Inter-area 10.10.30.2   8.8.8.8   0.0.0.0
10.10.80.0/24     4   Inter-area 10.10.30.2   8.8.8.8   0.0.0.0
```

三条都通过 AR8（ABR）从 area 2 学来的。

共同路径前缀：

```
AR5 → AR6（10.10.30.0/24，Cost 1）
    → AR8（10.10.60.0/24，Cost 1）
```

Cost 计算：

| 目的地 | 后续路径 | 总 Cost |
|---|---|---|
| 9.9.9.9/32 | AR8 → AR9（1）→ 9.9.9.9/32（0） | **3** |
| 10.10.70.0/24 | AR8 → 10.10.70.0/24（1） | **3** |
| 10.10.80.0/24 | AR8 → AR9（1）→ 10.10.80.0/24（1） | **4** |

NextHop 都是 10.10.30.2（AR6 的接口），因为 AR5 到 area 2 的必经之路是 AR6。

### 组 5：10.10.60.0/24（Transit，Cost 2）

```
10.10.60.0/24   2   Transit   10.10.30.2   8.8.8.8   0.0.0.0
```

AR6-AR8 之间的网段（都在 area 0）。

```
AR5 → AR6（1）→ 10.10.60.0/24（1）= 2
```

为什么是 Transit 不是 Inter-area？因为在 area 0 内（区域内路由）。

---

## 4.4 最后一行统计

```
Total Nets: 11
Intra Area: 8   Inter Area: 3   ASE: 0   NSSA: 0
```

| 项 | 数量 | 说明 |
|---|---|---|
| **Total Nets** | 11 | 总共 11 条（10.10.50.0 占两行，算 2 条） |
| **Intra Area** | 8 | 区域内路由（Transit 6 + Stub 2） |
| **Inter Area** | 3 | 区域间路由（Inter-area 3） |
| **ASE** | 0 | 外部路由（没有 ASBR 引入外部路由） |
| **NSSA** | 0 | NSSA 外部路由（没有 NSSA 区域） |

---

## 4.5 OSPF 的路由优先级

```
Intra-area（区域内）> Inter-area（区域间）> ASE（外部）
```

这就是为什么 LSDB 里有 5 条 Sum-Net，但 routing table 只有 3 条 Inter-area（另外 2 条在 area 1 里已有区域内路由，优先选区域内的）。

---

## 4.6 用这张表排查问题

### 场景 1：某条路由学不到

```bash
display ospf routing
```

如果目的网段不在表里：

```
① 是不是别的区域？（要 ABR 用 Type 3 送过来）
② 对端有没有宣告？（对端的 network 命令）
③ 区域有没有打通？（ABR 是否直连骨干区域）
```

### 场景 2：Cost 不对

```bash
display ospf interface
```

如果某条链路 Cost 异常，说明接口带宽没识别对。

### 场景 3：路由绕远

看 NextHop 是不是「应该走的那条」。如果两条路径 Cost 一样但实际带宽不同：

```bash
interface GigabitEthernet0/0/0
 ospf cost 10
```

---

# 第五部分：排障实例 — 认证不匹配

## 5.1 现象

```
AR17（配了 MD5 认证）
AR18（没配认证）
→ 两台能 ping 通（直连）
→ 但 display ospf peer 显示没有邻居
```

---

## 5.2 抓包就能看出问题：68 字节 vs 84 字节

| No. | Source | Length | 说明 |
|---|---|---|---|
| 1 | 10.0.12.2 | **68** | Hello（无认证） |
| 2 | 10.0.12.1 | **84** | Hello（有 MD5 认证） |

### 长度差 = 16 字节 = MD5 认证摘要

计算：

```
无认证：
  PPP 头 4 + IP 头 20 + OSPF 头 24 + Hello 字段 20 = 68 字节 ✅

MD5 认证：
  68 + 16（MD5 摘要）= 84 字节 ✅
```

结论：

```
10.0.12.1（AR17）→ 84 字节 → 配了 MD5 认证
10.0.12.2（AR18）→ 68 字节 → 没配认证
```

---

## 5.3 为什么「还能通信」

### 关键：直连路由不依赖 OSPF

```
AR17 --- Serial4/0/0 --- 10.0.12.0/24 --- Serial4/0/0 --- AR18
```

两台路由器直连：

```
① 接口配了 IP
② 接口 UP
③ 直连路由自动生成（Direct）

→ 即使 OSPF 完全不工作
→ ping 10.0.12.x 照样通
```

验证：

```bash
display ip routing-table
```

会看到：

```
10.0.12.0/24  Direct  0  0  D  10.0.12.1  Serial4/0/0
                                ↑ 这是直连路由，不是 OSPF 学的
```

**所以「能通信」和「有邻居」是两回事：**

| 现象 | 依赖什么 | 结果 |
|---|---|---|
| **ping 通** | 直连路由 | ✅ 通 |
| **OSPF 邻居** | Hello 交换成功 | ❌ 不建 |

---

## 5.4 为什么没有邻居：认证不匹配

### OSPF 认证的检查逻辑

```
接收方收到 Hello，检查：
  ① 报文的认证类型 == 我配置的认证类型？
  ② 认证数据和我的匹配？

不匹配 → 直接丢弃，不回复
```

### 两端的情况

| 方向 | 发送方 | 接收方 | 结果 |
|---|---|---|---|
| AR17 → AR18 | 带 MD5 认证 | AR18 没配认证 | **丢弃**（认证类型不匹配：2 vs 0） |
| AR18 → AR17 | 不带认证 | AR17 配了认证 | **丢弃**（AR17 要求认证，来了个没认证的） |

**所以：双向都丢弃，谁也建不起邻居。**

**不是「只有 AR17 没邻居」，AR18 也不会认为 AR17 是邻居。**

---

## 5.5 验证方法

### ① 看认证配置

```bash
display ospf interface Serial4/0/0
```

有认证的一端：

```
Authentication: MD5
```

没认证的一端：

```
Authentication: None
```

### ② 看 OSPF 错误统计（关键）

```bash
display ospf error
```

会看到：

```
Authentication failure      : 12     ← 认证失败计数在涨
```

**这能证明：Hello 收到了，但认证检查失败，被丢弃了。**

### ③ 看 LSDB

```bash
display ospf lsdb
```

只会看到自己的 LSA，没有对方的。

---

## 5.6 怎么修

### 方案 A：两边都配认证（推荐，安全）

```bash
# AR17（已配）
interface Serial4/0/0
 ospf authentication-mode md5 1 cipher Huawei@123

# AR18（补配，参数必须完全一致）
interface Serial4/0/0
 ospf authentication-mode md5 1 cipher Huawei@123
```

**⚠️ 注意：Key ID 必须一样、密码必须一样、认证模式必须一样。**

### 方案 B：两边都不配认证（简单，实验环境够用）

```bash
interface Serial4/0/0
 undo ospf authentication-mode
```

配完后，等 40 秒（Dead 时间）或 `reset ospf process`，邻居就能建起来。

---

## 5.7 认证命令语法说明

```bash
ospf authentication-mode md5 1 huawei
```

VRP 解析为：

```
ospf authentication-mode md5 <KeyID> <password>
                              ↑      ↑
                              1     huawei（明文密码）
```

推荐规范写法：

```bash
# 明文密码（VRP 会提示不安全）
ospf authentication-mode md5 1 plain Huawei@123

# 密文密码（推荐）
ospf authentication-mode md5 1 cipher Huawei@123
```

`plain` / `cipher` 的区别：

```
plain  = 你输入的是明文，系统存的时候加密
cipher = 你输入的是密文，系统直接存
```

---

## 5.8 五种认证方式对比

| 模式 | 全名 | 安全性 | 说明 |
|---|---|---|---|
| `null` | 无认证 | 无 | 关闭认证 |
| `simple` | 简单认证（明文） | 低 | 密码明文传输，容易被抓包 |
| `md5` | MD5 摘要认证 | 中 | 密码不传输，只传摘要 |
| `hmac-md5` | HMAC-MD5 | 中高 | 加盐的 MD5 |
| `keychain` | 密钥链 | 高 | 支持密钥轮换 |

**实验用 `md5` 就够了，生产环境推荐 `hmac-md5` 或 `keychain`。**

---

# 附：一句话总结

```
① OSPF 是链路状态协议：每台路由器有完整地图，自己算最短路
② 五种报文：Hello / DD / LSR / LSU / LSAck
③ 七个状态：Down → Init → 2-Way → ExStart → Exchange → Loading → Full
④ 六种 LSA：1 我是谁 / 2 网段有谁 / 3 别区网段 / 4 ASBR在哪 / 5 外部 / 7 NSSA
⑤ DR 选举：优先级 → Router ID，无抢占
⑥ Cost = 参考带宽 / 接口带宽，GE 和 10GE 都是 1（要改基准）
⑦ 卡 2-Way：优先级都是 0 或网络类型不一致
⑧ 卡 ExStart：MTU 不匹配
⑨ 读 LSDB：LinkState ID 标识什么 / AdvRouter 谁说的 / Len 反推链路数
⑩ 读 routing：Transit/Stub/Inter-area/ASE，两行同网段 = ECMP
⑪ 直连 ping 通 ≠ OSPF 邻居通（两套机制）
⑫ 认证不匹配：双向丢弃，看 display ospf error 的计数
```
