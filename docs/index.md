# Tianji 计算巢部署文档

## 服务说明

Tianji 是一款 Apache-2.0 许可开源自托管的一体化数据洞察平台：把网站流量分析、可用性拨测、服务器状态监控、公开状态页、遥测与短链接集中在同一个控制台里，内置访客地图与 OpenAPI，适合独立开发者与中小团队私有化使用。

本计算巢服务采用单机 ECS 部署，ECS 镜像内已预置 Tianji、PostgreSQL 与 Docker Compose 运行环境；首次启动会自动执行数据库迁移。

访问入口为实例公网 IP 的 12345 端口，管理员用户名为 `admin`，初始随机口令在服务实例输出中查看。

## 计费说明

通过此服务模板构建服务不产生费用。用户部署服务实例时，资源费用主要涉及：

- ECS 实例规格（最低 2 vCPU、4 GiB 内存）
- 系统盘容量（模板固定 200 GiB ESSD）
- 公网带宽（模板固定 5 Mbps）

计费方式支持按量付费和包年包月，预估费用会在部署前实时展示。

## RAM账号所需权限

若使用 RAM 用户创建服务实例，需要在创建服务实例前为该 RAM 用户添加相应权限。

| 权限策略名称 | 备注 |
| --- | --- |
| AliyunECSFullAccess | 管理云服务器 ECS 的权限 |
| AliyunVPCFullAccess | 管理专有网络 VPC 的权限 |
| AliyunROSFullAccess | 管理资源编排 ROS 的权限 |
| AliyunComputeNestUserFullAccess | 管理计算巢服务用户侧资源的权限 |

## 服务实例部署流程

### 部署步骤

1. 打开计算巢服务实例创建页面，选择部署地域，填写实例规格、实例密码。公开访问地址为可选项，仅用于状态页与通知里的绝对外链。网络可选择新建 VPC，也可以选择已有的 VPC 与交换机。

   [部署链接](https://computenest.console.aliyun.com/service/instance/create/cn-hangzhou?type=user&ServiceId=service-115b48dd1ae34100b2de)

   ![创建服务实例](create-instance.png)

2. 确认询价明细后点击 **下一步：确认订单**，同意服务协议并点击 **立即创建**。

3. 等待服务实例部署完成。部署完成后，在服务实例详情页的 **输出** 区域查看 `tianji_12345_url` 访问地址、管理员用户名与 `AdminPassword`。

4. 用浏览器打开输出中的访问地址（`http://<实例公网IP>:12345`），使用用户名 `admin` 与输出中的管理员密码登录。

   ![Tianji 控制台](app.png)

## 首次使用说明

### 1. 登录与管理员口令

上游初始化脚本内置了 `admin/admin` 种子账号，部署脚本会在启动完成后立即把默认口令轮换为随机口令，并验证旧口令失效、新口令可登录。最终口令以服务实例输出的 `AdminPassword` 为准；如需修改，登录后在界面右上角的账户设置里操作。

### 2. 接入网站分析与拨测

在控制台新建网站（Website）即可拿到统计脚本，嵌入页面后开始收集访问数据；在「Monitor」中新建拨测任务，填写目标地址与检查间隔，即可定时探测可用性与响应时间。拨测与通知里的跳转链接会优先使用部署参数中的公开访问地址。

### 3. 服务器状态与状态页

在控制台生成服务器接入令牌，把官方 Agent 部署到被监控主机即可上报 CPU、内存、磁盘等指标；状态页（Status Page）用于对外展示服务可用性，可按需公开。

### 4. 注册与登录限流

注册开关 `ALLOW_REGISTER` 已固定为 `false`，注册接口在 OpenAPI 文档中不可见且不可调用。登录限流依赖 Redis，本部署未内置 Redis，因此与上游最小部署一致处于关闭状态；管理员口令为 32 位随机串，暴力破解在时间上不可行。如需开启限流，请自建 Redis 并在 `/opt/tianji/.env` 追加 `REDIS_URL` 后重启。

### 5. 数据持久化

全部业务数据保存在 PostgreSQL 中，数据库目录落盘在实例系统盘的 `/opt/tianji/db`，容器重启或重建不会丢数据；释放服务实例会连同系统盘一起删除，请提前自行备份该目录。

### 6. 修改运行参数

登录实例编辑 `/opt/tianji/.env`，然后执行：

```bash
cd /opt/tianji && docker compose up -d
```

## 参数说明

| 参数 | 说明 | 默认值 |
| --- | --- | --- |
| VpcOption | 网络类型，新建 VPC 或使用已有 VPC | NewVPC |
| VpcCidrBlock | 新建 VPC 的网段 | 192.168.0.0/16 |
| VSwitchCidrBlock | 新建交换机的网段 | 192.168.1.0/24 |
| EcsInstanceType | ECS 实例规格，最低 2 vCPU 4 GiB | 无 |
| InstancePassword | 实例登录密码 | 无 |
| PublicUrl | 公开访问地址（可选，用于状态页与通知外链） | 空 |
| PayType | 付费类型 | PostPaid |
| ZoneId | 可用区 | 无 |
| VpcId / VSwitchId | 已有 VPC 与交换机 ID（选择已有 VPC 时填写） | 空 |

## 输出说明

| 输出 | 说明 |
| --- | --- |
| tianji_12345_url | Tianji 访问地址（端口 12345） |
| AdminUsername | 管理员用户名（admin） |
| AdminPassword | 部署后轮换生成的随机管理员口令 |
| PasswordRotationNote | 默认口令轮换说明 |
| PublicUrlNote | 公开访问地址用途与修改方式 |
| RegisterNote | 注册开关说明 |
| RateLimitNote | 登录限流状态说明 |
| EgressNote | 出网行为说明 |
| DataPersistenceNote | 数据目录与备份说明 |
| NonOfficialNote | 社区版与上游关系说明 |
| LicenseNote | 开源许可与第三方组件说明 |
| InstanceSpecNote | 实例规格建议 |

## 安全与使用说明

- 访问地址为实例公网 IP 的 12345 端口，模板安全组只放行该端口；管理员口令为随机生成，请妥善保存。
- 实例只在你主动配置后才会对外发起请求，包括可用性拨测的目标地址、AI 网关调用的大模型端点、访客地图加载的外部地图瓦片；IP 归属地解析使用镜像内置 GeoLite2 离线库，无需出网。
- 注册默认关闭；如需开放自助注册，编辑 `/opt/tianji/.env` 将 `ALLOW_REGISTER` 改为 `true` 后重启容器，并自行评估开放注册带来的风险。
- 启用浏览器截图类拨测（Puppeteer）时内存占用会瞬时升高，建议选择 4 GiB 以上规格。
- 本服务为基于开源项目 Tianji 打包的社区版，与上游 msgbyte/tianji 无隶属或背书关系；服务图标为通用占位图标。上游代码适用 Apache-2.0，内置 zeromq 组件适用 MPL-2.0，GeoLite2 地理库由 MaxMind 提供（CC BY-SA 4.0）。

## 常见问题

**登录提示口令错误？**
用户名为 `admin`，口令以服务实例输出的 `AdminPassword` 为准；默认的 `admin/admin` 已在部署时被轮换失效。

**状态页或通知里的链接不对？**
部署参数 `PublicUrl` 用于生成绝对外链；留空不影响功能，后续可编辑 `/opt/tianji/.env` 中的 `PUBLIC_URL` 并重启容器修改。

**需要开放团队成员注册？**
注册默认关闭且注册接口不可调用。如需开放，编辑 `/opt/tianji/.env` 将 `ALLOW_REGISTER` 改为 `true` 后执行 `docker compose up -d`。

**首次部署等待时间较长？**
首次启动会先执行 Prisma 数据库迁移，之后重启会快很多；部署脚本已内置就绪检查与健康检查。

## 官方链接

- 官方仓库：https://github.com/msgbyte/tianji
- 官方文档：https://tianji.msgbyte.com/
- 许可证：Apache-2.0（内置 zeromq 为 MPL-2.0，GeoLite2 数据为 CC BY-SA 4.0）
