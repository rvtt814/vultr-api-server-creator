# 用 Vultr API 创建服务器，比手动点点点爽多了

说真的，第一次看到 Vultr 控制台那堆选项的时候，我是懵的。

选地区、选套餐、选系统、关备份……每次创建一台新机器都要重复一遍这个流程。如果你只是偶尔用一次还好，但要是经常需要开机、销毁、再开机，这个过程就开始让人感到烦躁了。

后来有人跟我说：Vultr 有 API，把这些全自动化了。我当时的心情就是——怎么不早说。

这篇文章就是把 Vultr API 创建服务器这件事，从头到尾给你捋一遍。能跑代码的地方，代码直接贴上来。

---

## 为什么要用 API 而不是手动操作

不是说手动操作有什么问题。如果你只是偶尔部署个人项目，Web 界面已经够用了。

但有几种情况，API 的价值就体现出来了：

1. **批量创建**：需要同时在多个地区起机器，手动一台台来太慢
2. **自动化运维脚本**：CI/CD 流程里需要自动拉起测试环境，跑完就销毁
3. **避免重复劳动**：每次配置都一样，没必要每次手动选一遍
4. **控制备份行为**：Vultr 现在默认开启自动备份，用 API 创建可以直接在请求里写 `"backups": "disabled"`，省去点那个小得难受的复选框

Vultr API v2 遵循标准 RESTful 设计，请求格式统一，用 curl 就能玩，也可以配合 Python、PHP 等语言的客户端库使用。

---

## 第一步：获取你的 API Key

一切的起点都是 API Key。没有它，请求会直接被拒掉。

**获取方式：**

1. 登录你的 Vultr 账户（如果还没账号，👉 [先去注册，新用户有优惠活动](https://www.vultr.com/?ref=9738262-9J)）
2. 进入右上角账户菜单 → **API**
3. 点击 **Enable API**，然后会生成一串 API Key
4. **重要**：在下方 Access Control 部分，把你本机的 IP 地址加入白名单（或者允许全部 IPv4，测试阶段可以这样）

Key 只显示一次，记得存下来。

**把 Key 设为环境变量，后面的命令都会用到：**

bash
export VULTR_API_KEY="你的APIKey粘贴到这里"


---

## 第二步：查询可用的区域、套餐和系统

创建实例需要三个基础参数：**region（地区）**、**plan（套餐）**、**os_id（操作系统）**。这三个值不能凭感觉填，要先查。

### 查看可用地区

bash
curl "https://api.vultr.com/v2/regions" \
  -X GET \
  -H "Authorization: Bearer ${VULTR_API_KEY}"


返回数据里，每个地区有一个 `id` 字段，比如新加坡是 `sgp`，东京是 `nrt`，洛杉矶是 `lax`。面向中国用户，低延迟首选是新加坡、东京、首尔这几个亚洲节点。

### 查看可用套餐

bash
curl "https://api.vultr.com/v2/plans" \
  -X GET \
  -H "Authorization: Bearer ${VULTR_API_KEY}"


如果只想看高频套餐（High Frequency），可以加过滤参数：

bash
curl "https://api.vultr.com/v2/plans?type=vhf" \
  -X GET \
  -H "Authorization: Bearer ${VULTR_API_KEY}"


常见的套餐 ID 格式如：`vc2-1c-1gb`（1核1G普通计算）、`vhp-1c-1gb`（1核1G高频）。

### 查看操作系统

bash
curl "https://api.vultr.com/v2/os" \
  -X GET \
  -H "Authorization: Bearer ${VULTR_API_KEY}"


返回列表里每个系统有一个数字 `id`，比如 Debian 12 是 `2136`，Debian 13 是 `2625`，Ubuntu 系列也有对应的 ID。

---

## 第三步：用 curl 创建实例

三个参数都查到了，就可以直接发请求了。

### 基础创建命令

bash
curl "https://api.vultr.com/v2/instances" \
  -X POST \
  -H "Authorization: Bearer ${VULTR_API_KEY}" \
  -H "Content-Type: application/json" \
  --data '{
    "region": "sgp",
    "plan": "vc2-1c-1gb",
    "label": "my-server",
    "os_id": 2136
  }'


这条命令会在新加坡节点创建一台 1核1G、Debian 12 的 VPS。60 秒内完成部署，比手动点还快。

### 带更多配置的完整版

bash
curl "https://api.vultr.com/v2/instances" \
  -X POST \
  -H "Authorization: Bearer ${VULTR_API_KEY}" \
  -H "Content-Type: application/json" \
  --data '{
    "region": "sgp",
    "plan": "vhp-1c-1gb",
    "label": "my-prod-server",
    "os_id": 2136,
    "backups": "disabled",
    "enable_ipv6": true,
    "hostname": "myserver"
  }'


几个常用参数说明：

| 参数 | 说明 |
|------|------|
| `region` | 数据中心地区 ID |
| `plan` | 套餐 ID |
| `os_id` | 操作系统 ID |
| `label` | 实例标签，显示在控制台里 |
| `backups` | `enabled` 或 `disabled`，建议手动关掉节省费用 |
| `enable_ipv6` | 是否开启 IPv6 |
| `hostname` | 主机名 |
| `sshkey_id` | SSH Key ID 数组，提前上传的话可以直接免密登录 |
| `script_id` | 启动脚本 ID，可以在控制台预设自动化脚本 |

---

## 第四步：查询实例状态和 IP

创建完成后，用返回的 `instance id` 查询详情：

bash
curl "https://api.vultr.com/v2/instances/{instance-id}" \
  -X GET \
  -H "Authorization: Bearer ${VULTR_API_KEY}"


返回 JSON 里的 `main_ip` 字段就是你的服务器 IP。刚创建的时候部分字段还没出来，等一两分钟再查就好了。

---

## 用 Python 实现全自动化

如果你需要在脚本里集成，Python 的写法更简洁。需要先安装 `requests` 库：

bash
pip install requests


然后是完整的创建 + 获取 IP 脚本：

python
import time
import requests

api_key = "你的API_KEY"
url = "https://api.vultr.com/v2/instances"

headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

data = {
    "region": "sgp",
    "plan": "vc2-1c-1gb",
    "label": "auto-deploy",
    "os_id": 2136,
    "backups": "disabled"
}

# 创建实例
response = requests.post(url, json=data, headers=headers)
instance_id = response.json()['instance']['id']
print(f"实例创建成功，ID: {instance_id}")

# 等待初始化
time.sleep(60)

# 查询 IP
instance_url = f"{url}/{instance_id}"
instance_response = requests.get(instance_url, headers=headers)
ip_address = instance_response.json()['instance']['main_ip']
print(f"服务器 IP: {ip_address}")


这段脚本可以直接塞进你的部署流水线，或者配合 cron 定时任务做一些定期拉起的操作。

---

## Vultr 套餐价格对比（选对套餐才是关键）

用 API 创建服务器之前，你得先知道自己要选哪个套餐。Vultr 目前提供以下主要计算方案：

| 套餐类型 | 入门配置 | 月租价格 | 适合场景 | 购买链接 |
|---------|---------|---------|---------|---------|
| **Regular Performance** | 1vCPU / 1GB RAM / 32GB SSD / 1TB带宽 | **$5/月** | 个人项目、静态网站、测试环境 |  [立即选购](https://www.vultr.com/?ref=9738262-9J) |
| **High Performance** (AMD/Intel) | 1vCPU / 1GB RAM / 25GB NVMe / 2TB带宽 | **$6/月** | 动态网站、低延迟应用、现代工作负载 |  [立即选购](https://www.vultr.com/?ref=9738262-9J) |
| **High Frequency** | 1vCPU / 2GB RAM / 64GB NVMe / 2TB带宽 | **$12/月** | WordPress、游戏服务器、论坛 |  [立即选购](https://www.vultr.com/?ref=9738262-9J) |
| **Optimized Cloud Compute** | 2vCPU / 4GB RAM / NVMe / 独享资源 | **$28/月** | 生产环境、数据库、高负载应用 |  [立即选购](https://www.vultr.com/?ref=9738262-9J) |
| **VX1™ Cloud Compute**（2025新品） | 按实际用量计费，性价比极高 | **$43.80/月起** | 企业级工作负载、超大带宽需求 |  [立即选购](https://www.vultr.com/?ref=9738262-9J) |
| **Bare Metal CPU** | 专属物理机，无虚拟化 | **$120/月起** | 高流量电商、广告交换、数据库 |  [立即选购](https://www.vultr.com/?ref=9738262-9J) |
| **Cloud GPU** | NVIDIA/AMD 多种型号 | **按小时计费** | AI 训练、机器学习、HPC |  [立即选购](https://www.vultr.com/?ref=9738262-9J) |

> 小提示：最低 $2.50/月 的套餐只有 IPv6，不适合新手，建议至少选 $5/月 的普通版本。

VX1 是 Vultr 在 2025 年底推出的新系列，宣称比主流云厂商的同类套餐性价比高出最多 82%。按实际小时数计费，不像其他套餐封顶 672 小时，适合用量不固定的场景。

---

## API 速率限制，别忽视

Vultr API 有速率限制：每个 IP **每秒最多 30 次请求**。超过会返回 HTTP 429 状态码。

如果你的脚本里有批量操作，记得在请求之间加延迟，或者做好重试逻辑，不然批量创建到一半就会被限流。

Python 里加个简单的等待：

python
import time

for region in regions:
    create_instance(region)
    time.sleep(0.1)  # 每次请求间隔 100ms，防止触发限流


---

## 常见问题

**Q：API Key 生成后能改权限吗？**

可以。在控制台的 API 设置页面，可以随时调整 IP 白名单，也可以重新生成 Key。

**Q：用 API 创建的服务器和手动创建有什么区别？**

没有区别，最终效果完全一样。API 创建本质上就是自动化执行了你手动操作的所有步骤。

**Q：创建失败会不会扣钱？**

不会。Vultr 按实际运行时间计费，实例创建成功并开始运行后才开始计费，失败的请求不产生费用。

**Q：怎么删除实例？**

bash
curl "https://api.vultr.com/v2/instances/{instance-id}" \
  -X DELETE \
  -H "Authorization: Bearer ${VULTR_API_KEY}"


删除后立即停止计费，非常适合用完就删的测试场景。

---

## 新用户福利

如果你还没有 Vultr 账号，现在注册有机会获得最高 **$300** 的体验金（活动可能随时变动，以当时官网为准）。

👉 [点击这里注册 Vultr，领取新人福利](https://www.vultr.com/?ref=9738262-9J)

注册完绑定支付方式后，体验金会自动到账，有效期 30 天。Vultr 支持支付宝、微信支付、PayPal、信用卡等多种充值方式，对国内用户比较友好。

---

用 Vultr API 创建服务器，整个流程从查参数到拿到 IP，也就几分钟的事情。一旦把命令或脚本写好，以后每次创建就是一行命令的事，再也不用在 Web 界面里反复点来点去了。

去试试吧，用一次就回不去了。
