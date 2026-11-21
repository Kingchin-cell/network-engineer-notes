# W02 · VRP 基础操作

## 目标

- 熟悉 VRP 命令行的视图体系和配置管理
- 能盲敲常用命令，不再依赖教程
- 理解"运行配置"和"保存配置"的区别

## 学习内容

- 视图层级：用户视图 `<R1>` → 系统视图 `[R1]` → 接口视图 `[R1-GigabitEthernet0/0/0]`
- 命令补全（Tab）、帮助（`?`）、历史命令
- `display current-configuration` vs `display saved-configuration`
- 接口状态：物理 UP/DOWN 与协议 UP/DOWN 的区别

## 实验任务

- [ ] 两台路由器改名 R1 / R2，配 GE0/0/0 互连，ping 通
- [ ] **故意不 save 然后重启设备**，观察配置丢失 —— 这个坑必须自己踩一次
- [ ] 之后 save 再重启，验证配置还在
- [ ] 用 `display interface brief` 检查接口状态，人为 shutdown 一个口看变化

## 验证标准（达不到就重做）

- [ ] 盲敲 10 条常用命令（改名的、看配置的、保存的、看接口的）
- [ ] 能说清 `current-configuration` 和 `saved-configuration` 的区别与使用场景
- [ ] 接口 ping 不通时，能按"物理层 → 协议层 → IP 配置"的顺序排查

## 笔记

## 踩坑记录
