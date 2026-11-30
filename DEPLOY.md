# TickAlive Landing → Cloudflare Pages 部署指南

> 静态主页，零后端、零运维、全球 CDN 加速、免费 SSL。
> 决策：Git 连接自动部署 + NS 迁到 Cloudflare + CTA 暂用 demo 链接。

## 架构

```
GitHub 仓库 tickalive/site
   │  push 自动触发
   ▼
Cloudflare Pages（全球 CDN + 自动 HTTPS）
   │  tickalive.com NS 指向 CF
   ▼
访客 → 就近节点 → 静态 HTML
```

产品 demo（`demo.tickalive.com`）仍在原服务器 43.130.227.74，与本主页完全独立。

## 进度（2026-11-30 更新）

| 步骤 | 状态 |
|---|---|
| GitHub 组织 `tickalive` + 仓库 `site` | ✅ 完成 |
| 落地页 8 个文件推送到 `main` 分支 | ✅ 完成（API 直传，见下方说明） |
| Cloudflare 添加站点 + NS 迁移 | ⏳ 待用户操作 |
| Pages 项目 + 绑定 `tickalive.com` | ⏳ 待用户操作 |

仓库地址：https://github.com/tickalive/site （Public，分支 `main`，9 个 commit）

## 你需要操作的步骤（按顺序）

### 第 1 步：GitHub 推送 ✅ 已完成

仓库已建好，8 个文件已全部推送到 `main`。

**踩坑记录**（沙箱环境特有，供参考）：沙箱网络对 GitHub SSH（22/443）在握手阶段拦截、`git push` 经 HTTPS 返回 502，最终用 **GitHub REST API `PUT /contents/{file}`** 逐文件上传成功。若你有正常网络，直接 `git clone` → 改文件 → `git push` 即可。

仓库内容（纯静态，共 8 个文件）：

| 文件 | 用途 |
|---|---|
| `index.html` | 营销主页（按《影响力》六原则设计） |
| `style.css` | 法律页面共享样式 |
| `privacy.html` | 隐私政策（GDPR + CCPA/CPRA） |
| `terms.html` | 服务条款（授权范围、退款、责任限制） |
| `cookies.html` | Cookie 政策（仅 demo 的 PHPSESSID） |
| `DEPLOY.md` | 本部署指南 |
| `.gitignore` | 忽略系统文件 |
| `_headers` | 安全响应头 + 缓存策略 |

**上线前必须处理**：三个法律页面里共 28 处红色 `TODO` 是待你填的法定信息（实体名称/地址、适用法律、退款政策、处理者清单、国际传输依据等）。这些我不能替你编造。填完后建议由合资格律师按欧盟/英国/加州 reviewing 一遍再发布——文档顶部已注明"非法律意见"。

### 第 2 步：Cloudflare 添加站点 + 改 NS

1. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com/) → **Add a site** → 输入 `tickalive.com` → 选 Free 计划
2. CF 扫描现有 DNS 记录（此时可能为空，无所谓）→ 继续
3. CF 给出 **2 个 nameserver**（形如 `xxx.ns.cloudflare.com`）
4. 去**腾讯云域名控制台** → `tickalive.com` → **修改 DNS 服务器** → 改成 CF 给的这 2 个 NS → 保存
5. 回 CF 点 **Check nameservers**，等状态变 **Active**（几分钟~几小时）

### 第 3 步：创建 Pages 项目

1. CF Dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**
2. 授权 Cloudflare 访问 GitHub → 选 `tickalive/site` 仓库
3. 构建配置：
   - Framework preset: **None**
   - Build command: **留空**
   - Build output directory: **`/`**（根目录，index.html 就在根）
4. Save and Deploy → 得到 `https://site-xxx.pages.dev`（临时访问地址）

### 第 4 步：绑定自定义域名

1. Pages 项目 → **Custom domains** → **Set up a custom domain** → 输入 `tickalive.com`
2. CF 自动加 DNS 记录 + 签发证书（NS 已在 CF，全自动）
3. 顺手加 `www.tickalive.com` → 自动 301 到主域（Pages 支持）

### 第 5 步：验证

```bash
curl -sSI https://tickalive.com/          # 200 + cf-cache-status
curl -sSI http://tickalive.com/            # 301 → https
curl -sSI https://www.tickalive.com/       # 301 → 主域
dig tickalive.com NS                       # 显示 cloudflare.com 的 NS
```

## 后续更新

改完 `landing/index.html` → `git push` → CF Pages 自动重建部署（通常 1 分钟内全球生效）。

上架 Gumroad 后，把两处 CTA 从 demo 链接换成 `https://gumroad.com/l/tickalive` 再 push 即可。

## 修 bug 记录（2026-11-30 第二轮）

| 问题 | 原因 | 修复 |
|---|---|---|
| nav 的 "Get TickAlive" 按钮文字看不见 | `.nav-links a{color:var(--ink)}` 特异性(0-1-1) 高于 `.btn{color:#fff}`(0-1-0)，白字被深蓝覆盖成深底深字 | 加 `.nav-links a.btn{color:#fff}` 提特异性；按钮加 `nav-cta` 类 |
| CSS 分散在 index.html 内嵌 + style.css 两处 | 首页用 `<style>` 内嵌，法律页用外链 | 首页样式全部合并进 style.css（9599 B），首页删掉内嵌块改外链，index.html 从 19660 B 降到 11873 B |
| 中文注释 | CSS 里有 4 处中文段注释 | 全部删除（index.html + style.css 零中文注释） |
| inline style 散落 | 首页 5 处 `style="..."` | 抽成语义类 `.nav-cta`/`.btn-lg`/`.btn-block`/`.cta-spaced`/`.footer-links` 等 |

本地用 Playwright 渲染验证：nav 按钮 `color=rgb(255,255,255)` + `bg=rgb(26,43,74)`，白字深底清晰可见；法律页样式不受影响。线上 `www.tickalive.com` 已生效（index.html 11873 B、style.css 9599 B 与本地字节一致）。

## 注意事项

- **安全**：本次代推使用的 fine-grained PAT 曾在对话中明文出现，用完后请立即到 https://github.com/settings/personal-access-tokens **revoke**（CF Pages 连接 Git 时会重新授权，不受影响）。
- `_headers` 文件已配置安全响应头 + 首页缓存 1 小时，CF Pages 原生识别。
- 落地页无 JS、无外部字体、无第三方脚本 —— 满分 PageSpeed，符合"免运维"目标。
- NS 迁移期间 DNS 有短暂不生效窗口，建议避开业务高峰（当前 demo 在独立域名，不受影响）。
