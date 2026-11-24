# Ruoxuan Fu · Personal homepage

## 本地预览

在本目录打开终端并执行

```sh
python -m http.server 8000 --bind 127.0.0.1
```

打开 [本地首页](http://localhost:8000/) 或 [项目页](http://localhost:8000/projects/)。

## GitHub Pages

将本目录中的文件（包括 `.nojekyll`）放到 `H5uan/h5uan.github.io` 仓库的根目录。在 **Settings → Pages** 选择 **Deploy from a branch**，指定 `main` 和 `/ (root)`。站点地址为 [h5uan.github.io](https://h5uan.github.io)。可将这个地址加入 GitHub 个人资料的 Website 字段。

## 内容维护

- `index.html` 是 About 首页，包括简介、GitHub 链接和职业经历。
- `projects/index.html` 是项目索引，列出项目名称、简介和所属公司。
- 发表第一篇技术笔记时，可增加 `notes/index.html`，并在各页导航补上 Notes 链接。

两页使用同一份 `style.css`，可直接作为静态文件部署。
