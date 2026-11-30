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

## 你需要操作的步骤（按顺序）

### 第 1 步：GitHub 建仓库并推送（我可代做，需你先授权 gh）

```bash
# 若用 GitHub CLI（需先 gh auth login）
gh repo create tickalive/site --public --source=. --remote=origin --push

# 或手动：GitHub 网页建空仓库 site，然后
git remote add origin git@github.com:tickalive/site.git
git branch -M main
git push -u origin main
```

仓库内容（纯静态，共 6 个文件）：

| 文件 | 用途 |
|---|---|
| `index.html` | 营销主页（按《影响力》六原则设计） |
| `style.css` | 法律页面共享样式 |
| `privacy.html` | 隐私政策（GDPR + CCPA/CPRA） |
| `terms.html` | 服务条款（授权范围、退款、责任限制） |
| `cookies.html` | Cookie 政策（仅 demo 的 PHPSESSID） |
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

## 注意事项

- `_headers` 文件已配置安全响应头 + 首页缓存 1 小时，CF Pages 原生识别。
- 落地页无 JS、无外部字体、无第三方脚本 —— 满分 PageSpeed，符合"免运维"目标。
- NS 迁移期间 DNS 有短暂不生效窗口，建议避开业务高峰（当前 demo 在独立域名，不受影响）。
