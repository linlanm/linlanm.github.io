---
title: Cloudflare搭建导航页
date: 2026-12-04 23:51:53
tags:
- Cloudflare
categories:
- Cloudflare
---

1. **创建 KV 命名空间**：
    进入“*Workers KV*”，点击“*创建 KV 命名空间*”，输入空间名称，点击“*创建*”

2. **创建 Worker**：
    复制[链接内](https://github.com/lineagett/cf-workers-nav/blob/lineagett/workers.js)的代码，粘贴进 Worker 编辑器，点击"*部署*"。

3. **绑定 KV 命名空间**：
    进入 *Workers 和 Pages* → 选中你的 Worker 名称 
    1. 顶部标签找到 *Settings（设置）* 
    2. 往下滚动，找到 *Bindings（绑定）*（就是以前的变量 + KV 绑定放一起的地方） 
    3. 点 *Add binding（添加绑定）* 
    Binding type：选 *KV namespace* 
    Variable name：填 \`CARD_ORDER\`（代码里用的名字，必须一致） 
    KV namespace：下拉选择你提前建好的那个命名空间

4.  **配置环境变量 / 设置**：必填与选填的各项配置见下方表格。

#### 区分： 
*Environment variables* 是普通文本变量（密码这类）
*KV Namespace* 绑定就在 Bindings 列表单独添加，不再在 “变量” 标签里。

5.  **添加域名**：若需自定义域名，在 Worker 的「设置 → 域和路由」中添加自定义域或用 `*.workers.dev` 子域。

  

#### 环境变量说明

[](https://github.com/lineagett/cf-workers-nav/blob/lineagett/README.md#%E7%8E%AF%E5%A2%83%E5%8F%98%E9%87%8F%E8%AF%B4%E6%98%8E)

> 表中标记了「必填」与「可选」；未配置选填项时将使用默认值。

| 变量名 | 必填 | 说明 | 默认值 |
| --- | --- | --- | --- |
| `ADMIN_PASSWORD` | ✅ 必填 | 管理员登录密码，至少 **8 个字符** | 无 |
| `JWT_SECRET` | ✅ 必填 | 用于加密 Token 的密钥，建议为 **≥32 字符** 的随机字符串 | 无 |
| `DEFAULT_USER` | ⬜ 可选 | 默认用户标识 | `testUser` |
| `ALLOWED_ORIGINS` | ⬜ 可选 | 允许跨域访问的来源，多个用英文逗号分隔 | 空（不限制） |
| `ICON_API` | ⬜ 可选 | 图标API地址 | 已内置xinac |
| `PREFER_ICON_API` | ⬜ 可选 | 是否优先使用图标API | `true` |

> **注意（老版本升级提醒）：**
> 
> *   旧版本如果**未配置 `JWT_SECRET`**，或配置的 `JWT_SECRET` **小于 32 个字符**，必须重新配置一个 **≥32 字符** 的随机字符串，否则 Worker 会因配置校验失败（`JWT_SECRET 未配置或强度不足`）而无法正常工作。
> *   旧版本如果 **`ADMIN_PASSWORD` 小于 8 个字符**，请一并更新为**至少 8 个字符**的新密码，否则同样会触发配置校验失败。
> *   修改后需重新部署（或点击「保存并部署」）使配置生效。
> 

[原文链接](https://github.com/lineagett/cf-workers-nav)