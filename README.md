# wangxz01.github.io

这是 `wangxz01` 的 GitHub Pages 个人主页仓库。

## 本地预览

这个站点是纯静态文件，不需要构建步骤。可以直接在浏览器中打开 `index.html`，也可以运行任意静态文件服务器预览。

```bash
python3 -m http.server 8000
```

然后访问 `http://localhost:8000`。

## 部署

把文件提交并推送到 GitHub 后，仓库名为 `wangxz01.github.io` 时，GitHub Pages 会默认发布到：

```text
https://wangxz01.github.io
```

如果没有自动发布，可以在 GitHub 仓库的 `Settings -> Pages` 中选择 `Deploy from a branch`，分支选择 `main`，目录选择 `/root`。
