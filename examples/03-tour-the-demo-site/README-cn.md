---
description: "不装任何东西, 拿着上一篇的三条理由和九条要求, 逐条在一个现成的示例知识库里找到它们落在哪里, 亲手试一遍, 也看清每条的边界. 学完你能指着示例 repo 和示例网站, 说出每一条要求是靠什么实现的."
---

# 对照九条要求逛一遍示例知识库

> 上一篇讲了为什么, 这一篇去看怎么做到的. 九条要求, 每一条都在示例里找到它的落点.

## 1. 概览

上一篇我们从三条理由推出了九条要求. 道理大概都听懂了, 可是 "AI native", "别人的 AI 也能读" 这种话, 说出来容易, 落到一个真实的知识库里到底长什么样? 光听是想象不出来的. 所以这一篇不讲新道理, 我们直接去一个已经搭好的示例里, 拿着那九条, 一条一条地找.

这个示例是用这门课的模板生成的. 它有两张脸, 一张是给作者自己改的, 一张是给所有人看的:

| | 地址 | 是什么 |
| :--- | :--- | :--- |
| 源文件 | [GitHub 上的 repo](https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project) | 作者写的所有文件, 以及让网站跑起来的配置 |
| 网站 | [cookiecutter-pywf-kb-site-demo.sanhe.me](https://cookiecutter-pywf-kb-site-demo.sanhe.me/) | 每次往 repo 推送改动, 网站就自动重新生成一遍 |

这一篇的顺序, 和上一篇第 10 节那九条要求一一对应, 也分成同样的四组: 为了输出, 为了找得到, 为了被验证, 为了长期拥有. 每一条, 我们都问同样三个问题:

- **去哪看.** 它落在 repo 或网站的哪个位置.
- **怎么试.** 你亲手点一下, 确认它真的管用, 而不是写在说明书上好看.
- **边界在哪.** 上一篇说过, 每条要求都有做不到的地方. 这些地方在示例里也找得到证据.

整个过程只需要一个浏览器, 加一个能读网页的 chatbot, 不用装任何东西. 等到第 04 篇, 你才会用同一个模板生成一个属于你自己的版本.

先打个预防针: 示例站里的文章, 内容全是在演示网站本身的功能, 比如表格怎么写, 图怎么画. 读起来会有点干. 没关系, **这一篇看的是机制, 不是内容.** 你自己的知识库里, 放的会是上一篇练习 4 里挖出来的那些真东西.

---

## 2. 学习目标

上一篇的九条要求, 如果只停在纸面上, 到了第 04 篇真动手配置的时候, 你会觉得自己在照着说明书乱按, 每一步都不知道为了什么. 反过来, 先在成品里把每一条都找到, 亲手试过一遍, 后面每一步配置你都知道它在为哪条要求干活, 出了问题也知道该往哪里找.

学完这个 Task, 你将能够:

1. 说清楚一篇文档在 GitHub 上是哪个文件夹, 在网站上是哪个页面, 两边靠什么对上号.
2. 指出示例 repo 里支撑 "输出" 的那些东西: 写给 AI agent 的说明书, 收素材, 理思路, 写正文的 skill, 以及推送之后自动发布的流程.
3. 分别以作者和访客的身份, 用搜索, 不会失效的链接和 AI Reader 找到同一篇文档.
4. 把 `llms.txt` 这份给 AI 看的目录交给 chatbot, 让它在整个网站里找到答案, 并说出出处.
5. 对九条要求里的每一条, 说出它在示例里落在哪里, 它的边界在示例里又是怎么体现的.

---

## 3. 前置知识

- 读完第 02 篇, 手边留着你在它的练习 3 里给自己现在的工具做的九条打分表.
- 一个能读网页的 chatbot: Claude, ChatGPT 或 Gemini 都行, 免费版一般就够.
- 最好手边有一部手机, 有几步要在手机上试.

---

## 4. 你将构建或学到什么

逛完这一圈, 你手上会有一张填满的九条对照表: 每一条要求, 在示例里落在哪, 你亲手试过没有, 边界是什么. 把它和你在第 02 篇给自己现在的工具打的分摆在一起, 差距在哪里, 一眼就看得出来.

这张表也是后面几篇的路线图. 从第 04 篇开始, 你要做的事, 说白了就是把这张表上的每一格, 在你自己的知识库里也填上.

---

## 5. 先认识地基: 一篇文档就是一个文件夹

九条要求看起来五花八门, 其实都盖在同一块地基上. 地基没看清, 后面每一条都像是凭空冒出来的, 所以我们先把它看明白.

打开 repo 里的 [docs/source 目录](https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project/tree/main/docs/source), 你会看到几个带编号的文件夹. 整个知识库只有一条组织规则, 简单得要命: **一篇文档就是一个文件夹, 文件夹里放一个 `README.md`.** 文件夹可以一层套一层, 套出来的样子, 就是网站左边那棵目录树.

我们挑一篇来解剖. 点开 [03-ungrouped/document-anatomy](https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project/tree/main/docs/source/03-ungrouped/document-anatomy), 这篇文档本身讲的就是 "一篇文档长什么样". 里面有两个文件:

- `README.md`: 文档本身, 它会变成网站上的一个网页.
- `plan.md`: 作者动笔之前写的写作计划. 它留在 repo 里, 但不会出现在网站上.

再点开 `README.md`, 看最上面夹在两行 `---` 之间的那几行. 这几行有个名字, 叫 front matter. 说白了, 就是贴在文档最前面的一张 "身份卡", 写着这篇文档的基本信息, 网站和 AI 都会先读它. 身份卡上有两项最要紧:

| 字段 | 是什么 | 后面哪几条要求靠它 |
| :--- | :--- | :--- |
| `doc_id` | 12 个随机字母, 相当于这篇文档的身份证号, 一辈子不变 | 第 3 条的不会失效的链接, 第 4 条的纯文本地址 |
| `description` | 两句话: 这篇讲什么, 是一篇什么样的文档 | 第 3, 4 条用到的 `llms.txt` 目录, AI 靠它判断要不要读这篇 |

`doc_id` 这个词请先记住, 后面会反复出现. 一句话概括它的作用: **人是按文件夹找文档的, 而网站和 AI 都只认这串身份证号.** 文件夹怎么挪, 身份证号都不变.

---

## 6. 为了输出: 第 1, 2 条

地基看清了, 我们从第一组要求开始. 还记得上一篇的理由一吗: 输出才是真学会. 看懂一个东西不算数, 用自己的话写出来, 判断哪些重要, 把推演走完一遍, 才算真懂. 既然输出这么要紧, 这一组要求要做的事就很明确: 把输出这件事变得尽可能顺手, 顺手到你没有理由不写.

### 第 1 条: AI native, agent 编辑起来很顺手

第 1 条说的是 AI native, 意思是这个知识库生来就是给 AI agent 一起写的, 而不是先做给人用, 再勉强接上 AI.

**去哪看.** 先打开 repo 根目录的 [CLAUDE.md](https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project/blob/main/CLAUDE.md). 这是一份写给 AI agent 的说明书. 你可以把它想成新员工入职第一天拿到的那本员工手册: agent 一打开这个 repo, 先读它, 就知道这里有什么规矩, 什么事该用哪个 skill 来做.

skill 又是什么? 打开 [.claude/skills 目录](https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project/tree/main/.claude/skills) 看一眼, 里面一个文件夹就是一个 skill. 每个 skill 都是一份教 agent 做某一件具体事情的操作说明. 员工手册告诉 agent 大规矩, skill 则手把手教它干某一类活.

和写作有关的 skill 有这几个, 正好对上输出的几个阶段:

| skill | 做什么 | 对应输出的哪一步 |
| :--- | :--- | :--- |
| `blog-intake` | 把网页文章, PDF, YouTube 视频的字幕这些素材收进来, 存到文档的 `resources/` 下 | 输入: 先把你看过的东西存下来 |
| `blog-plan` | 和你一起理思路, 写进 `plan.md`: 核心观点是什么, 要点按什么顺序排 | 输出的核心: 判断重点, 把推演走完 |
| `blog-write` | 根据 `plan.md` 和素材, 用你的口吻写成完整的文章 | 把想清楚的东西写成文字 |
| `sphinx-myst-kb-site` | 搭网站, 改网站, 加文档, 修链接 | 维护装这些文章的容器本身 |

这张表里最值得多看一眼的, 是中间那一步. `plan.md`, 也就是第 5 节解剖文档时看到的那份不上网站的写作计划, 就是上一篇说的 "判断哪些重要, 把推演走完" 真正落在纸上的地方. 打开 document-anatomy 文件夹里的 [plan.md](https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project/blob/main/docs/source/03-ungrouped/document-anatomy/plan.md), 你会看到它写清楚了这篇的读者是谁, 核心观点是什么. 这一步必须是你和 agent 一来一回聊出来的, 不能是 agent 替你想好的. 后面的正文让 AI 执笔没问题, 但这一页上的判断, 得是你的.

**怎么试.** 在 `.claude/skills` 下点开 `blog-plan`, 读它的 `SKILL.md` 开头那段描述. 看看它在什么情况下会被叫起来干活, 叫起来之后会问你哪些问题. 读完你大概就能想象, 和它一起理思路是什么感觉.

**边界在哪.** 同一个目录下, 还有一个叫 `sanhe-blog-language-style` 的 skill. 它装的是模板作者本人的中文写作风格. 可你的知识库要用英文写, 而且要用你自己的口吻, 照搬别人的文风, 写出来就不像你了. 所以这个 skill 以后要换成你自己的. 别担心, 第 04 篇写你的第一篇文档时, 就会把它换掉.

### 第 2 条: 人不在电脑前也能写

第 1 条解决的是 "坐在电脑前时写得顺手". 但灵感不挑时间, 很多时候它冒出来的那一刻, 你根本不在电脑前. 第 2 条管的就是这种时候.

**去哪看.** 打开 [.github/workflows/deploy-doc.yml](https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project/blob/main/.github/workflows/deploy-doc.yml). 不用看懂每一行, 只看开头那几行在说什么: 每次有改动推到 `main`, 也就是这个 repo 的正式版本上, GitHub 就会自动把网站重新构建一遍, 发布到 Cloudflare (负责把网站放到网上的那家服务商). 整个过程, 不需要任何人坐在电脑前盯着.

这件事的意思比看上去大. 它说明, 任何能改 GitHub 上文件的东西, 都能更新你的网站: 你电脑上用的 agent 可以, 手机上连着 GitHub 的云端 agent 可以, 甚至 GitHub 网页上那个小铅笔编辑按钮也可以. 网站发布这件事, 和你的电脑开没开, 彻底脱钩了.

**怎么试.** 打开 repo 的 [Actions 页面](https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project/actions/workflows/deploy-doc.yml), 你会看到一排运行记录. 每一条都对应一次推送和一次自动发布, 带着时间, 也带着成没成功.

**边界在哪.** 这个页面在展示便利的同时, 也把边界亮出来了: 每一次推到 `main`, 都会直接发布. 这个知识库没有草稿区, 改动一合并就上线. 在电脑上你还能先在本地预览一眼, 可要是在手机上让 agent 写, 它写了什么你还没看, 就已经挂到网上了. 所以手机上写的东西, 一定要先看一遍再合并. 具体怎么做, 第 05 篇会专门讲.

---

## 7. 为了找得到, 用得上: 第 3 条

能顺手地写, 只是开了个头. 上一篇的理由二说得很直白: 找不到的笔记等于没写. 记下来的东西, 要在你需要的那一刻马上搜得到, 用得上. 而且到了 AI 时代, 还多了一条: 不光你自己要找得到, 你自己的 AI 也要能随手翻你的知识库.

### 第 3 条: 自己和自己的 AI 随时找得到

**去哪看, 先从作者本人说起.** 打开 [示例站首页](https://cookiecutter-pywf-kb-site-demo.sanhe.me/), 你看到的就是 repo 里那堆文件夹生成出来的网站. 平时找东西, 用得上的有三样:

- **左边的目录树**, 和 `docs/source` 下的文件夹一层对一层. 第 5 节说的 "一篇文档一个文件夹", 在这里就变成了一个个可以点开的条目.
- **左边栏顶部的搜索框**, 边打字边出结果, 标题和正文都会搜.
- **右边的 "On this page"**, 列出当前这一页里的小节, 长文章里跳来跳去很方便.

找到了还不够, 还要能放心地引用. 打开 [MyST Markdown Basics](https://cookiecutter-pywf-kb-site-demo.sanhe.me/01-feature-demo/01-myst-markdown/README) 这一篇, 看一眼浏览器的地址栏: 网页地址就是文件夹的路径. 问题就出在这里. 哪天作者把这个文件夹挪个地方, 地址就跟着变了, 你在笔记里, 邮件里, 简历里引用过的链接, 一夜之间全成了打不开的死链.

解决办法, 就藏在标题旁边那一排小按钮里:

| 按钮 | 作用 |
| :--- | :--- |
| `ID bhNtpbPvxMCO` | 复制这篇的 `doc_id`, 也就是它那串 12 个字母的身份证号 |
| `Copy link` | 复制这篇不会失效的链接 |
| `Copy raw link` | 复制这篇的纯文本地址, 专门给 AI 用 |
| `raw ↗` | 直接打开纯文本 |

点一下 `Copy link`, 你会得到 [cookiecutter-pywf-kb-site-demo.sanhe.me/p/bhNtpbPvxMCO](https://cookiecutter-pywf-kb-site-demo.sanhe.me/p/bhNtpbPvxMCO). 打开它, 网站会自动把你转到这篇文章真正所在的页面. 文件夹挪到哪里, 它就跟着转到哪里, 因为它认的是身份证号 `doc_id`, 不是文件夹路径. 这种 "先到一个固定地址, 再被转到真正位置" 的做法, 技术上叫 302 跳转, 你只需要知道它的效果: 链接永远打得开.

**再看你自己的 AI.** 回到 repo 的 `.claude/skills`, 打开 [sphinx-myst-kb-query](https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project/blob/main/.claude/skills/sphinx-myst-kb-query/SKILL.md). 这个 skill 教你的 agent 怎么查你的知识库: 先把整个网站的目录读一遍, 挑出相关的几篇读全文, 再回答你的问题, 并附上出处. 有了它, 你不管在做哪个项目, 随口问 agent 一句 "我的知识库里是怎么说这件事的", 它都能这样去翻.

**怎么试.** 先在搜索框里搜 `mermaid`, 看看结果出来得有多快. 再掏出手机打开首页: 目录和本页导航会收进左上角和右上角的菜单里, 搜索照样能用, 不需要装任何 app. 最后点首页标题下面那个写着 "Ask AI about this whole knowledge base" 的链接, 按页面上的提示把提示词交给你的 chatbot, 问它 "Which document shows how to draw a diagram?" 你一个 skill 都没装, 也能先尝一口 "让 AI 在我的知识库里找东西" 是什么滋味.

**边界在哪.** 这一条在示例里没有明显的边界. 要说有什么, 也只是一个习惯问题: 引用自己的文档时, 永远用 `/p/<doc_id>` 这种不会失效的链接, 别用地址栏里那个跟着文件夹走的地址.

---

## 8. 为了被验证: 第 4, 5, 6 条

前两组要求, 照顾的都是你自己. 从这一组开始, 我们换到桌子对面去坐. 上一篇的理由三说, 求职时这个知识库就是你的能力证明. 可是招人的那一方很忙, 他不会花一下午研究你的网站. 所以这一组要求要做到的, 是让别人, 还有别人手里的 AI, 都能用最少的力气读懂你.

### 第 4 条: 别人的 AI 也容易读

现在很多人看材料的第一步, 就是丢给自己的 AI 让它先读一遍. 第 4 条要保证的, 就是对方的 AI 读得进去, 读得明白.

**去哪看.** 打开 [llms.txt](https://cookiecutter-pywf-kb-site-demo.sanhe.me/llms.txt). 这是一份专门给 AI 看的纯文本目录, 每篇文档占一行: 标题, 一个以 `.md` 结尾的地址, 再加上第 5 节身份卡里那两句 `description`. 缩进表示目录的层级. AI 读完这一份, 整个网站有什么, 每篇讲什么, 心里就有数了, 再决定去读哪几篇.

再打开 [p/bhNtpbPvxMCO.md](https://cookiecutter-pywf-kb-site-demo.sanhe.me/p/bhNtpbPvxMCO.md), 你看到的是这篇文档光秃秃的纯文本, 没有任何网页排版. 把它和 [GitHub 上同一个文件](https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project/blob/main/docs/source/01-feature-demo/01-myst-markdown/README.md) 对比一下, 内容一模一样. 为什么要专门给 AI 准备一份纯文本? 因为网页里塞满了菜单, 按钮, 排版代码, AI 读起来又费劲又容易读偏, 纯文本才是它最舒服的读法. `llms.txt` 里列的所有地址, 都是这种 `/p/<doc_id>.md`. 和第 3 条那个不会失效的链接一样, 它认的也是身份证号 `doc_id`, 文件夹怎么搬都不会失效.

**怎么试.** 用浏览器的隐身窗口打开这两个地址, 确认不用登录任何东西就能看到. 这一步看着多余, 其实很关键: 别人的 AI 是从它自己的服务器上跑过来读的, 它没法替谁登录. 但凡要登录, 它就只能吃闭门羹.

**边界在哪.** 往下翻 `llms.txt`, 你会看到 "Feature Demo", "Deep Nesting" 这些纯演示用的文档, 也一篇不落地列在里面. 这就是边界: `llms.txt` 会列出网站上的每一篇, 没法单独把某一篇藏起来. 所以你的知识库里, 只放你愿意让任何人看到的东西.

### 第 5 条: AI 带读

第 4 条照顾的是那些会自己去找 `llms.txt` 的 AI. 可大多数访客根本不知道 `llms.txt` 是什么. 第 5 条要做的, 是让一个完全不懂技术的人, 点一下就能请自己的 AI 来读你.

**去哪看.** 回到 MyST Markdown Basics 这一篇, 标题下面有一行 `🌐 AI Reader`, 后面跟着 "Open in Claude, ChatGPT, or Gemini". 网站上每一篇文档, 都有这一行.

**怎么试.** 这一步请你演一下戏: 假装你是一位刚收到这个链接的 hiring manager. 点那个链接, 会打开一个中转页面, 里面已经备好了一段提示词. 按页面提示复制, 打开你平时用的 chatbot 粘贴进去. 这段提示词会让 chatbot 去读这篇文档的纯文本全文, 用英文完整重写一遍给你看, 然后等着你提问. 读完后, 接着问它一句: "How do I link from this document to another one?"

演完你会发现, 访客什么都不用装, 也不用知道 `llms.txt` 是什么, 点一下, 就能让他自己信得过的 AI 来读你. 对一个很忙的人来说, 这几乎没有门槛.

**边界在哪.** 现成的这段提示词, 只管阅读和问答. 上一篇设想过的那一招, 也就是请对方的 AI "对照我的职位描述, 评估这个人合不合适", 示例里并没有现成的提示词. 这段得你自己写, 第 06 篇设计首页时会带你写.

### 第 6 条: 呈现完整

前两条让对方的 AI 读得进去. 第 6 条回到人身上: 对方亲自点开你的网站时, 看到的东西要像样, 撑得起你想展示的内容.

**去哪看.** 一个能证明能力的知识库, 放的不会只有大段文字. 学金融的可能要放一张财务模型的结构图, 学护理的可能要放一张护理流程图, 学经济的可能要放一个带运行结果的数据分析 notebook. 示例站的 Feature Demo 分类, 就是专门演示这些的. 挑三篇看看:

- [sphinx-design Components](https://cookiecutter-pywf-kb-site-demo.sanhe.me/01-feature-demo/02-sphinx-design/README): 卡片, 网格, 标签页这些排版组件.
- [mermaid and SVG](https://cookiecutter-pywf-kb-site-demo.sanhe.me/01-feature-demo/03-mermaid-and-svg/README): 用几行文字就能画出来的流程图, 以及 SVG 图片.
- [Jupyter Notebook](https://cookiecutter-pywf-kb-site-demo.sanhe.me/01-feature-demo/04-jupyter-notebook/README): 带运行结果的 notebook, 直接变成一篇文档.

**怎么试.** 打开 mermaid 那一篇, 先看看那张图, 再点标题旁边的 `raw ↗` 看它的纯文本. 你会发现, 那张图在源文件里只是几行文字. 对你来说好写好改, 对 AI 来说也照样读得懂, 一举两得.

**边界在哪.** 这一条在示例里没有明显的边界.

### 顺带一提: Git 历史就是时间线

逛完第 4 到 6 条, 还有一样东西不在九条要求里, 却特别能帮你 "被验证", 值得顺手看一眼.

上一篇讲什么内容算证据时说过, "时间跨度" 是最难伪造的一种: AI 能十分钟写出一篇好文章, 却演不出一个人几个月里慢慢想通的过程. 打开 repo 的 [提交记录](https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project/commits/main), 每一次修改都带着日期. 示例 repo 的历史很短, 因为它只是个示例. 但你的知识库要是放在公开的 repo 里, 一年以后, 这一页就是你持续输出的铁证. 文档里自己写的日期可以随手改, 提交历史想改, 可就难多了.

---

## 9. 为了长期拥有: 第 7, 8, 9 条

前面三组要求, 都不是一两周就能见效的. 输出的习惯要养好几年, 笔记要攒好几年才有得搜, 时间跨度更是只能靠时间来攒. 所以最后这一组要保证的是: 装这些东西的容器, 本身陪得了你那么久, 不会哪天突然要钱, 装不下, 或者把你锁在里面搬不走.

### 第 7 条: 域名和访问控制好加

**去哪看.** 示例站用的是模板作者自己的域名 `sanhe.me`. 但同一个网站, 也能从另一个地址打开: [cookiecutter-pywf-kb-site-demo.pages.dev](https://cookiecutter-pywf-kb-site-demo.pages.dev/). 这个 `pages.dev` 结尾的地址, 是 Cloudflare 免费送的. 第 6 节说过, Cloudflare 是负责把网站放到网上的那家服务商, 它的这项服务叫 Cloudflare Pages. 两个地址, 内容完全一样. 换句话说, 不买域名也能上线; 买了域名, 只是多绑一个好记的门牌号.

访问控制这一块, 打开 [access-control.md](https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project/blob/main/.claude/skills/sphinx-myst-kb-site/references/access-control.md). 这是一份设计文档, 写了怎么用 Cloudflare 的邮箱验证码把网站变成私有的: 访客要先输入邮箱, 收到验证码, 填进去才能看.

**怎么试.** 分别打开两个地址的首页, 确认是同一个网站.

**边界在哪.** 读一下 access-control.md 的第一节. 它白纸黑字写着, 这套私有方案是**故意没打开** 的. 原因正是上一篇说过的那个两难: 网站一旦要求登录, 外面的 chatbot 就进不来了, 第 4 条的 `llms.txt` 和第 5 条的 AI Reader 对外人全部失效. 私有和 AI 可读, 只能二选一, 示例站选了 AI 可读.

还有一件事, 在网页上是看不出来的. 打开 [_headers](https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project/blob/main/docs/source/_extra/_headers) 这个文件, 它的作用是告诉浏览器和搜索引擎一些网页之外的附加信息. 它的第一条规则给每个页面贴了一个 `noindex` 标签, 意思是 "请搜索引擎别收录我". 所以你在 Google 上搜不到这个示例站, 但知道链接的人和 AI 照样能正常打开. 你的求职站要不要也贴这个标签? 别人搜你名字时能不能搜到你的知识库, 就看这一个决定. 第 04 篇上线之前, 会请你拍板.

### 第 8 条: 容量够用很多年

**去哪看.** 回想一下你这一路看到的所有东西: 网页, `llms.txt` 目录, 纯文本, 搜索. 它们全都是构建的时候提前生成好的文件, 网站背后没有一台服务器在跑, 也没有数据库. 这意味着没有任何东西需要你维护, 也不会有人某天找你收服务器的钱. 多写一篇文档, 不过是多几个文件而已.

**怎么试.** 数一数 `llms.txt` 里一共列了多少篇文档. 示例只有 14 篇. 文档变多时, 这份目录就是一行一行地变长, 网站的结构不会变.

**边界在哪.** 打开 [gotchas.md](https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project/blob/main/.claude/skills/sphinx-myst-kb-site/references/gotchas.md), 搜 "Redirect rules" 那一节. 它写明了两个上限: 不会失效的链接最多支持 2,000 篇文档, Cloudflare 免费版每个网站最多 20,000 个文件. 按一周写两篇算, 2,000 篇够你写将近二十年. 够用很多年, 但不是无限, 心里有个数就行.

### 第 9 条: 可移植, 内容永远是你的

**去哪看.** 你在第 5 节看过的那个 `docs/source` 目录, 就是这个知识库的全部家当. 文字是 Markdown 文件, 图片也放在里面, 比如 mermaid 那一篇的文件夹里就有一张 `architecture.svg`. 它们不需要从哪个软件里 "导出", 本来就是普通文件, 而且就在你自己的 GitHub 上. 哪天你想换个工具, 打包带走就是.

**怎么试.** 在 GitHub 上进入 `docs/source/01-feature-demo/03-mermaid-and-svg` 文件夹, 确认那张图和文档就放在一起.

**边界在哪.** 再看一眼第 4 条打开过的那份纯文本 [p/bhNtpbPvxMCO.md](https://cookiecutter-pywf-kb-site-demo.sanhe.me/p/bhNtpbPvxMCO.md), 里面有这样一种写法: `` {ref}`RMLeYqeJefsZ` ``. 这是文档之间互相链接的语法, 它是 Sphinx 这个建站工具的专属写法. 文字本身带到哪里都能读, 但这种链接写法, 换一个建站工具就得批量改一遍. 知道有这条边界就够了, 真到搬家那天, 交给 AI 批量处理就行.

---

## 10. 练习

九条都逛完了. 下面三个练习, 帮你把刚才看到的东西, 变成你自己的判断.

### 练习 1: 填满九条对照表

**目标:** 把这一篇的内容变成你自己的一张表, 并和你现在用的工具对比.

**怎么做:**

1. 画一张九行四列的表, 四列分别是: 要求, 在示例里落在哪, 你试过没有, 边界是什么.
2. 照着第 6 到 9 节, 每一条都亲手去看一遍, 试一遍, 再填进去. 别照抄教程, "落在哪" 那一格要写你实际点开的那个位置.
3. 把你在第 02 篇练习 3 里给自己现在的工具打的分, 加成第五列.

**你会观察到:**

示例在九条上基本都有落点, 而你现在的工具, 通常在第 4 条 (外人的 AI 能读), 第 5 条 (AI 带读) 和第 9 条 (可移植) 上是空的. 第五列空着的那几格, 就是这门课接下来要帮你补上的.

> **关键洞见:** 每一个 feature 都在为某一条理由干活. 说不出它为哪条理由干活的 feature, 就不值得你花时间.

### 练习 2: 用四种读者的身份找同一篇文档

**目标:** 亲手确认 `doc_id` 这串身份证号, 把上一篇说的四种读者的入口串在了一起.

**怎么做:**

1. 你自己: 在 GitHub 上找到 [Level 4](https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project/tree/main/docs/source/02-deep-nesting/01-level-2/01-level-3/01-level-4) 这个文件夹, 打开它的 `README.md`, 从最上面的身份卡里记下 `doc_id`. 再到网站上用搜索框找到同一篇, 确认页面上显示的 `doc_id` 一样.
2. 你自己的 AI: 用首页的 AI Reader 把整个网站交给 chatbot, 问它 "What is the deepest document in this knowledge base, and what is its doc_id?"
3. 别人: 用手机打开 `https://cookiecutter-pywf-kb-site-demo.sanhe.me/p/<你记下的 doc_id>`, 确认能跳到这一篇.
4. 别人的 AI: 在 `llms.txt` 里找到这一篇对应的那一行.

**你会观察到:**

同一篇文档, 四个入口, 靠同一个 `doc_id` 串在一起: GitHub 上的文件, 网站上的页面, 不会失效的链接, `llms.txt` 里的那一行.

> **关键洞见:** 人按文件夹找文档, 网站和 AI 都只认 `doc_id`. 它是整个知识库的主心骨.

### 练习 3: 让别人的 AI 读你

**目标:** 站在访客那一边, 体验 AI Reader 和 `llms.txt` 有多省事.

**怎么做:**

1. 打开 [Anatomy of a Document](https://cookiecutter-pywf-kb-site-demo.sanhe.me/p/NaHsHTYtOvMO), 用标题下面的 AI Reader 把它交给 chatbot. 读完后问: "Which files in a document folder do not reach the website, and why?" 再对照原文, 检查它答得对不对.
2. 打开一个新的 chatbot 对话, 发给它: "Read https://cookiecutter-pywf-kb-site-demo.sanhe.me/llms.txt, the index of a knowledge base. Which document explains how to link from one document to another, and what syntax does it use? Cite the page you used."
3. 看它找到的是哪一篇, 给出的语法是什么.

**你会观察到:**

第 1 步, 它应该答出 `plan.md` 和 `resources/` 不会上网站. 第 2 步, 它应该先读目录, 再挑出 MyST Markdown Basics 那一篇读全文, 告诉你用 `` {ref}`<doc_id>` `` 来链接, 并附上出处. 如果你用的 chatbot 不能上网读网页, 这一步会失败, 换一个能读的再试.

> **关键洞见:** 你不用猜对方会问什么. 只要每篇身份卡上的 `description` 写清楚了, 他的 AI 自己会找到该读的那几篇.

---

## 11. 回顾: 我们学到了什么

先看上一篇那张四种读者的表, 现在每一格都在示例里找到了入口:

| | 人 | AI agent |
| :--- | :--- | :--- |
| **自己** | GitHub 上的文件夹, 网站的目录树, 搜索框, 不会失效的链接 | `CLAUDE.md` 和写作 skill 帮你写, 查询 skill 和首页 AI Reader 帮你查 |
| **别人** | 不会失效的链接, 每页的 AI Reader | `llms.txt` 目录, `/p/<doc_id>.md` 纯文本, 不用登录 |

再看九条要求, 在示例里各自落在哪:

| 组 | 要求 | 落点 |
| :--- | :--- | :--- |
| 为了输出 | 1 AI native | `CLAUDE.md`, `.claude/skills` 里的 `blog-intake`, `blog-plan`, `blog-write` |
| | 2 不在电脑前也能写 | `deploy-doc.yml`, 推到 `main` 即自动发布 |
| 为了找得到 | 3 自己和自己的 AI 找得到 | 搜索框, `/p/<doc_id>`, `sphinx-myst-kb-query` |
| 为了被验证 | 4 别人的 AI 能读 | `llms.txt`, `/p/<doc_id>.md` |
| | 5 AI 带读 | 每页标题下的 AI Reader |
| | 6 呈现完整 | Feature Demo 里的图表, 组件, notebook |
| 为了长期拥有 | 7 域名和访问控制 | 自有域名加 `pages.dev`, access-control.md, `_headers` |
| | 8 容量 | 全是静态文件, 上限写在 gotchas.md |
| | 9 可移植 | `docs/source` 里的普通文件, 边界是 `{ref}` 写法 |

---

## 12. 导师寄语

**为什么这个练习重要:**

很多人搭网站, 是打开一个空白模板之后, 才开始琢磨 "这个按钮是干嘛的". 你现在走的是反方向: 先有了三条理由, 再推出九条要求, 然后在一个真实的成品里, 把每一条都亲手找到了. 到了第 04 篇, 你面对的每一个配置项, 都能对上这张表里的某一格, 不会再有 "照着说明书乱按" 的感觉.

还有一件事别忘了. 你刚才扮演的那位 hiring manager 和他的 AI, 就是你将来要打动的人. 你亲身体验过他们读你有多省事, 写自己的知识库时, 自然就会替他们着想.

**关键洞见:**

- 九条要求不是一堆功能, 而是三条理由的落地. 每一个 feature 都该说得出它在为哪条理由干活.
- 边界和功能一样重要. 示例站故意没开私有, 是在 "私有" 和 "AI 可读" 之间做了取舍, 你自己也会碰上同样的选择.
- 给 AI 的入口不需要额外写. 每篇身份卡上的 `description` 写好了, `llms.txt` 这份目录就是自动生成的.

**下一步:**

成品长什么样, 每一部分为什么存在, 你现在都清楚了. 下一篇, 我们先讲懂这些设计为什么是这样, 再让 AI 带你用同一个模板, 搭出一个属于你自己的知识库.

---

## 13. 速查

**示例站的几个入口:**

| 用途 | 地址 |
| :--- | :--- |
| 首页 | `https://cookiecutter-pywf-kb-site-demo.sanhe.me/` |
| 免费地址 | `https://cookiecutter-pywf-kb-site-demo.pages.dev/` |
| 给 AI 的目录 | `https://cookiecutter-pywf-kb-site-demo.sanhe.me/llms.txt` |
| 不会失效的链接 | `https://cookiecutter-pywf-kb-site-demo.sanhe.me/p/<doc_id>` |
| 纯文本全文 | `https://cookiecutter-pywf-kb-site-demo.sanhe.me/p/<doc_id>.md` |
| 源文件 | `https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project` |

**关键文件:**

- `docs/source/<分类>/<文档>/README.md`: 一篇文档, 最上面的 front matter (身份卡) 里有 `doc_id` 和 `description`.
- `docs/source/<分类>/<文档>/plan.md`: 写作计划, 不上网站.
- `CLAUDE.md`: 写给 AI agent 的说明书.
- `.claude/skills/`: 写作, 查询, 维护网站用的 skill.
- `.github/workflows/deploy-doc.yml`: 推到 `main` 即自动发布.
- `docs/source/_extra/_headers`: 给网页附加信息的文件, `noindex` 就写在这里.
