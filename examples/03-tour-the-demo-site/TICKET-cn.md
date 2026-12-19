---
description: "交出一张填满的九条对照表, 每条写清在示例 repo 或示例站里的落点和边界, 并用同一个 doc_id 走通四种读者的入口, 用 AI Reader 和 llms.txt 各让 AI 答对一个问题."
---

# 对照九条要求逛示例知识库

## 1. 目标

拿着第 02 篇的三条理由和九条要求, 逐条在一个现成的示例知识库里找到它们的落点, 亲手试一遍, 也看清每条的边界. 做完之后, 九条要求对你来说不再是纸面上的话, 而是你点开过, 试过的具体位置.

示例的源文件在 https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project , 网站在 https://cookiecutter-pywf-kb-site-demo.sanhe.me/ . 全程只需要浏览器和一个能读网页的 chatbot, 不用装任何东西.

红线: **落点要写你亲手点开的位置, 不要照抄教程.** 示例站的文章都在演示网站功能, 内容和你无关, 但每一条机制都要真的试过.

---

## 2. 要做的事情

1. 打开 GitHub 上 repo 的 `docs/source/03-ungrouped/document-anatomy`, 找出哪个文件会上网站, 哪个不会, 并读懂 `README.md` 顶部的 `doc_id` 和 `description`.
2. 为了输出: 打开 repo 根目录的 `CLAUDE.md` 和 `.claude/skills` 目录, 找出收素材, 理思路, 写正文三个 skill; 打开 Actions 页面, 看推到 `main` 之后的自动发布记录.
3. 为了找得到: 在示例站用搜索框搜 `mermaid`, 用手机打开首页, 用 `Copy link` 复制一篇的链接并打开, 再用首页的 AI Reader 让 chatbot 在全站里找一篇讲画图的文档.
4. 为了被验证: 用隐身窗口打开 `llms.txt` 和一篇文档的 `/p/<doc_id>.md`, 用 AI Reader 读一篇文档, 再打开 Feature Demo 里的图表和 notebook 两篇.
5. 为了长期拥有: 分别打开自有域名和 `pages.dev` 两个地址的首页, 读 access-control.md 的第一节, 打开 `_headers` 文件, 在 gotchas.md 里找到写着两个上限的那一节, 在纯文本里找到一处 `{ref}` 写法.
6. 做练习 1: 画一张九行的对照表, 每条写落点, 是否试过和边界, 再把第 02 篇里给自己工具打的分加成一列.
7. 做练习 2: 从 GitHub 上的 Level 4 文件夹记下 `doc_id`, 依次用作者, 自己的 AI, 访客, 访客的 AI 四种身份找到同一篇.
8. 做练习 3: 用 AI Reader 问 Anatomy of a Document 哪些文件不会上网站, 再把 `llms.txt` 交给 chatbot 问哪一篇讲跨文档链接, 对照原文检查两次回答.

**预计用时:** 60 到 90 分钟 (只读不做 15 到 30 分钟)

---

## 3. 检查清单

- [ ] **文件和网页**: 你能指着 GitHub 上一个文档文件夹, 说出它在网站上是哪一页, 文件夹里哪个文件不会上网站, 以及 `doc_id` 和 `description` 分别被谁用.
- [ ] **为了输出**: 你能指出 `CLAUDE.md`, 收素材, 理思路, 写正文三个 skill 和自动发布的 workflow, 并说清 `plan.md` 为什么对应输出里最关键的那一步.
- [ ] **为了找得到**: 你能用搜索和不会失效的链接找到一篇文档, 并说清 `/p/<doc_id>` 为什么不会因为整理文件夹而失效.
- [ ] **为了被验证**: 你在隐身窗口里打开了 `llms.txt` 和纯文本地址, 并能说出 AI Reader 现成的提示词缺了什么.
- [ ] **为了长期拥有**: 你能说清示例站为什么故意不开私有, 以及容量的两个上限和可移植性的边界.
- [ ] **九条对照表**: 你有一张九行的表, 每条都写了亲手点开的落点和边界, 旁边有你自己工具的打分.
- [ ] **四种读者**: 你用 Level 4 的 `doc_id` 在四种读者的入口都找到了同一篇.
- [ ] **AI 答对**: AI Reader 答对了哪些文件不会上网站, `llms.txt` 那次找到了 MyST Markdown Basics 并给出了链接语法和出处.
