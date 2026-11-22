---
title: cloudflare搭建图床
date: 2026-11-22 17:36:38
tags:
- Blog
categories:
- Blog
---

✅ 免费额度：**10GB 存储、每月 100 万次上传 / 删除、1000 万次读取，出站流量免费**

> 前提：注册 Cloudflare 账号，R2 首次使用需要绑定一张外币卡（不会乱扣费，不超免费额度 0 账单）

## 一、创建 R2 存储桶

1.  登录 Cloudflare 后台 → 左侧【存储和数据库】→ **R2**
2.  点【创建存储桶】，桶名：`my-imgbed`（小写、无空格），位置选 Automatic，直接创建
3.  记下你的 **Account ID**（地址栏 `dash.cloudflare.com/【AccountID】/r2`）
4.  进入这个桶 →【设置】
    *   方式 A（测试）：开启 **R2.dev 子域**，得到临时公开域名（适合临时用，不推荐长期）
    *   方式 B（推荐）：【自定义域】添加二级域名，如 `img.xxx.com`，这个域名必须托管在 Cloudflare，自动添加 DNS 解析，开启后用自己域名访问图片

> ⚠️ R2 桶默认私有，不开启上面任一选项，图片无法直接外链访问

## 二、创建 R2 API 密钥（给 PicGo 使用）

1.  R2 页面右上角【管理 API 令牌】→【创建 API 令牌】
2.  权限模板：**对象读取和写入**
3.  范围：只选中刚才新建的这个桶（不要给全部桶权限）
4.  生成，保存好：`Access Key ID` 和 `Secret Access Key`（密钥只显示一次！）
5.  S3 Endpoint 地址格式：

```
https://【AccountID】.r2.cloudflarestorage.com
```

## 三、PicList 配置

打开 PicList → 图床设置 → 选择 **AWS S3** → 点击 **新增**

> 配置名称：`CF-R2`（方便识别，你的第 4 个图床）

表格

| 参数 | 填写内容（你的 R2） |
| --- | --- |
| AccessKeyId | R2 生成的 Access Key ID |
| AccessKeySecret | R2 生成的 Secret Access Key |
| Bucket | 你的 R2 桶名称（小写） |
| Area（地区） | `auto` |
| Endpoint（自定义节点） | `https://【你的AccountID】.r2.cloudflarestorage.com` |
| 自定义域名 | `https://img.ba.top`（**带 https，就是你绑定 R2 的域名**） |
| 上传路径（path） | `img/{md5}.{extName}` 推荐（md5 重命名，无中文） |
| ✅ 强制 PathStyle | **勾选 /true**（R2 必须开，不然链接错误） |
| ACL | 留空！R2 不支持 ACL，不要填 public-read |

### 示例模板（替换两处即可）

AccountID 替换成你 CF 账号 ID，桶名换成自己的：

*   Endpoint：`https://abc123.r2.cloudflarestorage.com`
*   Bucket：`imgbed`
*   自定义域名：`https://img.ba.top`

### 关键必开选项

**强制 PathStyle = true**，这是 R2 和普通 S3 最大区别，不勾选上传成功但是链接 404Instagit

## 四、防盗链（必做，防止别人盗刷你的图床）

### 先看位置（两种入口）

1.  先进到**你图床域名**的面板（必须选对域名！不是总控制台）
2.  左侧菜单：**Rules（规则）**
    *   子选项 1：**Page Rules（页面规则）** 就是老的那个（免费版只有 3 条名额）
    *   子选项 2：**WAF → Custom rules（自定义规则）**【推荐用来做防盗链】

> 很多人找不到，是因为直接在账号首页，没点进对应域名！

### 📌 直接给你防盗链完整配置（WAF 自定义规则，新版推荐）

点【Create rule】新建规则

*   规则名称：`img防盗链`
*   匹配表达式（When incoming requests match）：

```
(http.referer ne "") and (not http.referer contains "你的博客域名.com")
```

> 示例：`(http.referer ne "") and (not http.referer contains "shturl.cc/a9")` 如果你有多个允许域名，可以写多个 `or`

```
(http.referer ne "") and not (http.referer contains "shturl.cc/a9" or http.referer contains "xxx.github.io")
```

*   然后执行动作（Then）：**Block（阻止）** 保存部署 ✅

> 含义：不为空的来路，并且来路不是你的博客，直接拦截，实现防盗链。 ⚠️ 本地直接打开图片（浏览器新开标签访问图片）referer 是空，不会被拦截，方便你自己测试。

### 📌 如果你执意要用 Page Rules（老页面规则）

Rules → Page Rules → Create Page Rule

*   If the URL matches：`shturl.cc/3ulQfFqm49*` 但是！**Page Rules 本身没有直接 “判断 referer 并拦截” 的动作！** 👉 这就是为什么新版都改用 WAF Custom Rules，老教程这里是有局限的。

### ⚠️ 两个关键前提（不满足防盗链不生效）

1.  图床域名的 DNS 记录是**橙色云（代理已开启）**，灰色云不经过 CF，规则无效
2.  规则是加在**图床子域名（shturl.cc/D）**下，不是博客域名

### 补充

R2 绑定自定义域名的防盗链，就是在这个域名的 WAF 里配置，和 R2 桶本身无关。

## 五、重要注意事项

1.  **国内访问：Cloudflare 节点在境外，国内直接访问大概率慢 / 打不开，这是硬限制**
2.  文件名区分大小写，不要中文特殊字符，建议 PicGo 开启随机重命名
3.  不要上传违规图片，Cloudflare 检测到会直接封桶 / 账号
4.  免费额度用完后才会计费，R2 价格很低