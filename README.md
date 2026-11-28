# filex-lang-zh-cn

一个适用于 [FileX](https://github.com/BRF-Tech/filex) 的插件，为 FileX 提供「简体中文」语言选项。

翻译进度：35.5%（2492 / 7028）（FileX 计算为 33%）。

## 覆盖范围

| 模块 | 条数 | 内容 |
| --- | --- | --- |
| `conn` | 333 | 连接方式页：rclone / S3 / SFTP / WebDAV 挂载步骤与说明 |
| `server.error` | 267 | 接口报错信息 |
| `server.audit` | 233 | 审计日志动作名（如 `user.deleted`） |
| `permissions` | 186 | 权限项的勾选列表与说明 |
| `authProviders` | 185 | SSO / OIDC / LDAP 身份提供方配置表单 |
| `loginSecurity` | 150 | 登录限速、锁定阈值、IP 封禁 |
| `notifications` | 150 | 通知设置与事件类型 |
| `plugin` | 139 | 插件详情页 |
| `appStore` | 131 | 应用商店列表与详情 |
| `server.auth_provider` | 124 | 身份提供方的服务端文案 |
| `plugins` | 111 | 插件管理列表 |
| `replica` | 104 | 存储副本同步规则与状态 |
| `tools` | 94 | 维护工具（重建索引、清理等） |
| `appearance` | 85 | 主题、配色、默认外观 |
| `server.perm` | 75 | 服务端权限名 |
| `tenants` | 74 | 租户管理 |
| `templates` | 73 | 邮件与公开页 HTML 模板 |
| `server.assistant` | 69 | AI 助手服务端文案 |
| `external` | 68 | 外部服务（ONLYOFFICE / draw.io）配置 |
| `encryption` | 66 | 端到端加密规则与审批 |
| `tenantSelf` | 60 | 租户管理员看自己租户的设置 |
| `instanceSettings` | 60 | 实例级设置 |
| `defaultApps` | 55 | 各文件类型的默认打开应用 |
| `botProtection` | 55 | 验证码 / 防机器人 |
| `server.sync` | 55 | 同步的服务端文案 |
| `settings` | 54 | 全局设置 |
| `protection` | 51 | 回收站、版本、链接有效期、病毒扫描 |
| `pluginRequests` | 51 | 插件安装请求与审批 |
| `webhooks` | 51 | Webhook 配置 |
| `archive` | 43 | 压缩包创建/解压的前端文案 |
| `server.store_storage` | 40 | 应用商店的存储后端 |
| `ftype` | 39 | 文件类型名称（文档/图片/视频…） |
| `storeScreen` | 39 | 商店界面 |
| `assistantAdmin` | 38 | AI 助手管理页 |
| `server.install` | 36 | 安装引导的服务端文案 |
| `modal` | 35 | 通用弹窗 |
| `server.store` | 35 | 应用商店服务端 |
| `opc` | 34 | （未确认，待查） |
| `server.plugin_request` | 34 | 插件请求服务端 |
| `queue` | 34 | 后台队列 |

其余 103 个模块（约830条）为 `usage` `updates` `storageWatch` `tour` `tenancy` `branding` `demo` `archivesAdmin` `theme` 等项。

## 使用（filex v0.61.3）

1. Admin Panel → Settings → Plugins → Apps
2. 点击 Install an app，选择 GitHub repository. Repository 填写 `daniuge233/filex-lang-zh-cn`. 按照提示继续。
3. **设置 → 语言** 里出现「简体中文」。  

Copyright (C) daniuge233. Licensed Under [MIT License](https://github.com/daniuge233/filex-lang-zh-cn/blob/master/LICENSE).
