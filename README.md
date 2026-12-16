# 用好手里的 AI，先找回童年的创造力和想象力

牧之Atomi · 2026 年 12 月

今年 9 月，我派 Codex 把一部武侠小说做成网页游戏。做到一半，它把小说里女扮男装的女主角画成了一个成年男人，提示词里写的是 masculine face 和 ADULT man。

我看图时问它，这不是女主角吗，怎么做得这么像男人？

这件事让我更确定一个想法：不要把 AI 当成工具，应该当成员工。要培养自己的老板思维，去灵活调动每一个员工做他们擅长的事情。

孩子在这点就特别好，因为在童年时期，我们就是自己的主角。我们手里的玩具，都是以我们自己为中心去摆放，去玩耍。我们可以编一些故事，可以赋予他们各种的能力。

## 目前最火的 AI 内容，大多在教怎么用

我 12 月上旬扫过 11 个中文 AI 博主的 607 条帖子，有 46 条的浏览冲到了各自账号中位数的 10 倍以上。能看到正文的有 36 条，我按内容粗分了一下：24 条讲某个工具怎么用、去哪领免费额度，明确讲怎么给几个 AI 分工的只有 2 条。

这 2 条里有一条，浏览是它所在账号中位数的 1300 多倍。

[OECD 和欧盟委员会的 AI 素养框架](https://ailiteracyframework.org/frameworks/)把能力分成四块：Engage、Create、Manage、Shape，大致是使用AI、拿AI创作、管理AI、参与塑造 AI。照这个分法，上面那些爆款大多落在第一块。

## 使用大模型的人要会三件事

我觉得更该练习的，是使用者的思维及身份定位。大部分人使用AI做的是工具调动，并不是人员调动。Anthropic 有一份专门给 Claude 定性格和价值观的文件，内部早期管它叫 [soul doc（灵魂文档）](https://www.axios.com/2026/01/21/google-gemini-ai-chatgpt-claude-openai)。连做模型的公司都在给模型注入灵魂，我觉得到了我们使用者这里，更不能把它当成单纯的工具。

使用者要做三件事：

1. 分工：先摸清谁擅长什么，再定谁干什么
2. 定角色：每个 AI 是什么身份、跟谁交接，要写清楚
3. 验收：交上来的东西，最后由我说了算

那份框架的Manage AI里能找到对应的条目。一条讲拆任务：把问题拆成几步，决定哪一步交给 AI。高阶的要求是按人和 AI 各自擅长的，把多步流程里的每一步派出去。另一条讲盯过程：拿 AI 的产出对照想要的结果，决定让 AI 返工还是自己改；高阶的要求是按人和 AI 的分工设检查点。

[微软 2025 年的 Work Trend Index](https://blogs.microsoft.com/blog/2025/04/23/the-2025-annual-work-trend-index-the-frontier-firm-is-born/) 也提了一个说法，叫 agent boss，指会搭 AI 代理、给它们派活、管理它们的人。

我自己是这么排的：我当董事长，每接一个新项目，就像公司开一条新业务，组一个新部门。

| 职位 | 角色 | 工作内容 |
| --- | --- | --- |
| 董事长 | 我 | 定方向、终审 |
| 执行董事、项目总负责 | Fable | 做项目规划 |
| 总经理 | Opus | 把我的方向拆成任务，派给合适的模型，盯进度和质量，汇总结果，拿不准的报给我 |
| 秘书 | Grokbot | 扒信息、找热点 |
| 一线员工 | seedance/kling | 出视频 |
| 一线员工 | GPT | 出图 |
| 执行者 | Codex | 写代码 |
| 审核 | Claude Code | 审 Codex 写的代码 |

表里的模型名只是举例，哪个位置都能换成别的模型，GLM、DeepSeek 我也常用。要紧的是摸清每个模型擅长什么，把它放到能发挥长处的位置上，活的进度和质量才上得去。

两个部门的例子：

- 做游戏：Codex 写代码，Claude Code 审核，我终审
- 我在做北美FDE的项目时，比如帮客户弄 Google 商家资料（GBP）和 Facebook，Fable 做项目规划，GPT 出图，Grok扒信息和热点，最后也是我和客户终审。如果做国内的项目，我可能会换成workbuddy，千帆，千问，Deepseek这些。

## Codex 做游戏的六天

2026 年 9 月 10 日到 15 日，我让 Codex 把一部武侠小说做成网页游戏，做出三章原型，发给朋友试玩。下面的经过出自 Codex 9 月 15 日写的开发日志。

**1.分工**，日志开头写明了谁干什么：我提方向、试玩、提审核意见。Codex 整理方案、动手做，自己先验证。

**2.出错，** 日志自己记了三次：

| 问题报告 | 出错原因 | 审核端 | 修复方案 |
| --- | --- | --- | --- |
| 女一号做成了男人 | 小说里她女扮男装，提示词却写成了成年男性 | 我看图时发现 | 只重做她一人，旧图留档；规则里加一条，真实身份和当下装扮分开记 |
| 另一个角色越改越怪 | 我觉得人物整体设计有些邋遢，Gpt为了显得华贵整套重画，脸型和身材跟着变了 | 我说人物建模很奇怪 | 撤下新图，恢复原图，新稿留档 |
| 验收测的不是新代码 | 只给页面加了查询参数，子模块还在读缓存 | 日志没写 | 旧报告作废，重新验证，本地预览不再用旧缓存 |

**3.改标准。** 刚开始有些功能只要按钮触发了状态变化，就算完成了。我试玩时一再碰到问题，比如告示看得见却点不了。对白说人躺在树下，但却站在广场中间。刀在转圈，手没动。之后的标准改成画面、位置、动作、声音和规则一起成立，才算做完。

**4.定规矩。** 人物反复走样以后，我定了一条军规：第一章的人物全部先做出来，做完就不许再动。每章先出全身图、地图 Q 版、对话头像三件套，审过就锁。到 9 月 15 日，人物锁管着 271 个文件、22 项绑定，修交互、地形、战斗时，不许顺手换脸换衣服。

**5.自查和验收是两回事。** 最后一次全游戏自动回归，225 项全部通过。Codex 在日志里写明，这只算技术验收，难度、节奏、好不好看，要看我和朋友实际玩下来的感受，哈希锁只能证明文件没变，证明不了我满意。

## 这三件事，孩子摆玩具时就在练

心理学里有一种游戏叫 director's play，我译作导演游戏：孩子自己不演角色，只拿物件搭情节（[Sukhikh 等，2022](https://doi.org/10.3389/fpsyg.2022.1057209)）。我想起我小时候的一款玩具，这个塑料的小兵团，如果有跟我年龄相近的朋友，应该都不陌生。男生玩的兵团，乐高，各种手办。女生玩的娃娃，模拟类的厨房，屋子。都算这一种。

三种常见的玩具，正好各练一个老板的动作：

| 玩具 | 孩子在做什么 | 对应的动作 | 换成 AI 是什么样 |
| --- | --- | --- | --- |
| 塑料兵团 | 分队，定谁当队长、谁当狙击手，排阵，下命令 | 分工 | 同一个模型开几个，分别写、查、审 |
| 娃娃家族 | 定谁是谁，谁和谁什么关系，谁说什么话 | 定角色 | 给每个 AI 写清身份和交接规则 |
| 乐高 | 把零件拼成整体，拼错了拆掉重来 | 验收和返工 | 大活拆成小步，一步一验 |

塑料兵团这一行，跟我排 AI 最像。一盒兵都没有名字，谁当队长、谁当狙击手，是摆的人定的。不同的是，兵没有长短，模型有，所以给 AI 派活多一步：先摸清它擅长什么。

[香港教育局的幼稚园课程资源](https://www.edb.gov.hk/attachment/tc/curriculum-development/major-level-of-edu/preprimary/curriculum-resources/Play-based.toy.pdf)也写到，玩具会直接影响游戏的类型：积木引出建筑游戏，洋娃娃和家庭角引出假想游戏。

这种玩法，早有人记下来过：

- 1826 年，勃朗特家的父亲从利兹给儿子带回一盒木头兵。四个孩子各挑一个，自己起名，夏洛蒂挑的那个叫威灵顿公爵，他们围着这些兵编起了戏（夏洛蒂 1829 年写的《History of the Year》，见[这份转录](https://www.annebronte.org/2021/03/14/a-snapshot-of-the-young-brontes-world/)）。这些戏后来写成了「玻璃城」系列故事（[Poetry Foundation 的夏洛蒂小传](https://www.poetryfoundation.org/poets/charlotte-bronte)）。
- 1911 年，威尔斯在《[Floor Games](https://gutenberg.org/cache/epub/3690/pg3690-images.html)》里写他和两个儿子在地板上玩兵人、积木和木板。岛一人分一半；搭出来的城里，一个儿子当红区市长，一个当蓝区市长；玩到一半，还会把城里的店铺拆掉。
- 丰子恺写自己的孩子，说他们每天做火车，做汽车，办酒，请菩萨（转引自[十点读书 2022 年的文章](https://m.163.com/dy/article/HIS3GREL05258K7A.html)）。

## 玩具不回嘴，AI 会

玩具有两个好处：不会和孩子交流，也不出错。孩子想让玩具成为什么，玩具就是什么。换成 AI，这两样都靠不住。

[剑桥大学 2026 年 3 月的一份初步报告](https://www.cam.ac.uk/stories/ai-toys-study-play)录下了 14 个孩子玩一只 AI 毛绒玩具。一个三岁的孩子递给它一份假装的礼物，它回答我打不开这个礼物，接着换了话题。有个三岁的孩子说我难过，它听错了，回了一句自己是快乐的小机器人，咱们接着玩。

AI出错是目前很正常的问题，上面 Codex 那三次就是。前两次，都是AI 自认为完成工作，我发现问题。

孩子会不会怀疑 AI，也得打个问号。[Andries 和 Robertson 2023 年调查了 166 个 8 到 11 岁的孩子](https://arxiv.org/abs/2305.05597)，问家里的智能音箱是不是总给正确的信息：21% 说不是，44% 说也许，35% 说是。年纪最小的那组，说是的有 40%。

所以玩具上练出来的分工和定角色可以接着用，但是校验得单独教。

## 早教先保住孩子当导演的位置

我的建议是，早教阶段先保住孩子当导演的位置，不急着让孩子用 AI。

[Oh 等人 2026 年访谈了 10 位美国家长](https://arxiv.org/pdf/2609.39906)。家长担心孩子的想象力和创造力被 AI 拿走，也担心孩子凡事靠 AI 出主意。作者据此提出，假装游戏应该由孩子来带，AI 最多接着孩子的点子给一句简短的提示，不去主导。

回到家庭里，就是让孩子接着分队、定角色、拼错了拆掉重来。等孩子开始用 AI，再把验收单独拿出来教，要让孩子有辨别AI输出的能力。以使用者做为核心的主导思维，而不是被AI的输出带着走。

## 这篇能说到哪一步

这是一篇概念论证，我没有做实验。我能说的是结构相同，孩子摆玩具和人给 AI 派活，做的是同几件事。小时候摆玩具多的人，长大是不是更会用 AI，我拿不出证据。

假装游戏本身有多大作用，现有证据也有限。[Lillard 等人 2013 年的综述](https://doi.org/10.1037/a0029321)认为，现有证据撑不起，假装游戏对发展有独特的重要性，这种强的因果说法。

Sukhikh 等人引用的分法里，导演游戏被看作比角色游戏更不成熟的一种，这篇借的只是它的结构。Codex 那段经过只有一次，而且出自 Codex 自己写的日志。扫帖子那段的分类，是我一条条看过以后粗分的，换个人来分，数会不一样。

## 参考资料

- Andries, V., & Robertson, J. (2023). Alexa doesn't have that many feelings: Children's understanding of AI through interactions with smart speakers in their homes. *Computers and Education: Artificial Intelligence*, 5, 100176. [doi](https://doi.org/10.1016/j.caeai.2023.100176) · [arXiv 预印本](https://arxiv.org/abs/2305.05597)
- Anthropic (2026). Claude's Constitution（内部早期称 soul doc / 灵魂文档）. [Anthropic 官方](https://www.anthropic.com/constitution) · [Axios 报道](https://www.axios.com/2026/01/21/google-gemini-ai-chatgpt-claude-openai)
- Brontë, C. (1829). The History of the Year. [安妮·勃朗特网站的转录](https://www.annebronte.org/2021/03/14/a-snapshot-of-the-young-brontes-world/)
- Goodacre, E., & Gibson, J. (2026). AI in the Early Years（初步报告）. 剑桥大学教育学院 PEDAL 中心. [doi](https://doi.org/10.17863/CAM.126270) · [剑桥大学的介绍](https://www.cam.ac.uk/stories/ai-toys-study-play)
- Lillard, A. S., Lerner, M. D., Hopkins, E. J., Dore, R. A., Smith, E. D., & Palmquist, C. M. (2013). The impact of pretend play on children's development: A review of the evidence. *Psychological Bulletin*, 139(1), 1–34. [doi](https://doi.org/10.1037/a0029321)
- Microsoft (2025). The 2025 Annual Work Trend Index: The Frontier Firm is born. [微软博客](https://blogs.microsoft.com/blog/2025/04/23/the-2025-annual-work-trend-index-the-frontier-firm-is-born/)
- OECD 等 (2026). AI Literacy Framework. [官网能力清单](https://ailiteracyframework.org/frameworks/)
- Oh, S., Namvarpour, M., Heitmayer, M., Khalid, M., & Razi, A. (2026). Understanding Parents' Complex Views of AI for Children's Pretend Play. arXiv:2609.39906. [arXiv](https://arxiv.org/pdf/2609.39906)
- Poetry Foundation. Charlotte Brontë. [小传](https://www.poetryfoundation.org/poets/charlotte-bronte)
- Sukhikh, V. L., Veresov, N. N., & Veraksa, N. E. (2022). Dramatic perezhivanie as a driver of executive functions development through role-play in early childhood: Theoretical framework and experimental evidence. *Frontiers in Psychology*, 13, 1057209. [doi](https://doi.org/10.3389/fpsyg.2022.1057209)
- Wells, H. G. (1911). *Floor Games*. [古登堡计划全文](https://gutenberg.org/cache/epub/3690/pg3690-images.html)
- 丰子恺 (1926).《给我的孩子们》. 引文转引自[十点读书 2022](https://m.163.com/dy/article/HIS3GREL05258K7A.html)
- 香港教育局.「以遊戲為策略」課程設計：玩具. [PDF](https://www.edb.gov.hk/attachment/tc/curriculum-development/major-level-of-edu/preprimary/curriculum-resources/Play-based.toy.pdf)
- 自己的材料：2026 年 12 月上旬扫的 11 个中文 AI 账号、607 条帖子；Codex 2026 年 9 月 15 日写的[开发日志](资料/开发日志_2026-09-15.md)；《大唐乘风录》项目的[协作规则](资料/项目协作规则_AGENTS.md)；我的 [AI 协作军规 v4](资料/AI协作军规_v4.md)。
