# Numob.com

Company site http://numob.com

直接修改这两个文件。

## 1. `docs/index.html`

```html|CODE_EDIT_BLOCK|/Users/wangyong/XcodeWS/Numob.com/docs/index.html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Numob</title>
  <meta http-equiv="refresh" content="0; url=https://ndok.com">
  <script>
    window.location.replace("https://ndok.com");
  </script>
</head>
<body>
  <p>正在跳转,如未自动跳转请点击 <a href="https://ndok.com">https://ndok.com</a>。</p>
</body>
</html>
```

## 2. `README.md`

```markdown|CODE_EDIT_BLOCK|/Users/wangyong/XcodeWS/Numob.com/README.md
# Numob.com

Company site http://numob.com

## 部署方式

本站点通过 **GitHub Pages** 直接从仓库的 `docs/` 目录部署,无需构建流程。

- **框架**:Docsify(纯客户端渲染,Markdown 在浏览器实时渲染,不需要构建步骤)
- **发布源**:`master` 分支的 `/docs` 目录(GitHub Pages "Deploy from a branch" 模式)
- **自定义域名**:`docs/CNAME` 配置为 `www.numob.com`
- **`.nojekyll`**:`docs/.nojekyll` 告知 GitHub Pages 不要用 Jekyll 处理,按原样发布 `docs/` 内的所有文件
- **无 CI**:仓库没有 `.github/workflows`,不使用 GitHub Actions

部署流程:

```
本地 git push 到 origin/master
        ↓
GitHub Pages 从 master 分支的 /docs 目录读取
        ↓
Docsify 在浏览器端把 .md 渲染成网站
        ↓
通过 CNAME 映射到 www.numob.com 访问
```

只要把改动 push 到 `master`,GitHub Pages 就会自动更新线上站点。

## 变更记录

### 站点重定向到 https://ndok.com

将 `docs/index.html` 替换为客户端跳转页,访问 `www.numob.com` 时自动重定向到 `https://ndok.com`。其余 `docs/` 下的文件(含 cn/、各 *.md 等)全部保留不变。

- 采用 `<meta http-equiv="refresh" content="0; url=https://ndok.com">` + `window.location.replace()` 双重兜底
- 使用 `location.replace` 不写入浏览器历史,用户点返回不会跳回
- `CNAME`(`www.numob.com`)与 `.nojekyll` 保留不变,域名仍解析到 GitHub Pages 后由页面发起跳转
- 说明:GitHub Pages 为纯静态托管,此为客户端跳转(非服务器端 301),如需标准 301 建议在 DNS/CDN 层(如 Cloudflare Redirect Rules)配置
```
