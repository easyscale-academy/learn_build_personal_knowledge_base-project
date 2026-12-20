# 构建求职导向的个人知识库 跑起来

> 这门课怎么跑起来: 开始之前要做什么 setup, 推进过程中会遇到哪些环境, 命令与操作步骤. 跑不起来先看这里.

## 1. 环境准备

这门课本身不需要装开发环境: 教程是读的, 搭站的具体命令全部交给 04, 05 里的提示词, 由学生自己的 AI agent 读着模板的最新版本来教. 这份 runbook 不写任何搭站命令, 也不该凭记忆补.

先分清两个 repo, 这是最容易搞混的地方:

- **课程 repo** (就是这个 repo): 在这里读 `examples/` 的教程, 用 `/upskill-learn-cn` 带学, 用 `/upskill-quiz-cn` 自测.
- **学生自己的知识库 repo**: 04 里用模板另外生成, 放在学生自己的 GitHub 上. 05, 06, 08 的练习都在这个 repo 里做, 不在课程 repo 里做.

前置要求:

- 一个能读写本地文件, 能跑命令的 AI agent. Claude Code 用 [.claude/skills/](../../.claude/skills/) 下的 skill, Codex 与 Antigravity 用 [.agents/skills/](../../.agents/skills/) 下的同名副本.
- git, 用来把课程 repo 拉到本地.
- 课程 repo 的 [mise.toml](../../mise.toml) 里有 `claude = "latest"`. 已经装了 mise 的话, 在课程 repo 里跑 `mise install` 就能装好 Claude Code; 其余 `venv-create`, `inst` 这些 task 是维护课程 repo 用的, 学生用不到.

首次 setup:

1. `git clone https://github.com/easyscale-academy/learn_build_personal_knowledge_base-project.git`
2. `cd learn_build_personal_knowledge_base-project`
3. `claude` (用 Codex 或 Antigravity 的话, 在它们里面打开这个文件夹即可)

**用 Windows 的同学**: 建议不要直接在 Windows 上搭站, 改用 GitHub Codespaces. 04 时还没有自己的知识库 repo, 就在 github.com/codespaces 上开一个空白的 Codespace, 得到一个浏览器里的 Linux 环境, 在它的终端里装好 AI agent, 再把 04 的提示词交给它. 告诉 AI "我在 GitHub Codespaces 里", 它会按 Linux 给步骤. 课程 repo 也可以照样在 Codespace 里打开.

## 2. 推进中的操作

整体节奏: 每个 Task 都是读 README, 做练习, 对照 TICKET 打勾. 没有要 cd 进去跑的代码; 要跳出常规的, 是下面几处在课程之外准备账号, 工具和材料.

值得单独说的几步:

- 到 examples/02 时: 准备一个文本文件, 四个练习的答案都存进去. 03 和 06 还会用到它 (03 要用练习 3 的打分表, 06 要用练习 4 写下的那个人).
- 到 examples/03 时: 只要浏览器和一个**能联网读网页**的 chatbot (Claude, ChatGPT 或 Gemini), 不装任何东西. 有几步要用手机打开示例站. 隐身窗口那一步是故意的, 用来确认不登录也能读.
- 到 examples/04 之前: 先准备好 GitHub 账号, Cloudflare 账号, 以及一个能在本机 (或 Codespace 里) 跑命令的 AI agent. 只能聊天的网页版 chatbot 只够走提示词的模式一. 这一篇最花时间, 卡住了就切到提示词的模式四.
- 到 examples/05 之前: 手机上装好 GitHub 官方 app 并登录; 确认自己的 AI agent 订阅档位支持手机上的云端会话 (不确定就让提示词里的 AI 去查). 授权 GitHub 时只勾选知识库这一个 repo.
- 到 examples/06 之前: 从 LinkedIn 或公司官网找一份自己感兴趣的真实职位描述 (JD), 练习 3 自评要用.
- 到 examples/07 时: 在课程 repo 里用 `/upskill-quiz-cn` 抽测, 不是在自己的知识库 repo 里.
- 到 examples/08 时: 改模板的练习在自己的知识库 repo 里做, 让 AI 先读那个 repo 里的 `sphinx-myst-kb-site` skill.

## 3. 常见卡点

- **chatbot 读不了网页**: 03 的练习和 06 的自评都要 AI 能联网读 `llms.txt` 和纯文本地址. 答案对不上, 或者它说打不开, 先换一个能读网页的 chatbot 再试.
- **AI 让你把 token 贴进对话**: 不贴. 让它告诉你该填在哪里 (比如 GitHub 的 secret), 你自己去填.
- **改动推到 `main` 就上线了**: 知识库没有草稿区, 合并就发布. 写了一半想先存, 推到新 branch 开 PR, 别推 `main`.
- **构建或部署失败**: 先让 AI 查示例 repo 里的 [gotchas.md](https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project/blob/main/.claude/skills/sphinx-myst-kb-site/references/gotchas.md), 再排查. 元数据检查没过 (比如漏了 description) 会让构建停下, 线上网站不受影响.
- **课程讲的和模板现在不一样**: 以模板的当前版本为准. 课程只讲不太变的原理, 命令和配置细节让 AI 去读最新的.
