# MyBlog

> 记录那些没地方说的话。

[![Build and deploy](https://github.com/wangtongyue-pku/blog/actions/workflows/hugo.yml/badge.svg)](https://github.com/wangtongyue-pku/blog/actions/workflows/hugo.yml)

个人博客，使用 [Hugo](https://gohugo.io/) + [PaperMod](https://github.com/adityatelange/hugo-PaperMod) 构建。内容可以在 [Pages CMS](https://pagescms.org/) 中在线编辑，推送到 `main` 后由 GitHub Actions 自动部署到 [GitHub Pages](https://wangtongyue-pku.github.io/blog/)。

- 博客地址：<https://wangtongyue-pku.github.io/blog/>
- 内容管理：[Pages CMS](https://app.pagescms.org/)

## 写作

在 Pages CMS 中选择本仓库后，可以管理两类内容：

| 类型 | 位置 | 说明 |
| --- | --- | --- |
| 文章 | `content/posts/` | 有标题和日期，可标记草稿；使用 TOML front matter。 |
| 随笔 | `content/notes/` | 无标题，新建时只显示正文；日期和草稿字段隐藏，文件名按时间生成。 |

### 插入图片

在正文编辑器中：

1. 在空白行输入 `/`；
2. 选择 **Image**；
3. 选择图库中已有的图片，或上传新图片。

图片存放在 `static/images/`，正文里的地址为 `/blog/images/...`。也可以切换到 **Source** 模式，直接写 Markdown：

```markdown
![图片说明](/blog/images/图片文件名.jpg)
```

如果站点不再部署在 `/blog/` 下，需要同步修改 `.pages.yml` 里的 `media.output`，否则图片地址会失效。

## 目录结构

```text
content/
  posts/                    文章
  notes/                    随笔
static/
  images/                   图片资源
  password.html             前端访问提示页
layouts/                    自定义布局
themes/PaperMod/            主题（Git 子模块）
.pages.yml                  Pages CMS 配置
hugo.toml                   Hugo 配置
.github/workflows/hugo.yml  自动构建与部署
public/                     Hugo 构建产物，无需手动修改
```

## 本地预览

需要安装 [Hugo extended](https://gohugo.io/installation/)；版本与工作流保持一致，目前为 `0.166.0`。克隆时记得拉取主题子模块：

```bash
git clone --recurse-submodules https://github.com/wangtongyue-pku/blog.git
cd blog
hugo server --baseURL http://localhost:1313/blog/
```

打开 <http://localhost:1313/blog/>。使用 `/blog/` 前缀是为了和线上地址一致，也能让正文中的 `/blog/images/...` 图片路径在本地正常显示。

## 部署

推送到 `main` 分支后，GitHub Actions 会运行 `Build and deploy` 工作流，构建并部署到 GitHub Pages。部署前，需要在仓库的 **Settings → Pages** 中将 Source 设置为 **GitHub Actions**。

> GitHub Pages 对公开仓库免费；如果仓库改为私有，在当前账号方案下部署会失败，需要相应的付费方案。
