# W03 · VLAN

## 目标

- 理解广播域问题，以及 VLAN 如何隔离
- 掌握 Access / Trunk 端口的报文处理差异
- 能用三层交换机实现 VLAN 间通信

## 学习内容

- 广播域与冲突域
- VLAN 标签（802.1Q）、PVID、tagged / untagged
- Access 口：进打标签、出剥标签
- Trunk 口：只允许列表内的 VLAN 通过
- Hybrid 口（华为特色，选学）
- VLANIF 三层接口

## 实验任务

- [ ] 一台交换机 + 4 台 PC，分 VLAN 10 / VLAN 20，验证同 VLAN 通、跨 VLAN 不通
- [ ] 两台交换机 + Trunk 互联，验证同 VLAN 跨交换机通信
- [ ] 三层交换机配 VLANIF，实现 VLAN 间路由
- [ ] 把 Trunk 的 allow-pass 列表故意配错，观察现象

## 验证标准

- [ ] 能口述 Access 口和 Trunk 口收/发报文各做什么处理
- [ ] "跨 VLAN 不通"时能列出至少 3 个可能原因并逐个验证
- [ ] 不看教程能独立配完三层交换的 VLAN 间路由

## 笔记

## 踩坑记录
