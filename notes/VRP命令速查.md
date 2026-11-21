# VRP 命令速查

> 华为 VRP 系统常用命令。命令支持简写（`sys` = `system-view`）和 Tab 补全。

## 视图与基本操作

| 命令 | 作用 |
|---|---|
| `system-view` | 用户视图 `<R1>` → 系统视图 `[R1]` |
| `quit` | 返回上一级 |
| `return` / `Ctrl+Z` | 直接回用户视图 |
| `sysname R1` | 修改设备名 |
| `display current-configuration` | 查看当前运行配置 |
| `display saved-configuration` | 查看已保存配置 |
| `save` | 保存配置到存储 |
| `display version` | 查看版本信息 |

## 接口

| 命令 | 作用 |
|---|---|
| `display interface brief` | 所有接口状态一览 |
| `interface GigabitEthernet0/0/0` | 进入接口（简写 `int g0/0/0`） |
| `ip address 192.168.1.1 24` | 配 IP |
| `display ip interface brief` | 看接口 IP 与协议状态 |
| `shutdown` / `undo shutdown` | 关闭 / 开启接口 |

## VLAN（二层）

| 命令 | 作用 |
|---|---|
| `vlan 10` | 创建并进入 VLAN 10 |
| `port link-type access` | 设为接入口 |
| `port default vlan 10` | 接入口划入 VLAN 10 |
| `port link-type trunk` | 设为干道口 |
| `port trunk allow-pass vlan 10 20` | 允许 VLAN 通过（`all` 为全部） |
| `port trunk pvid vlan 10` | 修改 PVID |
| `display vlan` | 查看 VLAN 信息 |

## 三层交换（VLANIF）

| 命令 | 作用 |
|---|---|
| `interface Vlanif10` | 进入 VLAN 虚接口 |
| `ip address 192.168.10.254 24` | 配 VLAN 网关 |
| `display ip routing-table` | 查看路由表 |

## 链路聚合

| 命令 | 作用 |
|---|---|
| `interface Eth-Trunk1` | 创建聚合口 |
| `mode lacp-static` | 配为 LACP 模式 |
| `trunkport GigabitEthernet0/0/1` | 把物理口加入聚合组 |
| `display eth-trunk 1` | 查看聚合状态 |

## 静态路由

| 命令 | 作用 |
|---|---|
| `ip route-static 192.168.2.0 24 10.0.0.2` | 目的网段 + 下一跳 |
| `ip route-static 0.0.0.0 0 10.0.0.2` | 默认路由 |
| `ip route-static 192.168.2.0 24 10.0.0.2 preference 100` | 浮动静态（数值大优先级低） |

## OSPF

| 命令 | 作用 |
|---|---|
| `ospf 1 router-id 1.1.1.1` | 启动 OSPF 进程并指定 RID |
| `area 0` | 进入区域 0 |
| `network 192.168.1.0 0.0.0.255` | 宣告网段（注意是反掩码） |
| `display ospf peer brief` | 查看邻居 |
| `display ospf lsdb` | 查看链路状态数据库 |
| `display ospf routing` | 查看 OSPF 路由 |
| `display ospf interface` | 查看接口 OSPF 参数 |
| `ospf cost 10` | 接口下改开销 |

## ACL

| 命令 | 作用 |
|---|---|
| `acl 2000` | 基本 ACL（只匹配源 IP） |
| `acl 3000` | 高级 ACL（源/目的/端口） |
| `rule 5 permit source 192.168.1.0 0.0.0.255` | 基本 ACL 规则 |
| `rule 10 permit tcp source 192.168.1.0 0.0.0.255 destination-port eq 80` | 高级 ACL 规则 |
| `traffic-filter inbound acl 3000` | 接口下调用 ACL |
| `display acl 3000` | 查看 ACL |

## NAT

| 命令 | 作用 |
|---|---|
| `nat outbound 2000` | 出接口下做 Easy IP（配合基本 ACL） |
| `nat server protocol tcp global current-interface 80 inside 192.168.1.10 80` | 端口映射 |
| `display nat session all` | 查看 NAT 会话表 |

## DHCP

| 命令 | 作用 |
|---|---|
| `dhcp enable` | 全局开启 DHCP |
| `ip pool p1` | 创建地址池 |
| `network 192.168.10.0 mask 255.255.255.0` | 池网段 |
| `gateway-list 192.168.10.254` | 网关 |
| `dns-list 223.5.5.5` | DNS |
| `dhcp select global` | 接口下指定全局地址池 |
| `display ip pool` | 查看地址池使用情况 |

## 排障常用

| 命令 | 作用 |
|---|---|
| `ping -c 4 8.8.8.8` | 连通性测试 |
| `tracert 8.8.8.8` | 路径追踪 |
| `display mac-address` | MAC 地址表 |
| `display arp` | ARP 表 |
| `display port vlan` | 端口 VLAN 信息 |
| `reset counters interface` | 清接口计数（看丢包前先清） |
| `display interface GigabitEthernet0/0/0` | 看某接口详情（错误包、CRC） |
