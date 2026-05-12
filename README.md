# DMIT 搭建教程完整指南：从购买VPS到部署V2Ray/建站全流程详解，哪个套餐最值？如何用优惠码省钱？（附洛杉矶/香港/东京全套餐对比表）

买 VPS 这件事，难的不是付款。难的是付完款之后，坐在黑框框终端前不知道下一步该干什么。

这篇文章就是为这种时候准备的。DMIT 搭建教程，从选套餐、下单、SSH 登录，到跑一键脚本搭代理或建站，一步一步说清楚。用不着翻十几篇碎片化帖子。

---

## DMIT 是什么？为什么值得用

DMIT 是一家成立于 2017 年的美籍华人 VPS 服务商，在美国洛杉矶（LAX）、中国香港（HKG）、日本东京（TYO）三个机房运营。它的核心竞争力很直接：CN2 GIA 精品线路 + AMD EPYC 高性能处理器 + 原生 IP。

说白了就是：国内访问快，不超售，跑分高。

全系搭载 AMD EPYC 系列处理器（最新 AN5 平台已上 EPYC 9005），算力大约是老款 Intel Xeon E5 的 4 到 6 倍。原生 IP 经实测可解锁 Netflix、TikTok 等主流流媒体，官方不做保证，但口碑一直不错。

支付方式也很友好。信用卡、PayPal、支付宝，三种都支持。

👉 [查看 DMIT 全部最新套餐与价格](https://www.dmit.io/aff.php?aff=18446)

---

## DMIT 套餐怎么选：三大系列一句话总结

DMIT 的套餐按线路质量分三档，搞清楚这三档，选套餐就不会踩坑。

**Premium（Pro 系列）**：三网 CN2 GIA 回程，电信联通移动都走高端线路，延迟最低、速度最稳，价格也最贵。电信用户首选。

**Eyeball（EB 系列）**：电信联通走 AS9929 精品线路，移动走 CMIN2 优化，比 Pro 便宜一些，联通和移动用户性价比更高。

**Tier 1（T1 系列）**：纯国际线路，没有专门针对中国大陆的优化，但流量足、带宽大，流量超量后不停机只限速，适合建站挂服务、跑国际流量。

---

## DMIT 全套餐对比表（基于官网 2026 年 4 月数据）

### 洛杉矶 LAX — Premium（Pro）系列 / AN4 平台

| 套餐 | CPU | 内存 | 硬盘 | 流量 | 带宽 | 价格 | 购买 |
|------|-----|------|------|------|------|------|------|
| TINY | 1核 | 2GB | 20GB SSD | 1000GB | 1Gbps | $88.88/年 |  [选此方案](https://www.dmit.io/aff.php?aff=18446&pid=237) |
| Pocket | 2核 | 2GB | 40GB SSD | 1500GB | 4Gbps | $159.98/年 |  [选此方案](https://www.dmit.io/aff.php?aff=18446&pid=238) |
| STARTER | 2核 | 2GB | 80GB SSD | 3000GB | 10Gbps | $29.90/月 |  [选此方案](https://www.dmit.io/aff.php?aff=18446&pid=239) |
| MINI | 4核 | 4GB | 80GB SSD | 5000GB | 10Gbps | $58.88/月 |  [选此方案](https://www.dmit.io/aff.php?aff=18446&pid=240) |
| MICRO | 4核 | 4GB | 160GB SSD | 7000GB | 10Gbps | $74.99/月 |  [选此方案](https://www.dmit.io/aff.php?aff=18446&pid=241) |
| MEDIUM | 6核 | 8GB | 160GB SSD | 15000GB | 10Gbps | $168.88/月 |  [选此方案](https://www.dmit.io/aff.php?aff=18446&pid=242) |
| LARGE | 8核 | 16GB | 320GB SSD | 25000GB | 10Gbps | $338.88/月 |  [选此方案](https://www.dmit.io/aff.php?aff=18446&pid=243) |
| GIANT | 12核 | 24GB | 640GB SSD | 50000GB | 10Gbps | $619.99/月 |  [选此方案](https://www.dmit.io/aff.php?aff=18446&pid=244) |

### 洛杉矶 LAX — Premium（Pro）系列 / AN5 平台（EPYC 9005）

| 套餐 | CPU | 内存 | 硬盘 | 流量 | 带宽 | 价格 | 购买 |
|------|-----|------|------|------|------|------|------|
| TINY | 1核 | 2GB | 20GB SSD | 1000GB | 1Gbps | $119.99/年 |  [选此方案](https://www.dmit.io/aff.php?aff=18446&pid=100) |
| Pocket | 2核 | 2GB | 40GB SSD | 1500GB | 4Gbps | $203.90/年 |  [选此方案](https://www.dmit.io/aff.php?aff=18446&pid=137) |
| STARTER | 2核 | 2GB | 80GB SSD | 3000GB | 10Gbps | $38.90/月 |  [选此方案](https://www.dmit.io/aff.php?aff=18446&pid=56) |
| MINI | 4核 | 4GB | 80GB SSD | 5000GB | 10Gbps | $76.90/月 |  [选此方案](https://www.dmit.io/aff.php?aff=18446&pid=58) |
| MICRO | 4核 | 4GB | 160GB SSD | 7000GB | 10Gbps | $99.90/月 |  [选此方案](https://www.dmit.io/aff.php?aff=18446&pid=81) |
| MEDIUM | 6核 | 8GB | 160GB SSD | 15000GB | 10Gbps | $219.90/月 |  [选此方案](https://www.dmit.io/aff.php?aff=18446&pid=82) |

### 洛杉矶 LAX — Eyeball（EB）系列 / AN4 平台

| 套餐 | CPU | 内存 | 硬盘 | 流量 | 带宽 | 价格 | 购买 |
|------|-----|------|------|------|------|------|------|
| TINY | 1核 | 2GB | 20GB SSD | 1500GB | 2Gbps | $88.88/年 |  [选此方案](https://www.dmit.io/aff.php?aff=18446&pid=245) |
| Pocket | 2核 | 2GB | 40GB SSD | 3000GB | 4Gbps | $159.98/年 |  [选此方案](https://www.dmit.io/aff.php?aff=18446&pid=246) |
| STARTER | 2核 | 2GB | 80GB SSD | 5000GB | 10Gbps | $29.90/月 |  [选此方案](https://www.dmit.io/aff.php?aff=18446&pid=247) |
| MINI | 4核 | 4GB | 80GB SSD | 10000GB | 10Gbps | $58.88/月 |  [选此方案](https://www.dmit.io/aff.php?aff=18446&pid=248) |
| MICRO | 4核 | 4GB | 160GB SSD | 14000GB | 10Gbps | $74.99/月 |  [选此方案](https://www.dmit.io/aff.php?aff=18446&pid=249) |
| MEDIUM | 6核 | 8GB | 160GB SSD | 30000GB | 10Gbps | $168.88/月 |  [选此方案](https://www.dmit.io/aff.php?aff=18446&pid=250) |
| LARGE | 8核 | 16GB | 320GB SSD | 50000GB | 10Gbps | $338.88/月 |  [选此方案](https://www.dmit.io/aff.php?aff=18446&pid=251) |
| GIANT | 12核 | 24GB | 640GB SSD | 100000GB | 10Gbps | $619.99/月 |  [选此方案](https://www.dmit.io/aff.php?aff=18446&pid=252) |

### 洛杉矶 LAX — Tier 1（T1）系列 / 入门年付款

| 套餐 | CPU | 内存 | 硬盘 | 流量 | 价格 | 购买 |
|------|-----|------|------|------|------|------|
| WEE | 1核 | 1GB | 20GB SSD | 1000GB | $36.90/年 |  [选此方案](https://www.dmit.io/aff.php?aff=18446&pid=71) |
| TINY | 1核 | 1GB | 20GB SSD | 2000GB | $6.90/月 |  [选此方案](https://www.dmit.io/aff.php?aff=18446&pid=116) |
| STARTER | 2核 | 2GB | 40GB SSD | 4000GB | $12.90/月 |  [选此方案](https://www.dmit.io/aff.php?aff=18446&pid=117) |
| MINI | 2核 | 4GB | 80GB SSD | 8000GB | $21.90/月 |  [选此方案](https://www.dmit.io/aff.php?aff=18446&pid=118) |
| MICRO | 4核 | 4GB | 120GB SSD | 16000GB | $32.90/月 |  [选此方案](https://www.dmit.io/aff.php?aff=18446&pid=119) |

### 香港 HKG — Premium（Pro）系列

| 套餐 | CPU | 内存 | 硬盘 | 流量 | 带宽 | 价格 | 购买 |
|------|-----|------|------|------|------|------|------|
| TINY | 1核 | 1GB | 20GB SSD | 500GB | 1Gbps | $39.90/月 |  [选此方案](https://www.dmit.io/aff.php?aff=18446&pid=123) |
| STARTER | 1核 | 2GB | 40GB SSD | 1000GB | 1Gbps | $79.90/月 |  [选此方案](https://www.dmit.io/aff.php?aff=18446&pid=124) |

> 香港 Pro 系列库存紧张，经常缺货。如果看中了，手快一点。

👉 [查看香港/东京全部可用套餐](https://www.dmit.io/aff.php?aff=18446)

---

## DMIT 搭建教程：从零开始的完整流程

买好了 VPS，下一步才是重点。DMIT 搭建教程的流程大致分为四个阶段。

### 第一步：注册账号并购买套餐

1. 打开 DMIT 官网，点击右上角 Register 注册账号
2. 填写邮箱和密码，地址信息不要求完全真实，但城市/州/邮编要保持逻辑一致
3. 进入 Pricing 页面选择套餐，推荐新手先选 LAX.T1 的 TINY（$6.90/月）试水
4. 选好配置后点击 Continue，进入购物车

有优惠码的话，在购物车页面找 **Apply Promo Code** 输入框，填入后点 Validate Code。价格会立即更新。

5. 点击 Checkout，选支付宝或 PayPal 完成付款

付款后几分钟内收到邮件，包含 VPS IP、SSH 端口等信息。

---

### 第二步：SSH 登录 VPS

DMIT 默认用 SSH 密钥登录，不是密码登录。这点新手容易懵。

购买完成后，在控制面板（Client Area → Services → 你的服务）找到 SSH 密钥下载入口。**密钥只能下载一次**，错过了就只能重新生成。

Windows 用户推荐用 **Xshell** 或 **MobaXterm**：新建会话 → 输入 IP 和端口 → 认证方式选"Public Key" → 选择下载好的私钥文件 → 连接。

Mac/Linux 用户直接终端：

bash
chmod 600 your_key.pem
ssh -i your_key.pem root@你的VPS_IP


看到命令行提示符，说明登录成功了。

---

### 第三步：系统初始化与 BBR 加速

刚上手建议先更新系统、开启 BBR 加速：

bash
# Debian/Ubuntu
apt update && apt upgrade -y

# 查看内核版本（4.9以上自带BBR）
uname -r

# 开启BBR
echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf
echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf
sysctl -p


BBR 对网速的改善在 DMIT 这种精品线路上提升明显，建议第一时间开启。

---

### 第四步：根据用途选择搭建方向

这里是 DMIT 搭建教程的核心部分，按用途分两条路。

---

## 用途一：搭建代理节点（V2Ray 一键脚本）

最省事的方式是用 **233boy** 的 V2Ray 一键脚本，支持 VMess、VLESS、Trojan、Hysteria2 等多种协议：

bash
bash <(wget -qO- -o- https://github.com/233boy/v2ray/raw/master/install.sh)


安装完成后输入 `v2ray` 进管理面板。常用操作：`v2ray add`（添加配置）、`v2ray info`（查看当前节点信息和二维码）。

安装一般在 15 秒内完成。完成后会自动生成一个 VMess-TCP 配置，复制 URL 到 V2rayN（Windows）或 V2rayNG（Android）就能用。

如果想要更强的流量伪装（避免被检测），推荐 **mack-a** 的八合一脚本，支持 VLESS+Reality+Vision 等更现代的方案：

bash
wget -P /root -N --no-check-certificate "https://raw.githubusercontent.com/mack-a/v2ray-agent/master/install.sh" && chmod 700 /root/install.sh && /root/install.sh


安装完成后用 `vasma` 命令管理。

DMIT 洛杉矶 Pro 套餐搭配 Reality 协议效果非常好，晚高峰期间延迟也控制得住。联通/移动用户用 LAX.EB 套餐，性价比更高。

👉 [以 $88.88/年 获取 LAX Pro CN2 GIA 节点](https://www.dmit.io/aff.php?aff=18446&pid=237)

---

## 用途二：建站（WordPress / Nginx+PHP）

建站用 DMIT 的 T1 系列就够了，流量大、不超售，国际路由也不差。

一条命令安装 LNMP 环境（Nginx + MySQL + PHP）：

bash
wget http://soft.vpser.net/lnmp/lnmp2.0.tar.gz -cO lnmp2.0.tar.gz && tar zxf lnmp2.0.tar.gz && cd lnmp2.0 && ./install.sh lnmp


按提示选择 PHP 版本（建议 PHP 8.1+）和 MySQL 版本，安装过程大概 20-30 分钟。

安装完成后，在 `/home/wwwroot/` 创建网站目录，用 `lnmp vhost add` 添加虚拟主机，再把域名解析到 VPS IP，就可以安装 WordPress 了。

需要 DDoS 防护的建站用户，优先考虑 **LAX.sPro 系列**，自带 Cloudflare Magic Transit 5Tbps 防护能力，被打也不怕。

---

## DMIT 优惠码整理（当前有效）

省钱的关键是用对优惠码，以下基于公开整理的有效优惠码：

`2025-XMAS-LAX-PRO-EB-10-OFF-RECURRING` — 适用于 LAX Pro/EB 任意套餐，10% 折扣 + 5% 返现，循环有效

`2025-T1-HI-GSL-NON-MONTHLY-30OFF` — 适用于 LAX/HKG T1.TINY 以上套餐，季付及以上享 7 折循环

`202510_HKG_TYO_T1_30OFF_RECURRING` — 适用于 HKG T1 & TYO T1（不含 WEE），季付及以上

使用方法：进购物车 → Apply Promo Code → 填入优惠码 → Validate Code → 看到折后价格 → 继续结账。

---

## 信任信号：退款政策与换 IP 政策

新用户最担心的两件事，DMIT 都给了正经解答。

**退款政策**：购买 3 天内、流量使用不超过 30GB，可申请全额退款（扣除支付网关手续费）。购买 30 天内，按剩余服务时间按比例退款。续费订单不在退款范围内。

**换 IP 政策**：Premium 和 Eyeball 系列，如果 IP 被封，每 15 天可以免费申请换一次。主动换 IP 则收费 $5/次。

从实际使用者在 VPSDeck、瓦力箱子等评测平台的反馈来看，DMIT 客服响应速度在海外 VPS 商家里属于中上游，有中文客服，工单沟通没什么语言障碍。

---

## 不同用户怎么选套餐

来个直接的对应关系，不绕弯：

**电信用户、对回国速度有要求** → 洛杉矶 LAX.Pro AN4 TINY，$88.88/年，CN2 GIA 三网回程，晚高峰表现稳

**联通/移动用户、预算有限** → 洛杉矶 LAX.EB AN4 TINY，同样 $88.88/年，CMIN2 优化，流量还更多（1500GB vs 1000GB）

**个人博客/轻量建站** → LAX.T1 WEE，$36.90/年，国际线路够用，流量超了只限速不停机

**面向中国大陆的中型项目** → LAX.EB STARTER，$29.90/月，2核 2GB，5000GB 流量，带宽 10Gbps

**香港低延迟需求** → HKG.Pro TINY，$39.90/月，CN2 GIA，延迟极低但库存时常缺货，看到有货就出手

---

## FAQ：DMIT 搭建常见问题

**Q：DMIT VPS 收到后登录不进去怎么办？**

A：DMIT 用的是 SSH 密钥登录，不是密码。去控制面板下载私钥文件，然后在 SSH 客户端里选"密钥登录"方式，指定你下载的 .pem 文件。密钥只能下载一次，如果忘了下载就在面板里重新生成一个。

**Q：DMIT 搭建 V2Ray 后速度慢，怎么优化？**

A：先检查有没有开 BBR 加速（`sysctl net.ipv4.tcp_congestion_control` 查看），没开的话按上面的命令开一下。另外检查协议选择：DMIT 的精品线路对 TCP 类协议表现很好，不必要套 WebSocket，直接 TCP 反而延迟更低。

**Q：DMIT Pro 和 Eyeball 系列对国内速度差多少？**

A：电信用户差异明显，Pro 系列三网 CN2 GIA 回程，电信体验最佳；Eyeball 系列电信走 AS9929，稍差但也是精品线路。联通和移动用户差别相对小，EB 系列的 CMIN2 优化对移动来说甚至比部分 Pro 更直接。

**Q：DMIT VPS 支持安装 Windows 系统吗？**

A：官方不提供 Windows 镜像，默认可选 Debian、Ubuntu、CentOS 等 Linux 发行版。可以通过 DD 脚本手动安装 Windows，但需要自行准备授权，官方也不提供技术支持。

**Q：DMIT 的 T1 系列流量用完会停机吗？**

A：不会停机，超量后自动切换到限速模式（LAX 限速 100Mbps，HKG/TYO 限速 50Mbps），等到下个月初流量重置后自动恢复正常速度。这个设计对建站用户很友好。

---

## 总结

DMIT 搭建教程的整体流程并不复杂，真正的门槛只在第一次 SSH 登录——搞清楚密钥登录这件事，后面的一键脚本都是几分钟的事。

选套餐的逻辑也很清晰：要速度选 Pro，要性价比选 EB，要流量选 T1。预算不够先从 T1.WEE 年付 $36.90 开始，跑通了再升级配置。

👉 [前往 DMIT 选择最适合你的套餐，领取当前最优惠价格](https://www.dmit.io/aff.php?aff=18446)
