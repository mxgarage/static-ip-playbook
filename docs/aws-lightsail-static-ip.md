# AWS Lightsail：采购 Linux VPS 并绑定静态公网 IPv4

## 先定需求（适用于任何区域）

- 确认现有实例和静态 IP 是否能复用。只有明确需要固定的云机房 IPv4 才创建；这不是住宅/ISP IP、托管代理，也不会自动改变客户端出口或赋予第三方账号资格。
- 确认账号、区域名称和代码、可用区约束、操作系统、数量、内存/磁盘、是否需要公网 IPv4、预算、流量额度和超额费。核对[区域支持](https://docs.aws.amazon.com/lightsail/latest/userguide/understanding-regions-and-availability-zones-in-amazon-lightsail.html)、[套餐规格](https://docs.aws.amazon.com/lightsail/latest/userguide/amazon-lightsail-bundles.html)、[定价及地区脚注](https://aws.amazon.com/lightsail/pricing/)，以登录后的表单为准。控制台 URL 的宿主区域不一定是资源部署地区。
- 区分三次选择：注册的 Free/Paid 是账号计费方式；Basic/Business Support+ 是支持计划；Lightsail Bundle 才是 VPS 套餐。长期运行不应依赖免费账号到期前的额度；不需要付费技术支持时用 Basic。用户自行选择账号计划、输入真实账单资料、完成身份验证和付款方式设置。若发码报错，用官方账号与账单支持，不从报错推断银行拒付，也不换填机房所在地。密码、验证码、卡号、证件、私钥仅在官方或本机安全界面使用，不截图、不记录、不提交仓库。

## Computer Use 操作路径

1. **打开正确浏览器。** 打开 [Lightsail 控制台](https://lightsail.aws.amazon.com/)，用已登录的真实浏览器窗口；macOS 可用 `open 'https://lightsail.aws.amazon.com/'`。用 `computer_use(action="list_windows")` 找到正确窗口，再 `capture`（`mode="som"`，必要时指定 `pid`、`window_id`）。不要把自动化浏览器当作已登录会话。看到登录、验证、付款或权限确认就暂停，由用户处理。
2. **先检查现有资源。** 左栏 **Instances** 和 **Networking → Static IPs** 分别检查实例和地址，核对区域、名称和绑定对象。上次提交超时或被打断，应先查列表再决定是否重试；不要因没有即时扣款而重复创建。
3. **启用区域（如果需要）。** **Instances → Create instance → Instance location → Change AWS Region and Availability Zone**，选择目标区域。若出现 **Region not enabled → Start opt-in**，这只会跳至 **AWS Console → 账号名 → Account → AWS Regions**。选择正确行，红色 **Disabled** 是状态；由用户点击 **Enable → Enable region**，等 **Enabled** 后返回创建页。[区域启用说明](https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-regions.html)。新区域可能尚在初始化；若表单报 `GetKeyPairs` 400/KMS，稍等后刷新一次，持续报错就把区域、操作、时间和 Request ID（若有）交给 AWS 支持。不要盲开 `kms:*`、另建 KMS 密钥或未经同意换区。
4. **选择实例。** 选 **Linux operating system**，不是会预装应用的 **Linux apps**；再选已确认的发行版。需公网 IPv4 时选 **Dual-stack / Public IPv4**，不是 IPv6-only。核对套餐、区域、数量和实例名称；仅需基础 VPS 时不加自动快照、额外磁盘、启动脚本或未要求的自定义密钥。读回选择项和费用；只要求代选时停在 **Create instance**，由用户提交；任何新建计费资源须有明确授权。提交后确认是该区域的正确实例，状态 **Running**，并核对可见的状态检查。
5. **分配并绑定。** 进入实例 **Networking → Create static IP**，或左栏 **Networking → Create static IP**。先核对目标区域和 **Attach to an instance** 中的实例，再命名并点 **Create**；不要先分配后忘记绑定。若已有可复用静态地址，选择绑定已有地址，不重复买。验证详情显示 **Static IP, Attached**、静态 IPv4 和目标实例。绑定会替换临时公网 IPv4；不是买下原临时地址。[AWS 静态 IP 文档](https://docs.aws.amazon.com/lightsail/latest/userguide/lightsail-create-static-ip.html)。
6. **验证并交付。** 给用户实际实例详情链接；本地私密档案可记录区域、实例、分配名称、静态 IPv4 和日期，公开文档仅用示例地址（如 `203.0.113.10`）。如果另有客户端切换请求，先备份旧配置，实际测目标应用的 IPv4/IPv6、路由与出站链，验证后再改启动检查或预期 IP。不要把控制台绑定等同于应用已经出站，也不要以新线路为由默认注销账号或更改系统全局代理。

操作方法：基于最新窗口快照按元素索引点击，界面变动后重新捕获；优先后台输入。捕获到 Chrome 翻译浮窗时，用准确窗口 ID 查真实页面。背景滚动若是方向键，可能改变已聚焦的单选项；改用 `PageDown`/`PageUp` 或拖可见滚动条，并按工具提示和授权使用前台。精确核对最终区域、套餐、数量后再提交。若页面不可见或工具不确认输入，先读回状态，不重复点击付费或绑定按钮。遇到密码、验证或付款表单，交给用户本人，不读取字段值。

## 计费、保留与优惠

- 资源详情页证明开通，不证明扣款。**Billing and Cost Management → Bills → 对应月份 → Amazon Lightsail** 看用量、预估和发票；**Payments → Transactions** 查实际付款。Lightsail 按小时、按月结算，实例套餐有月度上限；首月不足整月按实际时长算。新账期空表或 0.00 不能证明免费或开通失败。停机仍计费；附加资源、税和超额出站另算，预算提醒不是硬上限。
- Lightsail 的静态 IPv4 在绑定期间不额外收费；未绑定超过一小时可能按小时计费。正常跨月计费或停机重启不换静态地址；要更换主机，保留同一区域的分配、重新绑定，不要 **Delete/Release**。停止服务时核对残留的静态 IP、快照、额外盘和其他资源，用户批准后再清理。[计费 FAQ](https://docs.aws.amazon.com/lightsail/latest/userguide/amazon-lightsail-frequently-asked-questions-faq-billing-and-account-management.html)
- **Billing → Credits → Active credits → Applicable products** 核对余额、到期和可抵扣产品，再用账单确认是否实际抵扣。新客额度和 **Explore AWS → Earn AWS credits** 任务与邀请码不同；任务可能产生资源费用，先核对资格和清理要求。AWS 普通推广券通常只可在自己的账户兑换一次，不能转卖或转让；组织内授权共享另有规则。只有官方活动明确给出本人可分享的推荐链接、资格和奖励才作为推荐活动记录；不发布账户专属兑换码、账号数据或未经核实的收益。[优惠条款](https://aws.amazon.com/awscredits/) · [Free Tier FAQ](https://aws.amazon.com/free/free-tier-faqs/)

## 示例：马来西亚

Asia Pacific (Malaysia) `ap-southeast-5` → Amazon Linux 2023 → Dual-stack → 1 台 512 MB / 2 vCPU / 20 GB SSD、基础价 5 美元/月（税前）。核对当地流量脚注：示例套餐月额度为 0.5 TB，可计费超额出站 0.108 美元/GB；不要套用到别的区域。确认正确实例后再绑定同区域静态 IPv4。无附加产品、未超量、绑定期间，预计整月基础费为 5 美元（税前、抵扣前）。[区域超额定价](https://docs.aws.amazon.com/lightsail/latest/userguide/amazon-lightsail-faq-data-transfer-allowance.html)
