# 🚀 免费部署网站指南

## 📁 你的 Demo 文件位置
```
/Users/xiaolideiphone/.openclaw/workspace/demo-site/index.html
```

---

## 🎯 方案一：Vercel（最推荐 ⭐）

### 方法 A：网页拖拽（最简单，无需命令行）

1. **访问** https://vercel.com
2. **登录** - 用 GitHub 账号一键登录
3. **点击** "Add New..." → "Project"
4. **选择** "Deploy from folder" 或者直接拖拽 `demo-site` 文件夹
5. **完成!** 你会得到一个 `https://xxx.vercel.app` 的免费域名

### 方法 B：使用 CLI（适合开发者）

```bash
# 1. 安装 Vercel CLI
npm install -g vercel

# 2. 进入项目目录
cd ~/.openclaw/workspace/demo-site

# 3. 登录
vercel login

# 4. 部署
vercel --prod
```

### ✅ Vercel 免费额度
- 无限次部署
- 100GB 带宽/月
- 自动 HTTPS
- 全球 CDN
- 自定义域名（免费）

---

## 🎯 方案二：Netlify（同样简单）

### 网页拖拽部署

1. **访问** https://app.netlify.com/drop
2. **拖拽** `demo-site` 文件夹到页面
3. **完成!** 获得 `https://xxx.netlify.app`

### ✅ Netlify 免费额度
- 100GB 带宽/月
- 自动 HTTPS
- 表单处理（100 次/月）
- 自定义域名

---

## 🎯 方案三：Cloudflare Pages（最慷慨）

1. **访问** https://pages.cloudflare.com
2. **登录** Cloudflare 账号（没有就注册）
3. **创建项目** → 直接上传或使用 GitHub
4. **完成!**

### ✅ Cloudflare Pages 免费额度
- **无限带宽** 🎉
- 无限请求
- 自动 HTTPS
- 全球 CDN

---

## 🎯 方案四：GitHub Pages（适合有 GitHub 账号）

1. **创建** 一个 GitHub 仓库，如 `my-website`
2. **上传** `index.html` 到仓库
3. **设置** → Pages → 选择 main 分支
4. **完成!** 获得 `https://你的用户名.github.io/my-website`

---

## 🔒 关于 HTTPS

以上所有平台都**自动提供 HTTPS 证书**，无需任何配置！
- 证书自动申请和续期
- 强制 HTTPS 重定向
- 完全免费

---

## 💡 自定义域名（可选）

如果你想要自己的域名（如 `xiaoya.com`）：

1. **购买域名** - 阿里云/腾讯云/Namecheap (~60 元/年)
2. **在 Vercel/Netlify 中添加自定义域名**
3. **按提示配置 DNS**
4. **自动 HTTPS 证书**

---

## 📊 平台对比

| 平台 | 带宽 | 特点 | 推荐场景 |
|------|------|------|----------|
| Vercel | 100GB/月 | 最简单，速度快 | 个人项目 ⭐ |
| Netlify | 100GB/月 | 功能丰富 | 带表单的网站 |
| Cloudflare | 无限 | 带宽最大 | 高流量网站 |
| GitHub Pages | 100GB/月 | 与代码集成 | 技术博客 |

---

## 🎬 快速开始（5 分钟）

```bash
# 1. 打开浏览器访问 https://vercel.com
# 2. 用 GitHub 账号登录
# 3. 拖拽 demo-site 文件夹
# 4. 获得你的 https://xxx.vercel.app 链接
# 5. 分享给朋友！🎉
```

---

## ❓ 常见问题

**Q: 需要备案吗？**
A: 使用海外平台（Vercel/Netlify）不需要备案，但国内访问可能稍慢。

**Q: 可以绑定自己的域名吗？**
A: 可以！所有平台都支持免费绑定自定义域名。

**Q: 流量超了怎么办？**
A: 免费额度对个人项目完全够用。超了可以升级或换 Cloudflare（无限带宽）。

**Q: 能部署后端吗？**
A: Vercel/Netlify 支持 Serverless 函数，但复杂后端建议用专门的服务。

---

**开始部署吧！🚀**
