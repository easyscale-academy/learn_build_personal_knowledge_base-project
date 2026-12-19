---
description: "不装任何东西, 拿着上一篇的三条理由和九条要求, 逐条在一个现成的示例知识库里找到它们落在哪里, 亲手试一遍, 也看清每条的边界. 学完你能指着示例 repo 和示例网站, 说出每一条要求是靠什么实现的."
---

# 对照九条要求逛一遍示例知识库

> 上一篇讲了为什么, 这一篇去看怎么做到的. 九条要求, 每一条都在示例里找到它的落点.

## 1. 概览

上一篇从三条理由推出了九条要求. 道理听懂了, 但 "AI native", "别人的 AI 能读" 这些话, 落到一个真实的知识库里到底长什么样? 这一篇我们去一个已经搭好的示例里, 一条一条地找.

这个示例是用这门课的模板生成的, 它有两张脸:

| | 地址 | 是什么 |
| :--- | :--- | :--- |
| 源文件 | [GitHub 上的 repo](https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project) | 作者写的所有文件, 以及让网站跑起来的配置 |
| 网站 | [cookiecutter-pywf-kb-site-demo.sanhe.me](https://cookiecutter-pywf-kb-site-demo.sanhe.me/) | 每次往 repo 推送, 网站自动重新生成 |

这一篇的结构和上一篇第 10 节的九条要求一一对应, 分成同样的四组. 每一条都回答三个问题:

- **去哪看.** 它落在 repo 或网站的哪个位置.
- **怎么试.** 你亲手做一下, 确认它真的管用.
- **边界在哪.** 上一篇说过每条都有边界, 在示例里也找得到证据.

只需要浏览器和一个能读网页的 chatbot, 不用装任何东西. 第 04 篇开始, 你会用同一个模板生成一个属于你自己的版本.

先提醒一点: 示例站里的文章, 内容都是在演示网站本身的功能, 比如怎么写表格, 怎么画图. **这一篇看的是机制, 不是内容.** 你自己的知识库里, 放的会是上一篇练习 4 里挖出来的那些东西.

---

## 2. 学习目标

上一篇的九条要求, 如果只停留在纸面上, 到了第 04 篇动手配置的时候, 你会觉得自己在照着说明书乱按. 先在成品里把每一条都找到, 试过一遍, 你就知道后面每一步配置在为哪条要求服务, 出了问题也知道该去哪里找.

学完这个 Task, 你将能够:

1. 说清楚一篇文档在 GitHub 上是哪个文件夹, 在网站上是哪个页面, 两者靠什么对应.
2. 指出示例 repo 里支撑 "输出" 的那些东西: 给 agent 的说明, 收素材, 理思路, 写正文的 skill, 以及推送即发布的流程.
3. 用搜索, 不会失效的链接和 AI Reader, 分别以作者和访客的身份找到同一篇文档.
4. 把 `llms.txt` 交给 AI, 让它在整个网站里找到答案并给出出处.
5. 对九条要求中的每一条, 说出它在示例里落在哪里, 边界在示例里怎么体现.

---

## 3. 前置知识

- 读完第 02 篇, 手边有你在练习 3 里做的九条打分表.
- 有一个能读网页的 chatbot: Claude, ChatGPT 或 Gemini 都行, 免费版一般就够.
- 最好手边有一部手机.

---

## 4. 你将构建或学到什么

学完你会有一张填满的九条对照表: 每一条要求, 在示例里落在哪, 你试过没有, 边界是什么. 把它和你在第 02 篇给自己现在的工具打的分放在一起, 差距在哪里一目了然. 第 04 篇开始, 你要做的就是把这张表上的每一格, 在你自己的知识库里也填上.

---

## 5. 先认识地基: 一篇文档就是一个文件夹

九条要求都建立在同一个地基上, 先把它看清楚.

打开 repo 里的 [docs/source 目录](https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project/tree/main/docs/source), 你会看到几个带编号的文件夹. 这个知识库只有一条组织规则: **一篇文档就是一个文件夹, 文件夹里放一个 `README.md`.** 文件夹可以一层套一层, 这就是网站左边的目录树.

点开 [03-ungrouped/document-anatomy](https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project/tree/main/docs/source/03-ungrouped/document-anatomy), 这是一篇专门解剖 "一篇文档长什么样" 的示例. 里面有两个文件:

- `README.md`: 文档本身, 会变成网页.
- `plan.md`: 作者动笔之前的写作计划, 留在 repo 里, 但不会出现在网站上.

再点开 `README.md`, 看最上面夹在两行 `---` 之间的几行. 这叫 front matter, 是这篇文档的元数据, 其中两个字段最重要:

| 字段 | 是什么 | 后面哪几条要求靠它 |
| :--- | :--- | :--- |
| `doc_id` | 12 个随机字母, 这篇文档的身份证号, 一辈子不变 | 第 3 条的不会失效的链接, 第 4 条的纯文本地址 |
| `description` | 两句话: 这篇讲什么, 是一篇什么样的文档 | 第 3, 4 条的 `llms.txt` 索引, 帮 AI 判断要不要读这篇 |

记住 `doc_id`. 后面你会反复看到, 人看文件夹, 而网站和 AI 都认 `doc_id`.

---

## 6. 为了输出: 第 1, 2 条

上一篇的理由一是 "输出才是真学会". 这一组要求让输出这件事尽可能顺手.

### 第 1 条: AI native

**去哪看.** 打开 repo 根目录的 [CLAUDE.md](https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project/blob/main/CLAUDE.md). 这是写给 AI agent 的说明书: agent 打开这个 repo 时会先读它, 知道这里的规矩是什么, 该用哪个 skill 做什么事. 再打开 [.claude/skills 目录](https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project/tree/main/.claude/skills), 里面是一个个 skill, 也就是教 agent 做某件事的说明.

和写作有关的是这几个, 正好对应输出的几个阶段:

| skill | 做什么 | 对应输出的哪一步 |
| :--- | :--- | :--- |
| `blog-intake` | 把网页文章, PDF, YouTube 视频的字幕等素材收进来, 存到文档的 `resources/` 下 | 输入: 把你看过的东西存下来 |
| `blog-plan` | 和你一起理思路, 写进 `plan.md`: 核心观点是什么, 要点按什么顺序 | 输出的核心: 判断重点, 走完推演 |
| `blog-write` | 根据 `plan.md` 和素材, 用你的口吻写成完整的文章 | 把想清楚的东西写成文字 |
| `sphinx-myst-kb-site` | 搭网站, 改网站, 加文档, 修链接 | 维护容器本身 |

注意中间那一步. `plan.md` 就是上一篇说的 "判断哪些重要, 走完推演" 落在纸上的地方. 打开 document-anatomy 文件夹里的 [plan.md](https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project/blob/main/docs/source/03-ungrouped/document-anatomy/plan.md), 你会看到它写了这篇的读者是谁, 核心观点是什么. 这一步必须是你和 agent 对话完成的, 不是 agent 替你想的.

**怎么试.** 在 `.claude/skills` 下点开 `blog-plan`, 读它的 `SKILL.md` 开头那段描述. 看看它在什么情况下会被叫起来, 会问你什么.

**边界在哪.** 同一个目录下还有一个 `sanhe-blog-language-style`, 它是模板作者本人的中文写作风格. 你写英文, 而且要用你自己的口吻, 所以以后要换成你自己的. 第 04 篇写第一篇时会换掉它.

### 第 2 条: 人不在电脑前也能写

**去哪看.** 打开 [.github/workflows/deploy-doc.yml](https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project/blob/main/.github/workflows/deploy-doc.yml). 不用看懂每一行, 只看开头: 每次有改动推到 `main`, GitHub 就会自动构建网站, 发布到 Cloudflare. 整个过程不需要任何人坐在电脑前.

这意味着, 任何能改 GitHub 上文件的东西, 都能更新你的网站: 你在电脑上用的 agent, 手机上连着 GitHub 的云端 agent, 甚至 GitHub 网页上的编辑按钮.

**怎么试.** 打开 repo 的 [Actions 页面](https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project/actions/workflows/deploy-doc.yml), 你会看到一排运行记录, 每一条对应一次推送和一次自动发布, 带着时间和结果.

**边界在哪.** 同一个页面也说明了边界: 每一次推到 `main` 都会直接发布. 这个知识库没有草稿区, 合并就上线. 所以在手机上让 agent 写的东西, 要先看一遍再合并. 第 05 篇会讲具体怎么做.

---

## 7. 为了找得到, 用得上: 第 3 条

上一篇的理由二是 "找不到的笔记等于没写", 而且你自己的 AI 也要能用上.

### 第 3 条: 自己和自己的 AI 随时找得到

**去哪看, 作者本人.** 打开 [示例站首页](https://cookiecutter-pywf-kb-site-demo.sanhe.me/), 你看到的就是 repo 里那堆文件夹生成的网站. 日常要用的有三样:

- **左边的目录树**, 和 `docs/source` 下的文件夹一层对一层.
- **左边栏顶部的搜索框**, 边打字边出结果, 标题和正文都会搜.
- **右边的 "On this page"**, 列出当前页面的小节.

找到了还要能放心地引用. 打开 [MyST Markdown Basics](https://cookiecutter-pywf-kb-site-demo.sanhe.me/01-feature-demo/01-myst-markdown/README), 看地址栏, 网页地址就是文件夹路径. 哪天作者把这个文件夹挪到别处, 这个地址就变了, 你笔记里, 邮件里引用过的链接全都会失效.

解决办法在标题旁边那一排小按钮里:

| 按钮 | 作用 |
| :--- | :--- |
| `ID bhNtpbPvxMCO` | 复制这篇的 `doc_id` |
| `Copy link` | 复制这篇不会失效的链接 |
| `Copy raw link` | 复制这篇的纯文本地址, 给 AI 用 |
| `raw ↗` | 直接打开纯文本 |

点 `Copy link`, 你会得到 [cookiecutter-pywf-kb-site-demo.sanhe.me/p/bhNtpbPvxMCO](https://cookiecutter-pywf-kb-site-demo.sanhe.me/p/bhNtpbPvxMCO). 打开它, 网站会自动跳到真正的页面. 文件夹挪到哪里, 它都跟着跳到哪里, 因为它认的是 `doc_id`, 不是路径.

**去哪看, 你自己的 AI.** 回到 repo 的 `.claude/skills`, 打开 [sphinx-myst-kb-query](https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project/blob/main/.claude/skills/sphinx-myst-kb-query/SKILL.md). 它教你的 agent 怎么查你的知识库: 先读整个网站的索引, 挑出相关的几篇读全文, 回答你的问题并附上出处. 你在任何一个项目里问 agent "我的知识库里怎么说的", 它都能这样去查.

**怎么试.** 在搜索框里搜 `mermaid`. 再用手机打开首页, 目录和本页导航会收进左上角和右上角的菜单, 搜索照样能用, 不需要装 app. 最后点首页标题下面那个写着 "Ask AI about this whole knowledge base" 的链接, 按页面提示把提示词交给你的 chatbot, 问它 "Which document shows how to draw a diagram?" 你没装任何 skill, 也能体验一次 "让 AI 在我的知识库里找东西".

**边界在哪.** 这一条在示例里没有明显的边界. 唯一要养成的习惯是: 引用自己的文档时, 永远用 `/p/<doc_id>` 这种链接.

---

## 8. 为了被验证: 第 4, 5, 6 条

上一篇的理由三是 "求职时它就是能力证明". 这一组要求让别人和别人的 AI 都能快速读懂你.

### 第 4 条: 别人的 AI 也容易读

**去哪看.** 打开 [llms.txt](https://cookiecutter-pywf-kb-site-demo.sanhe.me/llms.txt), 这是一份纯文本的目录. 每篇文档一行: 标题, 一个以 `.md` 结尾的地址, 以及那两句 `description`. 缩进表示目录层级. AI 读完这一份, 就知道整个网站有什么, 每篇讲什么.

再打开 [p/bhNtpbPvxMCO.md](https://cookiecutter-pywf-kb-site-demo.sanhe.me/p/bhNtpbPvxMCO.md), 看到的是这篇文档的纯文本, 没有任何网页排版. 把它和 [GitHub 上同一个文件](https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project/blob/main/docs/source/01-feature-demo/01-myst-markdown/README.md) 对比, 内容是一样的. `llms.txt` 里所有的地址都是这种 `/p/<doc_id>.md`, 和第 3 条的链接一样认 `doc_id`, 文件夹怎么搬都不会失效.

**怎么试.** 用浏览器的隐身窗口打开这两个地址, 确认不需要任何登录. 这一点很关键: 别人的 AI 是从它自己的服务器上来读的, 它没法替谁登录.

**边界在哪.** 往下翻 `llms.txt`, 你会看到 "Feature Demo", "Deep Nesting" 这些演示文档也全列在里面. `llms.txt` 会列出网站上的每一篇, 没法单独藏起某一篇. 所以你的知识库里, 只放你愿意让任何人看到的东西.

### 第 5 条: AI 带读

**去哪看.** 回到 MyST Markdown Basics 这一篇, 标题下面有一行 `🌐 AI Reader`, 后面跟着 "Open in Claude, ChatGPT, or Gemini". 每一篇文档都有这一行.

**怎么试.** 假装你是一位收到链接的 hiring manager. 点那个链接, 会打开一个中转页面, 里面已经准备好了提示词. 按页面提示复制, 打开你常用的 chatbot 粘贴进去. 这段提示词让 chatbot 读这篇文档的纯文本全文, 用英文完整重写一遍给你看, 然后等你提问. 读完后接着问: "How do I link from this document to another one?"

访客不需要装任何东西, 也不需要知道 `llms.txt` 是什么, 点一下就能让他自己信任的 AI 来读你.

**边界在哪.** 现成的提示词只管阅读和问答. 上一篇说的那种 "对照我的 JD 评估这个人" 的提示词, 示例里没有. 第 06 篇设计首页时, 你要自己写一段.

### 第 6 条: 呈现完整

**去哪看.** 一个能证明能力的知识库, 常常要放架构图, 表格, 代码, 甚至数据分析的 notebook. 示例站的 Feature Demo 分类就是专门演示这些的, 挑三篇看看:

- [sphinx-design Components](https://cookiecutter-pywf-kb-site-demo.sanhe.me/01-feature-demo/02-sphinx-design/README): 卡片, 网格, 标签页.
- [mermaid and SVG](https://cookiecutter-pywf-kb-site-demo.sanhe.me/01-feature-demo/03-mermaid-and-svg/README): 用文字画出来的流程图, 以及 SVG 图片.
- [Jupyter Notebook](https://cookiecutter-pywf-kb-site-demo.sanhe.me/01-feature-demo/04-jupyter-notebook/README): 带运行结果的 notebook, 直接成为一篇文档.

**怎么试.** 打开 mermaid 那一篇, 再点 `raw ↗` 看它的纯文本. 你会发现那张图在源文件里只是几行文字. 对你来说好写好改, 对 AI 来说也读得懂.

**边界在哪.** 这一条在示例里没有明显的边界.

### 顺带一提: Git 历史就是时间线

上一篇说, "时间跨度" 是最难伪造的证据. 打开 repo 的 [提交记录](https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project/commits/main), 每一次修改都带着日期. 示例 repo 的历史很短, 因为它只是一个示例; 但你的知识库如果放在公开的 repo 里, 一年后这一页就是你持续输出的证明. 文档里写的日期可以随手改, 提交历史改起来就难多了.

---

## 9. 为了长期拥有: 第 7, 8, 9 条

前三组都要花好几年才见效, 这一组保证这个容器能陪你那么久.

### 第 7 条: 域名和访问控制好加

**去哪看.** 示例站用的是模板作者自己的域名 `sanhe.me`. 但同一个网站, 也能从 Cloudflare 免费给的地址打开: [cookiecutter-pywf-kb-site-demo.pages.dev](https://cookiecutter-pywf-kb-site-demo.pages.dev/). 两个地址, 内容完全一样. 也就是说, 不买域名也能上线, 买了域名只是多绑一个好记的地址.

访问控制的部分, 打开 [access-control.md](https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project/blob/main/.claude/skills/sphinx-myst-kb-site/references/access-control.md). 这是一份设计文档, 写了怎么用 Cloudflare 的邮箱验证码把网站变成私有的.

**怎么试.** 分别打开两个地址的首页, 确认是同一个网站.

**边界在哪.** 读 access-control.md 的第一节. 它明确写着这套私有方案**故意没有打开**, 原因正是上一篇说的: 一旦要求登录, AI Reader 和 `llms.txt` 对外面的 chatbot 就失效了. 私有和 AI 可读只能选一头, 示例站选了 AI 可读.

另外还有一件网页上看不出来的事. 打开 [_headers](https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project/blob/main/docs/source/_extra/_headers) 这个文件, 第一条规则给每个页面加了 `noindex`, 意思是请搜索引擎别收录. 所以你在 Google 上搜不到这个示例站, 但知道链接的人和 AI 都能正常打开. 你的求职站要不要也这样, 第 04 篇上线前要你做决定.

### 第 8 条: 容量够用很多年

**去哪看.** 回想一下你刚才看到的所有东西: 网页, `llms.txt`, 纯文本, 搜索. 它们全都是构建时提前生成好的文件, 网站背后没有服务器在跑, 也没有数据库. 你不需要维护任何东西, 一篇文档就是多几个文件而已.

**怎么试.** 数一数 `llms.txt` 里列了多少篇文档. 示例只有 14 篇; 文档变多时, 它就是一行一行地变长, 网站的结构不会变.

**边界在哪.** 打开 [gotchas.md](https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project/blob/main/.claude/skills/sphinx-myst-kb-site/references/gotchas.md), 搜 "Redirect rules" 那一节. 它写明了两个上限: 不会失效的链接最多 2,000 篇, 免费版每个网站 20,000 个文件. 够写很多年, 但不是无限.

### 第 9 条: 可移植, 内容永远是你的

**去哪看.** 你在第 5 节看到的 `docs/source` 目录, 就是这个知识库的全部内容. 文字是 Markdown 文件, 图片也在里面, 比如 mermaid 那一篇的文件夹里就有一张 `architecture.svg`. 不需要从哪里导出, 它们本来就是普通文件, 在你自己的 GitHub 上.

**怎么试.** 在 GitHub 上进入 `docs/source/01-feature-demo/03-mermaid-and-svg` 文件夹, 确认那张图和文档放在一起.

**边界在哪.** 再看一眼第 4 条打开过的 [p/bhNtpbPvxMCO.md](https://cookiecutter-pywf-kb-site-demo.sanhe.me/p/bhNtpbPvxMCO.md), 里面有这样的写法: `` {ref}`RMLeYqeJefsZ` ``. 这是文档之间互相链接的语法, 它属于 Sphinx 这个建站工具. 文字本身带到哪里都能读, 但这些链接写法, 换一个建站工具就得批量转换. 知道有这条边界就够了, 真要搬家时, 让 AI 批量处理.

---

## 10. 练习

### 练习 1: 填满九条对照表

**目标:** 把这一篇的内容变成你自己的一张表, 并和你现在的工具对比.

**怎么做:**

1. 画一张九行四列的表: 要求, 在示例里落在哪, 你试过没有, 边界是什么.
2. 照着第 6 到 9 节, 每一条都亲手去看一遍, 试一遍, 再填进去. 不要只抄教程, 落点要写你实际点开的那个位置.
3. 把你在第 02 篇练习 3 里给自己现在的工具打的分, 加成第五列.

**你会观察到:**

示例在九条上基本都有落点, 而你现在的工具通常在第 4, 5, 9 条上是空的. 第五列空着的那几格, 就是这门课接下来要帮你补上的.

> **关键洞见:** 每一个 feature 都在为某一条理由服务. 说不出服务哪条理由的 feature, 就不值得你花时间.

### 练习 2: 用四种读者的身份找同一篇文档

**目标:** 亲手确认 `doc_id` 把四种读者的入口串在一起.

**怎么做:**

1. 你自己: 在 GitHub 上找到 [Level 4](https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project/tree/main/docs/source/02-deep-nesting/01-level-2/01-level-3/01-level-4) 这个文件夹, 打开它的 `README.md`, 记下 `doc_id`. 再在网站上用搜索框找到同一篇, 确认页面上的 `doc_id` 一样.
2. 你自己的 AI: 用首页的 AI Reader 把整个网站交给 chatbot, 问它 "What is the deepest document in this knowledge base, and what is its doc_id?"
3. 别人: 用手机打开 `https://cookiecutter-pywf-kb-site-demo.sanhe.me/p/<你记下的 doc_id>`, 确认能跳到这一篇.
4. 别人的 AI: 在 `llms.txt` 里找到这一篇对应的那一行.

**你会观察到:**

同一篇文档, 在四个入口用同一个 `doc_id` 串在一起: GitHub 上的文件, 网站上的页面, 不会失效的链接, `llms.txt` 里的那一行.

> **关键洞见:** 人看文件夹, 网站和 AI 都认 `doc_id`. 它是整个知识库的主键.

### 练习 3: 让别人的 AI 读你

**目标:** 体验 AI Reader 和 `llms.txt` 对访客有多省事.

**怎么做:**

1. 打开 [Anatomy of a Document](https://cookiecutter-pywf-kb-site-demo.sanhe.me/p/NaHsHTYtOvMO), 用标题下面的 AI Reader 把它交给 chatbot. 读完后问: "Which files in a document folder do not reach the website, and why?" 对照原文检查回答.
2. 打开一个新的 chatbot 对话, 发给它: "Read https://cookiecutter-pywf-kb-site-demo.sanhe.me/llms.txt, the index of a knowledge base. Which document explains how to link from one document to another, and what syntax does it use? Cite the page you used."
3. 看它找到的是哪一篇, 给出的语法是什么.

**你会观察到:**

第 1 步它应该答出 `plan.md` 和 `resources/` 不会上网站. 第 2 步它应该先读索引, 再挑出 MyST Markdown Basics 那一篇读全文, 告诉你用 `` {ref}`<doc_id>` `` 来链接, 并附上出处. 如果你用的 chatbot 不能上网读网页, 这一步会失败, 换一个能读的再试.

> **关键洞见:** 你不用知道对方会问什么. 只要每篇的 `description` 写清楚了, 他的 AI 自己会找到该读的那几篇.

---

## 11. 回顾: 我们学到了什么

四种读者在示例里各自的入口:

| | 人 | AI agent |
| :--- | :--- | :--- |
| **自己** | GitHub 上的文件夹, 网站的目录树, 搜索框, 不会失效的链接 | `CLAUDE.md` 和写作 skill 帮你写, 查询 skill 和首页 AI Reader 帮你查 |
| **别人** | 不会失效的链接, 每页的 AI Reader | `llms.txt`, `/p/<doc_id>.md` 纯文本, 不用登录 |

九条要求在示例里的落点:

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

很多人搭网站, 是在打开一个空白模板之后才开始想 "这个按钮是干嘛的". 你现在反过来: 先有了三条理由, 再推出九条要求, 然后在一个真实的成品里把每一条都找到了. 到了第 04 篇, 你面对的每一个配置项, 都能对上这张表里的某一格. 而你刚才扮演的那位访客和他的 AI, 就是你将来要打动的人. 你亲身体验过他们有多省事, 写自己的知识库时就会自然地替他们着想.

**关键洞见:**

- 九条要求不是一堆功能, 而是三条理由的落地. 每一个 feature 都该说得出它服务哪条理由.
- 边界和功能一样重要. 示例站故意没开私有, 是在两头之间做了取舍, 你也会遇到同样的选择.
- 给 AI 的入口不需要额外写, 只要每篇的 `description` 写好, 索引就是自动生成的.

**下一步:**

你已经知道成品长什么样, 也知道每一部分为什么存在. 下一篇我们用同一个模板, 生成一个属于你自己的知识库, 先在你的电脑上跑起来.

---

## 13. 速查

**示例站的几个入口:**

| 用途 | 地址 |
| :--- | :--- |
| 首页 | `https://cookiecutter-pywf-kb-site-demo.sanhe.me/` |
| 免费地址 | `https://cookiecutter-pywf-kb-site-demo.pages.dev/` |
| 给 AI 的索引 | `https://cookiecutter-pywf-kb-site-demo.sanhe.me/llms.txt` |
| 不会失效的链接 | `https://cookiecutter-pywf-kb-site-demo.sanhe.me/p/<doc_id>` |
| 纯文本全文 | `https://cookiecutter-pywf-kb-site-demo.sanhe.me/p/<doc_id>.md` |
| 源文件 | `https://github.com/MacHu-GWU/cookiecutter_pywf_kb_site_demo-project` |

**关键文件:**

- `docs/source/<分类>/<文档>/README.md`: 一篇文档, 顶部的 front matter 里有 `doc_id` 和 `description`.
- `docs/source/<分类>/<文档>/plan.md`: 写作计划, 不上网站.
- `CLAUDE.md`: 写给 AI agent 的说明书.
- `.claude/skills/`: 写作, 查询, 维护网站用的 skill.
- `.github/workflows/deploy-doc.yml`: 推到 `main` 即自动发布.
- `docs/source/_extra/_headers`: `noindex` 等网站响应头.
