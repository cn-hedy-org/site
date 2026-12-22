# cn.hedy.org
> Hedy中国社区官网

## background

- 发现 Hedy.org
- 发现 中国没有社区


## goal
> 推广 Hedy 成为 Scrach -> Python 中的过滤教学平台


- 建立社区
- 推广 Hedy
- 发展 Hedy 
- 享受 Hedy 


## trace

- 选择 SSG
- 部署 github.io 域名
- 准备内容一定可用后, 咨询 cn.hedy.org 的使用
    - 如果不行: hedychina.org 域名采购


## refer.

[什么是静态站点生成器？ | Cloudflare](https://www.cloudflare.com/zh-cn/learning/performance/static-site-generator/)

- [Static Site Generators - Top Open Source SSGs | Jamstack](https://jamstack.org/generators/)
- [GitHub Pages 使用入门 - GitHub 文档](https://docs.github.com/zh/pages/getting-started-with-github-pages/about-github-pages)
    + [riggraz/no-style-please: A (nearly) no-CSS, fast, minimalist Jekyll theme.](https://github.com/riggraz/no-style-please)
- [Quick start | Hugo](https://gohugo.io/getting-started/quick-start/)
    + [g-hanwen/hugo-theme-nostyleplease: a (nearly) no-CSS, fast, minimalist Hugo theme ported from riggraz/no-style-please.](https://github.com/g-hanwen/hugo-theme-nostyleplease?tab=readme-ov-file)
- [Introduction - mdBook Documentation](https://rust-lang.github.io/mdBook/format/configuration/renderers.html)
    + [mdBook 行动 ·操作 ·GitHub 市场 --- mdBook Action · Actions · GitHub Marketplace](https://raw.githubusercontent.com/peaceiris/actions-mdbook/main/images/ogp.jpg)
    + [如何使用 Github Actions 构建 mdBook |作者 katopz |中等 --- How to build mdBook with Github Actions | by katopz | Medium](https://katopz.medium.com/how-to-build-mdbook-with-github-actions-eb9899e55d7e)
        + [zjp-CN/mdbook-template：生成一个带有 mdbook-theme 的 mdbook 演示和一个用于 github 操作自动化和页面发布的 yml 文件。 --- zjp-CN/mdbook-template: Yield a mdbook demo with mdbook-theme and a yml file for github action automation and page publication.](https://github.com/zjp-CN/mdbook-template?tab=readme-ov-file)
- ...

## logging

- 240715 部署
- 240701 决议
- 240601 准备首次 2B 培训
- 240501 结构讨论
- 240401 内部讨论
- 240315 re-factory
- 240214 触发

## Anthropic 爬虫阻断

本站已按 [declaude-firewall](https://v17.next.forgejo.org/chance/declaude-firewall) 追加 opt-out 与阻断声明:

- `robots.txt`: 显式 disallow ClaudeBot / Claude-User / Claude-SearchBot / `__usage_ai-training`,保留 `/robots.txt` 公开

- L1 zone WAF: 待具备 `Zone WAF:Edit` 权限的 Cloudflare token 后启用

说明与验证: fail: the 'cn-hedy-org/site' repository has disabled issues
