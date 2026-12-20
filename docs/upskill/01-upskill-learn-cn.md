# 构建求职导向的个人知识库 学习索引

> 这门课要学的东西有哪些, 分别在哪, 按什么顺序过. upskill-learn-cn skill 就是按这份索引带着你往前走的.

## 1. 学习素材

这门课属于情况 A: 要学的东西全在 `examples/` 的教程里, 课程 repo 里没有额外要读的代码或文档. 根目录的 [mise.toml](../../mise.toml) 和 [pyproject.toml](../../pyproject.toml) 只是课程 repo 自己的配置, 学这门课用不到.

教程会反复指向课程 repo 之外的两个开源 repo. 它们不是课程的一部分, 但 03, 04 两篇离不开它们, 带学时用得上:

- [示例 repo `cookiecutter_pywf_kb_site_demo-project`](https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project) 和它的 [示例站](https://cookiecutter-pywf-kb-site-demo.sanhe.me/): 03 逛的就是它, 九条要求每一条都在这里找落点 (示例里的文章只演示网站功能, 看的是机制, 不是内容)
- 示例 repo 里的 [sphinx-myst-kb-site/SKILL.md](https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project/blob/main/.claude/skills/sphinx-myst-kb-site/SKILL.md): 整套网站为什么这样设计的权威说明, 04 的四个设计都出自这里, 08 讲 "想改什么就让 AI 读它" 指的也是它 (它会更新, 讲设计时以它的当前版本为准)
- [模板 repo `cookiecutter-pywf_kb_site`](https://github.com/MacHu-GWU/cookiecutter-pywf_kb_site): 学生在 04 用它生成自己的知识库 repo (两边说法对不上时以模板为准; 模板根目录的 CLAUDE.md 和维护用 skill 是给模板维护者的, 不是给学生的)

注意分清两个 repo: 学生在**这个课程 repo** 里读教程, 用 `/upskill-learn-cn` 和 `/upskill-quiz-cn`; 学生**自己的知识库**是 04 里用模板另外生成的一个 repo, 05, 06, 08 的练习都在那个 repo 里做.

## 2. 引导路径

`examples/` 的编号顺序就是要走的路, 后一篇都用到前一篇的东西. 主线分三段:

- 想清楚为什么, 要什么: examples/02 到 examples/03. 02 讲三条理由 (输出才是真学会, 找不到的笔记等于没写, 求职时它就是能力证明), 由此推出四种读者和九条要求; 03 拿着九条要求逛示例站, 每条找到落点和边界. 不装任何东西, 只要浏览器和能上网的 chatbot (覆盖学习素材: 示例 repo 与示例站)
- 搭起来, 随时随地都能写: examples/04 到 examples/05. 04 先讲九条要求背后的四个设计, 再用一段长提示词让 AI agent 带学生搭站, 上线, 写第一篇; 05 用手机加云端 agent 写, 改动走 PR, 合并由自己按 (覆盖学习素材: sphinx-myst-kb-site/SKILL.md, 模板 repo)
- 想清楚放什么, 让它替你说话: examples/06. 知识库是展示思考过程的, 不是求职素材库; 把门, 用排在最前面的代表作文件夹分层, 写关于我, 首页, 评估提示词和冷邮件

主线之后的自测 Task (examples/07) 归 upskill-quiz-cn 管, 不在带学路径里. 最后的收尾 Task (examples/08) 归带学: 回头看这门课只讲了三件事, 再让学生知道模板一切都可以改, 想改就让 AI 读 sphinx-myst-kb-site 这个 skill.

另见 [索引 Task](../../examples/01-overview/README-cn.md) 与 [SYLLABUS](../tasks/SYLLABUS-cn.md).
