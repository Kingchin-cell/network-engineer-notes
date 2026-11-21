# W07 · OSPF 多区域与 ACL

## 目标

- 理解为什么要划分区域，以及 ABR / ASBR 的作用
- 掌握主要 LSA 类型
- 掌握 ACL 基本 / 高级用法

## 学习内容

- 单区域的问题：LSDB 过大、SPF 计算频繁、拓扑变化影响全网
- 区域类型：骨干区域 / 普通区域 / Stub / Totally Stub / NSSA
- ABR（区域边界路由器）、ASBR（自治系统边界路由器）
- LSA 类型：
  - Type 1（Router）— 每台路由器产生，本区域内泛洪
  - Type 2（Network）— DR 产生
  - Type 3（Summary）— ABR 产生，区域间
  - Type 4 / 5（ASBR Summary / External）— 外部路由
  - Type 7（NSSA 外部）
- ACL：基本 ACL（2000-2999，只匹配源）、高级 ACL（3000-3999，源/目的/端口）

## 实验任务

- [ ] 两个区域 + 一台 ABR，验证区域间路由（Type 3 LSA）
- [ ] 在 ASBR 上引入外部路由，观察 Type 5 LSA
- [ ] 配一个 Stub 区域，对比 LSDB 变化（少了哪些 LSA）
- [ ] 用高级 ACL 限制某网段访问某台服务器的某端口

## 验证标准

- [ ] 能说出 Type 1 / 2 / 3 / 5 分别由谁产生、作用范围多大
- [ ] 能解释 Stub 区域省掉了什么、代价是什么
- [ ] 能独立配出"允许 A 网段访问服务器 80 端口，拒绝其他"

## 笔记

## 踩坑记录
