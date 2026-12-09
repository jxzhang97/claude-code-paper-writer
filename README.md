# claude-code-paper-writer

A **Claude Code skill** for interactive, sentence-by-sentence academic paper revision — strips AI writing tells while preserving the author's own voice.

> 这是为 **Claude Code** 设计的 skill（skill 名 `hardworking-paper-writer`）：逐句改论文，去掉 AI 腔，留住作者本人的文风，每一句都由作者拍板。
>
> 同一套方法论的其他版本：[codex-hardworking-paper-writer](https://github.com/jxzhang97/codex-hardworking-paper-writer)（Codex）、[kimi-paper-writer](https://github.com/jxzhang97/kimi-paper-writer)（Kimi）。

---

## 核心理念：cut the slop, keep the human

stop-slop 规则能去掉让文字读起来像机器写的那些模式。可生硬地套用，同一套规则会把每位作者都磨成同一个平面，而论文的文风本身就是它值得读的一部分。

所以真正的任务更窄：**去掉 slop，留住人**。这也是这个 skill 又慢又必须交互、而不是一键重写的原因。它不推行一套统一的“好文风”，而是帮**这位**作者把**作者自己**想说的话，用作者自己的语域说得更锋利。

## 三条承诺

1. **每一句都由作者决定**：skill 只提方案，作者拍板；没有作者的明确选择，正文一个字都不改。
2. **越改越懂你**（“hardworking”的含义）：作者每一次选择、以及每一个被放弃的选项，都在透露口味。把它们折回后面的候选里，到第 30 句时需要的纠正应该比第 3 句少得多。
3. **说作者的语言**：解释、选项、改动说明都用作者聊天时用的语言；改写用论文本身的语言。

---

## 改什么：九条 stop-slop 原则

当判断用，不当清单凑。一句话可以“犯规”，却仍然是最好的版本。

1. **删填充**：开场清嗓子（“It is important to note that”）、强调拐杖（very、really、significantly）、不干活的副词。
2. **打破套路结构**：“不是 X，而是 Y”式二元对照、否定排比、戏剧化的单词碎句、设问铺垫、虚假施事。
3. **优先主动语态**：找到施事者让它当主语，“We measured”胜过“measurements were taken”。领域惯例要被动时尊重惯例。
4. **具体**：把“the results are significant”换成真正的论断；警惕 always、never、every 冒充一个真实的界。
5. **让读者在场**：具体胜过抽象，点名机制、数字、对象。
6. **变化节奏**：长短句交替；两项常常胜过三项；作者本来不用破折号就别引入。
7. **信任读者**：直接陈述发现，去掉软化和过度解释。
8. **删金句**：一句话听上去像为了被转发而设计的，就平实地重写。
9. **写给读者，不写给圈内人**：不必要的行话本身就是一种 tell，说明作者在证明自己是圈内人而不是想被读懂。有平实对应词的术语就翻译，缩写首次出现就展开，读者脑子里装不下的记号就拆开。真正承重、没有替代的领域术语保留，但让它周围的句子把另一个子领域的读者带过来。论证需要的密度留着，只为显得内行的密度删掉。

## 论文的三条红线

1. **绝不改变意思**。更紧凑却改了论断的句子就是失败。意思不只在主动词里，还在 **hedge、界、量词、单位、数字、极性、因果方向**里：把 “may be associated with” 压成 “caused” 是被拒的改写，不是文风上的胜利。
2. **数学、引用、label、已定义术语一律不动**。
3. **匹配领域语域**。Nature letter 和数学证明的 slop 长得不一样。

## 逐句之外：两个逐句改法会漏掉的缺陷

一次只看一句是必要的，但不够。有两类缺陷只有抬起头才看得见，全程都要盯着。

**用读者的眼睛读，而不是作者的。** 作者知道自己想说什么，读者手里只有纸面上的字。时不时摘掉编辑的帽子，以“懂这个领域但从没见过这篇文章”的人的身份冷读一段：哪里会卡住？没定义的术语、指代不明的代词、悄悄跳过三步的论断、五十行前引入的缩写，以及最常见的一种：**一个概念在被定义之前就被使用了**。这种前向引用对脑子里装着全文的作者几乎隐形，对第一次碰到这个词、手里没有任何锚点的读者几乎致命；而且每句话单看都没问题，所以逐句改会直接走过去。为此 skill 在通读时建一本**术语账本（term ledger）**：每个关键术语、符号、缩写的规范形式、在哪定义、是否在更早处被用过、有没有同义漂移（同一个对象一会儿叫 framework、一会儿叫 pipeline、一会儿叫 approach，是读者卡点，不是措辞多样）。判断一处改写是否真的有用，标准不是“更干净了吗”，而是“不在作者脑子里的人能看懂吗”。

**看段落，不只看句子。** 学术段落多半是从一般到具体：首句陈述本段论断，后面每句都为它挣得支撑。检查每段的首句是否真的预告了本段要交付什么；埋起来或缺失的主题句是最常见的结构缺陷，任何句子级修改都修不好。再检查段与段之间是否衔接（given-new flow），让读者从不纳闷“这段为什么接在那段后面”。两种失败都要防：缺过渡把读者丢下；反过来，用机械连接词（Furthermore、Moreover、Additionally）硬撑在本该有真实逻辑链接的地方，这本身也是 slop。

## 每句话过一遍四个透镜

- **职责（Job）**：一句只干一件事：背景、gap、方法、结果、比较、意义或局限。一句塞了两件事，就该拆开或降为从句，这通常是 Bold 档的自然方向。
- **Hedge 与动词**：hedge 放在解释句上，不放在观察句上。观察句带着数字直接陈述，“may / suggests” 挪到意义句里。动词要站在证据支撑的那一级：show / demonstrate ≫ suggest / indicate ≫ may reflect。挪 hedge、升降动词都会改变论断强度，所以只能作为**明确标注的选项**提出，绝不悄悄折进改写。
- **过度声明（Overclaim）**：标出 prove、conclusively、unprecedented、best、superior、无限定的 first，缺边界的论断，以及把相关性说成机制。给出带边界的备选（“to our knowledge”“in this system”），由作者决定。
- **二语干扰（L2 lens）**：作者母语不是英语时开启：冠词缺失或误用、逗号串联的从句链、主题-述题语序、英语该用代词处重复主题名词、“many studies have shown” 式模糊归因、hedge 低于证据强度。恢复逻辑链接时用能干活的最小连接词，绝不用机械连接词。

干净、读者能懂、又是作者本人语气的句子，不为显得勤快去硬找问题。“这句很干净，保留？”本身就是好结果。

---

## 一句话怎么改：三档候选 + 完整句 diff

需要改的句子，每次给**恰好三版**，改动距离递增；三版都遵守文风档案和术语账本（不为了变换措辞给账本里的术语引入同义词，elegant variation 本身就是 tell），而且都不改意思：

- **Light**：最小修补，只修最明显的一个 tell，结构不动。
- **Medium**：为清晰和节奏真正重写这一句。
- **Bold**：重新构思，可以和相邻句合并或换个框架。

这个梯度是故意的：作者选哪档，就告诉 skill 下一句该多激进。三版必须真的拉开，三个几乎一样的改写等于浪费这次选择。

候选先在**正文里完整展示**：原句全文 + 每个候选的完整句，用 inline diff 标出改动（~~删除线~~ 是删掉的词，**加粗**是新加的词），每个候选下一行写明档位和修了什么。例如：

> **S012 · Original:** It is important to note that the results were significantly improved.
>
> **A · Light** — cut the filler opener\
> ~~It is important to note that the~~ **The** results were significantly improved.
>
> **B · Medium** — cut filler; replace "significantly" with the number\
> ~~It is important to note that the~~ **The** results ~~were significantly improved~~ **improved by 23%**.

然后弹框只放短标签：`Light` / `Medium` / `Bold`，原句站得住时加 `Keep original`（它在正文里同样以完整原句展示，标“Changes: none”）。弹框自带的 **Other** 是作者自己的通道：

- 写的是**一整句** → 当作最终措辞原样采用；
- 写的是**一条指令**（“短一点”“引用留在句内”“我喜欢 #2 但去掉副词”）→ 这是 steering，不是选择：在**同一句**上按指令重新生成三版，并把指令记为以后的规则。

## 越改越懂你：偏好学习

- **既读选择，也读放弃**：总拒 Bold，就别再领头给 Bold；总选 Light，说明作者要的是校对而不是重写，整体缩小改动距离。
- **自由文本 steering 是最强信号**，当作常设规则，不当一次性指令。
- `style-profile.md` 持续追踪：改动激进度、人称与语态（we / 被动 / the authors）、**keep-list**（坚持保留的领域术语和口头禅）与 **kill-list**（总被删掉的词）、标点习惯（破折号、分号、括号）、hedge 习惯、是否允许拆句并句。
- 下一句的三档从作者已经表现出的激进度重新定中心，keep-list / kill-list 自动生效，已被否决的词不再提；但三档仍要拉开成真正的选择。
- **保留，不同质化**：要防的失败是每句都慢慢漂向同一种干净而通用的腔调，直到论文丢了作者。定期回看作者选择保留原句的那些句子，它们是作者文风的 ground truth；候选开始不像它们时就收手。目标是作者自己的干净原句，不是教科书理想。

## 措辞校准

[references/register-calibration.md](references/register-calibration.md) 是在 20 篇 2025 年 *Nature Communications* 开放获取论文上实测的措辞、时态、连接词规范。它是校准，不是法律，作者的领域规范永远优先：

- **`significantly` 在语料里出现 0 次**：裸 booster 都是缺了数字的论断。有统计就附上数字（“improved by 23%”“p < 0.01”），没有就是 slop；换成 notably、substantially 不算修好。
- **连接词**：However (51) ≫ Furthermore (22) > Therefore (19) > Overall / Notably (16) > In addition (13) > In contrast (6) > Moreover (4)。最好的是 given-new 已经承载逻辑、不用连接词；Notably / Importantly / Interestingly 只留给段落里唯一的关键发现；“This suggests… / These results…” 式开头每段约一次。
- **时态三分**：长期性质或背景事实用现在时；做过的具体操作用过去时；描述图用现在时。
- **诚实比较**：结果弱于 baseline 时，用 comparable 加明确让步，不悄悄升级成 superior。
- **两个小经验**：段落最后一句最容易塌（往往最长也最弱）；超过约 20 词的句子做一次职责检查，多于一个主命题就拆，而不是表面抛光。

---

## 工作流程

**Phase 0：建工作区。** 定位论文（`.tex` / `.md` / `.txt`；只有 PDF 时提示先转文本）。`.tex` 先检查有没有生效的 `\input{}` / `\include{}`，多文件论文只改主文件会被悄悄改一半，所以要么给一个合并后的单文件，要么确认范围只是这个文件。已有工作区时先核对源文件名和 SHA-256，确认是同一篇再续改。

**Phase 1：先通读，不急着改。** 读完 `working/` 全文：
- 从**现有文字**建立文风档案（句长与变化、语域、人称语态、领域惯例、标志性构造、标点习惯），这是作者还没做任何选择前的先验；
- 在 `revision-log.md` 记下**结构笔记**：每段的主题句（或“埋了 / 缺了”）、掉链子的段间过渡、术语账本；
- 按 [references/segmentation.md](references/segmentation.md) 分句并编号 `S001`、`S002`……（跳过数学、引用、label、表格、代码、注释、导言区；图表标题算正文，它们 slop 很多）；
- 开场**一次性**提问：选节奏（**每句都停** / **只停需要改的句子**，干净句自动记为 `kept` 并批量汇报），并快速校准目标期刊或读者、初始激进度、禁区章节（“别动 Methods”）、作者母语（决定是否开 L2 透镜）。

**Phase 2：逐句循环。** 显示上一句、当前句、下一句 → 判断要修什么、哪些意思部件必须保护 → 过四个透镜 → 给三档候选（正文 diff + 弹框）→ 应用到 `working/` 并记日志 → 更新文风档案 → 下一句。Bold 改写吞并了相邻句时，被吞的句子标 `merged into SXXX` 并跳过，ID 永不重排。

**段落检查点。** 每段最后一句改完，做一次轻量的段落检查：主题句是否领起并被支撑？和前后段是否衔接，还是缺过渡或只有机械连接词？有没有术语在定义前出现或偏离账本？段尾句是否塌了？有问题就照逐句的方式给段落级修改方案让作者选。多数段落会直接通过。

**节奏人性化。** 在自然断点问一句“已经改了 140 句里的 20 句，继续还是先停？”。随时可停，日志和档案让续改无缝衔接。

**断点续改。** 重新计算源文件 SHA-256 并与日志头比对：能抓住会话之间源文件被外部修改的情况，也能抓住 `paper.tex` 和 `paper.md` 同 stem 撞到同一个工作区的情况。不匹配就停下来问作者，因为继续在 `working/` 上改，作者之后拷回时会悄悄丢掉那些外部修改。匹配则从日志里常设的 **Pending decision** 小节精确恢复被打断的那一次选择，否则从第一句未审的句子接着改。

**收尾。** 汇总审了多少句、改了多少、保留多少；给出 `original/` 与 `working/` 的 diff；全部改完时**自动编译 PDF**（`.tex` 用 latexmk，`.md` 用 pandoc；图和 `.bib` 在原目录时通过 `TEXINPUTS` / `BIBINPUTS` 解决；编译失败时先用同样方式编译 `original/` 作对照，只追修订引入的错误，最多两轮，不硬磨）。提前停下时改为询问是否编译。改好的论文在 `working/`，原文件由作者自己拷回，skill 不覆盖作者的任何文件。

## 工作区

```text
<paper-stem>-revision/
├── original/            # 原文备份，永不修改
├── working/             # 实际编辑的副本
├── revision-log.md      # 源文件 SHA-256、句子地图、结构笔记与术语账本、Pending decision、逐句决定
└── style-profile.md     # 作者文风档案：语态、标点、keep/kill 词表、激进度、会话设置
```

---

## 安装

```bash
git clone git@github.com:jxzhang97/claude-code-paper-writer.git
ln -s "$(pwd)/claude-code-paper-writer" ~/.claude/skills/hardworking-paper-writer
```

或直接把本目录复制为 `~/.claude/skills/hardworking-paper-writer/`。新开的 Claude Code 会话即可使用。

## 用法

```
/hardworking-paper-writer path/to/paper.tex
```

支持 `.tex` / `.md` / `.txt`。也可以直接说“帮我逐句改这篇论文”“去掉 AI 味”“把摘要一行一行过一遍”。

## 文件结构

```
SKILL.md                              # 主流程：理念、stop-slop 原则、三条红线、透镜、Phase 0–2、续改与收尾
references/templates.md               # revision-log / style-profile 模板（含结构笔记与术语账本）
references/segmentation.md            # LaTeX / Markdown 分句规则与跳过规则
references/preference-learning.md     # 如何从作者的选择与放弃中学习口味
references/register-calibration.md    # 实测的措辞、连接词、时态与动词-证据梯校准
```

---

## 出处与许可

改编自 [caidish/cAI-tools](https://github.com/caidish/cAI-tools) 中的 `plugins/science-skill/skills/hardworking-paper-writer`（下载于 2026-07-14）。**原仓库未附开源许可证，上游内容的权利归原作者**。本仓库为其修改版，基于 GitHub 公开仓库可查看、可 fork 的平台惯例公开分享；若原作者提出异议，将立即转回私有或下架。因上游未授权，本仓库整体不附加开源许可证（`references/register-calibration.md` 除外——其内容蒸馏自 Apache-2.0 许可的 nature-skills，文内已注明来源）。

## 相对上游的本地改动

1. **选项呈现改造**：改写候选先在正文完整展示——原句 + 各候选完整句（inline diff：~~删除线~~ 标删除、**加粗** 标新增）+ 每项一行改动说明；弹框只留 Light / Medium / Bold / Keep original 短标签。
2. 模板小修复：示例状态 `done` → `kept`，与定义的状态值一致。
3. stop-slop 插件引用改为条件式，未安装该插件时不再去找失效路径。
4. 新增合并句规则：被 Bold 改写吞并的句子标记 `merged into SXXX` 并跳过，ID 永不重排。
5. 新增语言承诺：交流用作者聊天的语言，改写用论文本身的语言。
6. 开场一次性提问：选节奏（逐句都停 / 只停需要改的句子）+ 快速校准（目标期刊、禁区章节、初始激进度），记入 style-profile 的 `Session settings`。
7. **完成后自动编译 PDF**：修订全部完成时自动把 `working/` 编译成 PDF（`.tex` 用 latexmk、`.md` 用 pandoc；图/bib 在原目录时通过 `TEXINPUTS`/`BIBINPUTS` 或复制到原目录解决；先编译 `original/` 作对照，只调试修订引入的错误，最多两轮）。提前中断时改为询问是否编译。
8. **六项编辑学增强（2026-07-25，源自 Yuan1z0825/nature-skills 的 nature-polishing 对比筛选，两版同步）**：句子职责标签（一句一职，两职就拆）；first-use map 升级为**术语账本**（防作者术语漂移 + 禁止改写引入同义变体）；hedge 位置与动词-证据梯（只作带标注选项，绝不静默改）；中式英语干扰透镜（按 style-profile 的 L1 记录条件启用）；过度声明监察（只标记 + 给带边界备选）；新增 [references/register-calibration.md](references/register-calibration.md)（20 篇 2025 Nat Comms 实测措辞/时态/连接词校准，Apache-2.0 来源已注明）。逐句零新增开销，仅 Phase 1 多读一个 4KB 文件。
9. **五项健壮性升级（2026-07-17，借鉴 jxzhang97/cAI-tools 状态机版的对比结论，两版同步）**：resume 前校验源文件 SHA-256（防会话间的外部修改被静默覆盖、防 `paper.tex`/`paper.md` 同 stem 撞工作区）；Phase 0 检测多文件 LaTeX 的 `\input{}`/`\include{}`；意义保护清单补全（hedge、界、量词、单位、数字、极性、因果方向）；Keep original 选项也完整重复原句；日志常设 Pending decision 小节。运行时开销仅为每次会话 1–2 次 `shasum` + 1 次 grep，逐句循环零新增。
