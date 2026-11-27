# filex-lang-zh-cn

## 这是什么

一个符合 FileX **语言包 App** 规范的 `filex-app.json`，为 FileX 提供「简体中文」语言选项。

## 校验

用 FileX 的 `scripts/i18n-validate.mjs`（catalogue 版本 0.61.3）：

```
[zh-cn] 11% translated - 854 of 7380 strings
errors: 0 (none) - warnings: 0 (none)
```

## 覆盖范围

当前覆盖到：

| 模块 | 条数 | 内容 |
| --- | --- | --- |
| toolbar | 15 | 工具栏：上传、新建文件夹、刷新、视图切换、密度 |
| ctx | 37 | 右键菜单：复制/剪切/粘贴/重命名/删除/移动/分享/标签 |
| drive | 14 | 新建菜单、搜索占位符、存储容量 |
| col / cols | 23 | 列头名称、列拖拽、排序、默认视图 |
| empty | 18 | 各页面空状态提示 |
| filter | 40 | 类型/大小/时间/所有者筛选 |
| shortcuts | 54 | 全部快捷键名称与设置项 |
| toast | 29 | 操作后的轻提示（含撤销） |
| modal | 37 | 各类确认弹窗 |
| destpicker | 29 | 复制/移动到目标选择器 |
| err | 21 | HTTP 状态码与错误提示 |
| dragout | 10 | 拖拽到桌面的进度 |
| nav / common | 175 | 导航菜单、通用按钮与状态词 |
| search / login / trash | 128 | 搜索、登录、回收站 |
| shares / myShares / versions | 89 | 分享、我的分享、版本历史 |
| 其余零散 | ~140 | 概览、个人资料、关于、安装引导、配额 |

剩余 6526 条（`conn` 连接说明 333、`access` 90、`viewer` 预览器 90、
`appPlugins` 368、`storages` 221、`permissions` 186 等）

## 术语

| 原文 | 译法 | 原文 | 译法 |
| --- | --- | --- | --- |
| Storage | 存储 | Purge | 彻底删除 |
| Share | 分享 | Revoke | 撤销 |
| Trash | 回收站 | Sign in / out | 登录 / 退出登录 |
| Quota | 配额 | Tenant | 租户 |
| Version | 版本 | Realm | 域 |
| Grant | 文件夹权限 | Retention | 保留期 |
| Replica | 副本 | Enabled / Disabled | 已启用 / 已禁用 |
| Vault | 保险库 | Draft | 草稿 |

不译项：`ETag`、`PIN`、`Bleve`、`MCP`、`Microsoft Store`、`Homebrew`、`filex`（品牌）、`filter.size.1to10` （纯数字区间）。

## 占位符

原样保留 `{n}` `{name}` `{count}` `{used}` `{col}` `{scope}` `{combo}` `{app}` `{tag}`。  
英文复数 `{n} file | {n} files` 合并为 `{n} 个文件`；  
中文没有单数复数区分，所以 `_one` 变体已删除。

## 使用（filex v0.61.3）

1. Admin Panel → Settings → Plugins → Apps
2. 点击 Install an app，选择GitHub repository. Repository填写 `daniuge233/filex-lang-zh-cn`. 按照提示继续。
3. **设置 → 语言** 里出现「简体中文」。
