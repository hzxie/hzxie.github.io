# Infinite Script

Source of [www.infinitescript.com](https://www.infinitescript.com/), the personal website of Haozhe Xie: research, projects, and a blog on 3D vision, robotics, and software engineering.

Built with [Hugo](https://gohugo.io/) and the [Citrus Glow](https://gitlab.com/hzxie/citrus-glow) theme.

## Run Locally

You need Git LFS (images are stored in it) and the **extended** edition of Hugo. The deployment uses the version set in [`hugo.yaml`](.github/workflows/hugo.yaml).

```bash
git lfs install
git clone --recurse-submodules https://github.com/hzxie/hzxie.github.io.git
cd hzxie.github.io
hugo server
```

The site is then available at <http://localhost:1313/>. Drafts are included in local previews.

## Structure

| Path | Contents |
| --- | --- |
| `content/` | Pages, blog posts, and project pages |
| `static/` | Images and other static files |
| `layouts/` | Site-specific templates and shortcodes |
| `config/` | Hugo configuration |
| `themes/citrus-glow/` | Theme (Git submodule) |

## Deployment

Every push to `master` builds the site with GitHub Actions and deploys it to GitHub Pages and Tencent COS.

## Feedback

Found a typo or an outdated post? Pull requests are welcome, or [get in touch](https://www.infinitescript.com/contact/). For problems with the theme itself, please use the [theme repository](https://gitlab.com/hzxie/citrus-glow).
