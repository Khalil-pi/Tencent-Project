# 关键对话记录文档
## 一、主页面操作问题
### 1. 提示词
在使用中我发现以下问题：1、主页面的操作逻辑有问题，写完批注后记录仍会停留在摘录卡片下，那批注列表的意义是什么呢2、功能前不需要加入1234的序号3、现在的逻辑是思维导图下能创建不同的根结点，但无法按书分类，我认为可以先分很多书，每本书下可以按不同的章节创建根结点

### 2. AI回答

```
```Length limit reached. DeepSeek can only read the first 96%.

Thought for 16 seconds

三个问题都成立，而且第 1 个和第 3 个是产品结构问题，不是小修小补。先给判断，再给分步提示词。建议按 **问题 2 → 问题 1 → 问题 3** 的顺序改，每次改完验收再下一步。

## 一、问题判断

### 问题 1：摘录卡片和批注列表重复

你说得对。现在“写笔记”视图的摘录卡片保存批注后，批注正文完整显示；切到“批注列表”，同样的内容又完整显示一遍。两个视图职责重叠，批注列表看起来只是“换个地方再看一遍”。

**建议的分工**：

- **写笔记视图**：负责“原文 → 引用 → 写批注”的编辑流程。摘录卡片保存批注后，批注正文默认折叠成**一行摘要**（前 40 字 + …），旁边放“展开”和“编辑”；不展开就看不到全文。
    
- **批注列表视图**：负责完整回顾和整理，显示全部批注正文、支持排序。
    
- 摘录卡片摘要旁加一个“在批注列表查看”的小链接，点击切换视图并定位到对应条目。
    

这样写笔记视图更紧凑，批注列表有独立价值，重复感消失。

### 问题 2：去掉 01/02/03/04 序号

简单。`.step-badge` 元素和对应 CSS 直接删掉，面板标题保留即可。桌面和移动端都要删，别只删 HTML 不删 CSS。

### 问题 3：思维导图按书分类

现在多根节点是平铺的，根 = 主题，没有“书”这一层。你要的是 **书 → 章节（根）→ 子节点**。

**建议的数据模型**：给节点加 `type` 字段，书和章节都是节点，整棵树保持统一。

- 书节点：`parentId === null`，`type: 'book'`，文字是书名。
    
- 章节节点：`parentId` 指向书节点，`type: 'chapter'`，文字是章节名。
    
- 普通节点：`parentId` 指向章节或普通节点，`type` 可省略。
    

这样布局、渲染、删除都复用现有逻辑，只需要区分层级样式和按钮文案。

**旧数据迁移**：现有根节点都没有 `type`，迁移时创建一本“未分类”书，把所有旧根节点 `parentId` 改成这本书的 id、`type` 改成 `chapter`。不丢数据。

**布局**：书节点垂直排列，书之间用 `bookGap`（比 `rootGap` 大）；每本书内的章节垂直排列，章节之间用 `rootGap`；章节内部正常树布局。

**UI**：头部按钮从“新建主题”改成“新建书籍”；书节点的操作按钮是“添加章节”；章节节点和普通节点是“添加子节点”；不能删除最后一本书。

## 二、问题 2 提示词（先做，最简单）

先备份当前文件，再交给 WorkBuddy：

text

请在我现有的 reading-notes.html 基础上做增量修改，只去掉面板标题前的 01/02/03/04 序号，保留其他功能不变。
【1. 删除 step-badge 元素】
- 删除 HTML 中所有 class="step-badge" 的 span 元素（原文区、摘录卡片、批注列表、思维导图四个面板头部各有一个）。
- 删除 CSS 中 .step-badge 相关规则。
【2. 保持布局】
- 删除 step-badge 后，.panel-heading 里的 .panel-title-wrap 仍然正常显示标题和副标题，不要出现空隙或错位。
- 移动端样式不要受影响。
【约束】
- 不引入外部库，保持单文件 HTML。
- 不破坏其他功能。
【验收】
- 四个面板标题前都没有 01/02/03/04 序号。
- 标题和副标题对齐正常，桌面和移动端都正常。

## 三、问题 1 提示词（摘录卡片批注默认折叠）

问题 2 验收后，再执行这段：

text

请在我现有的 reading-notes.html 基础上做增量修改，解决摘录卡片和批注列表内容重复的问题。保留其他功能不变。
【目标】
写笔记视图的摘录卡片保存批注后，批注正文默认折叠成一行摘要；批注列表视图显示完整批注。两个视图分工明确：写笔记负责编辑，批注列表负责完整回顾。
【1. 摘录卡片批注摘要】
- 在 renderExcerptList 里，已保存批注的分支（saved-note）改成：
  - 顶部仍然显示“我的批注”标签和保存时间。
  - 批注正文只显示前 40 个字符 + “…”（如果不超过 40 字就显示全文），用一行展示，超出用省略号。
  - 摘要行右侧放两个小按钮：“展开”和“编辑”。
  - 点击“展开”后，在当前卡片内展开显示完整批注正文，按钮变成“收起”；再点收起。
  - 点击“编辑”走现有的 startEditCard。
  - 展开状态存内存即可，不需要持久化。
- 新增一个“在批注列表中查看”的文本链接，放在摘要行下方或保存时间旁边，点击后调用 switchView('notes', true)，并滚动到对应批注条目（给 note-row 加 data-card-id，切换后 setTimeout 滚动并短暂高亮）。
- 批注为空的分支（pending-note）不变。
【2. 批注列表保持不变】
- 批注列表仍然完整显示每条摘录和批注正文，不做折叠。
- 给每条 note-row 加 data-card-id 属性，方便从摘录卡片跳转定位。
【3. 小优化】
- 写笔记视图的摘录卡片在保存批注后，如果批注正文超过 40 字，默认折叠；不超过 40 字直接显示全文，不显示“展开”按钮。
- 展开/收起按钮样式用现有 btn-ghost btn-sm。
【约束】
- 不引入外部库，保持单文件 HTML。
- 不修改 localStorage 数据结构。
- 不破坏批注编辑、删除、排序、思维导图关联批注等功能。
【验收】
- 摘录卡片保存一条长批注后，批注正文默认只显示前 40 字 + …，有“展开”和“编辑”按钮。
- 点“展开”能看到全文，点“收起”回到摘要。
- 点“在批注列表中查看”能切换到批注列表并定位到对应条目。
- 批注列表仍然完整显示所有批注正文。
- 短批注（不超过 40 字）直接显示全文，没有展开按钮。

## 四、问题 3 提示词（书 → 章节 → 节点）

问题 1 验收后，再执行这段。这次改动较大，建议让 WorkBuddy 分两步：先做数据模型和迁移，再做布局和 UI。如果一次改坏，就退回备份，让它“只做第 1、2 步，不要动渲染”。

text

请在我现有的 reading-notes.html 基础上做增量修改，把思维导图从“多根平铺”改成“书 → 章节 → 节点”三级结构。保留写笔记、批注列表、关联批注、折叠、删除、localStorage 持久化等功能。
【1. 数据模型】
- 节点新增 type 字段，取值 'book'、'chapter'、'node'（普通节点可省略 type）。
- 书节点：parentId === null，type: 'book'，text 是书名。
- 章节节点：parentId 指向书节点，type: 'chapter'，text 是章节名。
- 普通节点：parentId 指向章节或普通节点，type 省略或 'node'。
- normalizeGraph 增加迁移逻辑：如果 graph 中所有 parentId === null 的节点都没有 type 字段，说明是旧数据。创建一本 { id: makeId('b'), parentId: null, type: 'book', text: '未分类', collapsed: false, linkedCardIds: [] }，插到 graph 最前面；把所有旧根节点的 parentId 改成这本书的 id，type 改成 'chapter'。
- 新增 getGraphBooks()，返回 type === 'book' 且 parentId === null 的节点。
- 新增 getBookChapters(bookId)，返回 parentId === bookId 且 type === 'chapter' 的节点。
- 保留 getChildNodes(parentId) 用于普通子节点；章节的子节点用 getChildNodes 即可。
- 新增 addGraphBook()：创建书节点，进入编辑状态，persist，renderMindMap，toast“已新建书籍，输入书名后按回车保存”。
- 新增 addGraphChapter(bookId)：创建章节节点，parentId 指向 bookId，type: 'chapter'，text: '新章节'，进入编辑，persist，renderMindMap。
- 修改 addGraphChild(parentId)：如果 parent 是 book 节点，改为调用 addGraphChapter(parentId)；否则按原逻辑添加普通子节点。
【2. 布局】
- getMindLayoutMetrics 增加 bookGap 字段：桌面 64，移动 40。
- computeMindLayout 改为：
  - books = getGraphBooks()，如果为空返回空 layoutMap。
  - 对每本书，遍历 getBookChapters(book.id)，对每个章节调用 build(chapter, 1, {})（depth 从 1 开始，因为书在 depth 0）。
  - 书节点本身的 layout：x = 0，width = metrics.rootWidth，height 用测量值或 rootEstHeight，y 由书内章节布局决定或单独放在书组顶部。建议书节点也参与布局：书节点 y = 书组顶部，章节从书节点下方开始，书节点和第一个章节之间留 rootGap。
  - 书与书之间用 bookGap，章节与章节之间用 rootGap。
  - 最终所有节点合并到 layoutMap。
- 如果实现复杂，可以简化：书节点不参与树布局，只作为视觉分组标题渲染在每本书的章节组上方；章节和其子树用现有 build 逻辑，书组之间用 bookGap。两种方案都可以，选更稳的。
【3. 颜色】
- computeBranchColors 改为：
  - 遍历 books，每本书用一个主色 BRANCH_PALETTE[bookIndex % 长度]，书节点用这个色。
  - 每本书内的章节按章节索引循环 BRANCH_PALETTE 取色，章节的子节点继承章节颜色。
- 书节点和章节节点的 --node-color 都要设置。
【4. 渲染】
- renderMindMap 改为遍历 books 和 chapters：
  - 书节点渲染为 is-book 样式：背景用淡色、左边框用主色、root-tag 文案“书籍”、字号比章节大一点。
  - 章节节点渲染为 is-chapter 样式：root-tag 文案“章节”，字号和普通节点接近或略大。
  - 普通节点保持现有样式。
- 书节点的操作按钮：添加章节（addGraphChapter）、删除（不能删除最后一本书）。
- 章节节点的操作按钮：添加子节点、关联批注、删除（删除章节连同子树）。
- 普通节点操作按钮不变。
- collectVisibleNodes 改为对每本书遍历：先收集书节点，再收集书的章节，再收集章节子树；折叠的章节不收集子树。
- graphNodeCountEl 显示节点总数不变。
【5. 删除规则】
- deleteGraphNode：
  - 如果节点是书，且 getGraphBooks().length <= 1，toast“至少保留一本书，不能删除最后一本书”并 return。
  - 删除书时连同其所有章节和子树一起删除，confirm 提示里说明。
  - 删除章节时连同子树一起删除。
- 渲染删除按钮时：最后一本书的书节点删除按钮 disabled，title“至少保留一本书”。
【6. UI】
- 思维导图头部“新建主题”按钮改文案为“新建书籍”，绑定 addGraphBook。
- 书节点的“添加子节点”按钮文案改成“添加章节”，绑定 addGraphChapter。
- 移动端按钮文案隐藏逻辑保持不变。
【约束】
- 不引入外部库，保持单文件 HTML。
- 不破坏写笔记、批注列表、关联批注、全部收起/展开、键盘快捷键。
- 旧数据迁移后不丢节点，所有旧根节点变成“未分类”书下的章节。
- 保持绿色系视觉风格。
【验收】
- 打开旧数据，自动出现“未分类”书，原来的根节点变成章节。
- 点“新建书籍”创建新书，输入书名保存。
- 书节点下有“添加章节”按钮，点击创建章节并进入编辑。
- 章节下可以正常添加子节点、关联批注、折叠、删除。
- 多本书垂直排列，书与书之间有明显间距；每本书内章节垂直排列。
- 最后一本书不能删除，删除按钮禁用并提示。
- 刷新页面后书、章节、普通节点都保留。
- 写笔记和批注列表功能正常。
```


## 二、主页面设计逻辑问题
### 1.提示词
我认为主页面的设计逻辑有很多问题：1、替换当前原文的按钮按了就把下面所有内容全替代了，我认为这个按钮没什么用，完全可以在下面的卡片旁边添加编辑和删除按钮2、原文区下面的卡片应该只作为待批注的作用，在做完批注后就应该消失，在批注列表里看3、摘录卡片的功能也冗余了，我觉得完全可以二合一，只保留一个区域，功能是一个卡片可以同时添加原文和批注（批注可以稍后添加），如果两个都填写完了就直接存到批注列表，不在主页面出现，如果选择稍后批注，就留在下面待批注的行列
### 2. AI回答

```
你的判断整体成立，而且第 2、3 点其实是同一个问题的两面：**现在“原文区 / 摘录卡片 / 批注列表”三个区域职责重叠，摘录卡片既像原文又像批注，导致“完成”没有出口。** 把主页面收成“待批注工作台”，完成即归档到批注列表，逻辑会清楚很多。

## 一、先确认几个设计细节

在给提示词之前，有几个点需要你拍板，否则 WorkBuddy 容易改歪：

1. **原文区是否完全取消？** 我理解你的意思是：粘贴框保留，粘贴后每段直接变成一张“待批注卡片”，不再有独立的“原文段落列表 + 引用按钮”。也就是**写笔记视图只有一个面板：待批注卡片列表**。桌面端从左右两栏变成单栏。如果你还想保留“先浏览原文再决定引用哪段”，那就要保留原文段落列表，这会和“二合一”冲突。我按“单栏、粘贴即生成待批注卡片”来写提示词。
    
2. **卡片默认状态**：粘贴后卡片显示原文 + “写批注”按钮；点“写批注”展开输入框；填完保存 → 卡片从主页面消失，进批注列表；点“稍后批注” → 收起输入框，卡片留在列表。
    
3. **编辑原文**：每张卡片加“编辑原文”按钮，点击后原文变成输入框，保存后更新。删除按钮直接删卡片。
    
4. **批注列表里的删除**：删除卡片会连同原文一起删掉，因为合并后卡片就是唯一记录。如果你希望“只清空批注、保留原文回到待批注”，那要另加一个“撤回批注”按钮，建议先不做，保持简单。
    
5. **旧数据迁移**：现有 `paragraphs` 里没被引用的段落，迁移时生成 `note: ''` 的卡片；已引用的保留。迁移后 `paragraphs` 不再渲染，`cards` 成为唯一数据源。
    

## 二、提示词

先备份当前文件为 `reading-notes-v6.html`，再交给 WorkBuddy。这次改动大，提示词写得比较长，建议一次贴完；如果改崩，就退回备份，让它“只做第 1、2 步，不要动渲染”。

text

请在我现有的 reading-notes.html 基础上做增量修改，把写笔记视图从“原文区 + 摘录卡片 + 批注列表”改成“待批注工作台 + 批注列表”。保留思维导图、关联批注、折叠、删除、localStorage 持久化等功能。
【1. 数据模型迁移】
- cards 成为唯一数据源，每张卡片包含：id、quote（原文）、note（批注，可为空）、createdAt、updatedAt。paragraphId 可保留但不再使用。
- load() 里增加迁移逻辑：如果 parsed.paragraphs 存在且非空，遍历 paragraphs，对每段检查 cards 中是否有 paragraphId === 段落 id 的卡片；没有就创建一张新卡片 { id: makeId('c'), paragraphId: 段落.id, quote: 段落.text, note: '', createdAt: now, updatedAt: now }，push 到 cards。迁移后 paragraphs 置为空数组或保留但不再渲染。
- 迁移后按 paragraphs 原顺序排列 cards（没有 paragraphId 的旧卡片排在后面，按 createdAt）。
- persist 时仍然保存 paragraphs: []（或保留原字段但为空），保持 localStorage 结构兼容。
【2. 去掉“替换当前原文”和独立“摘录卡片”面板】
- 删除 HTML 里的“替换当前原文”按钮（#replaceBtn）和对应的 click 监听。
- 删除写笔记视图里的“摘录卡片”面板（excerptHeading 那个 section）。
- 写笔记视图的 .workspace 从左右两栏改成单栏：只保留一个“待批注”面板。
- 原“原文区”面板改名为“待批注”，副标题改为“粘贴原文后直接在这里写批注，写完保存到批注列表”。
- 粘贴框的“添加到原文区”按钮文案改为“添加待批注”。
- 粘贴提交逻辑改为：splitParagraphs 后，每段直接创建一张 card { id, paragraphId: '', quote: 段落文本, note: '', createdAt, updatedAt }，push 到 state.cards，persist，renderAll，toast“已添加 N 条待批注”。不再创建 paragraphs。
【3. 待批注列表渲染】
- 写笔记视图只渲染 state.cards 中 note 为空（trim 后为空）的卡片。
- 每张待批注卡片结构：
  - 顶部：序号“#N” + 创建时间 + 右侧“编辑原文”“删除”两个图标/小按钮。
  - 原文区：显示 card.quote；点击“编辑原文”后原文变成 textarea，保存后更新 card.quote 并 persist，取消则恢复。
  - 批注区：默认显示“写批注”按钮；点击后展开 textarea + “保存批注”“稍后批注”两个按钮。
  - 保存批注：note 非空则更新 card.note 和 updatedAt，persist，renderAll。保存后该卡片因为 note 非空，自动从待批注列表消失，出现在批注列表。
  - 稍后批注：收起输入框，卡片留在列表，note 保持为空。
  - 删除：confirm 后从 state.cards 删除，persist，renderAll。
- 待批注列表为空时显示空状态：“没有待批注，粘贴原文开始吧”。
【4. 批注列表渲染】
- 批注列表只渲染 state.cards 中 note 非空（trim 后非空）的卡片。
- 每条显示：序号、原文第 N 段（用卡片在 cards 中的索引 + 1，或“已保存摘录”）、更新时间、原文 quote、批注 note、编辑批注、删除按钮。
- 编辑批注走现有编辑逻辑；删除卡片会连同原文一起删除，confirm 提示“删除后原文和批注都会删除”。
- 排序：按引用顺序 = cards 数组顺序；按原文顺序 = 按卡片在 cards 中的索引排序（迁移后 cards 已按原文顺序排列，两种排序差异不大，保留现有分段控件即可）。
- 批注列表为空时显示空状态：“还没有完成批注，去写笔记视图写一条吧”。
【5. 计数和空状态】
- 写笔记视图面板头部的 count-pill 显示“N 条待批注”。
- 批注列表的 count-pill 显示“N 条批注”。
- 删除原有的 paragraphCount、excerptCount 相关代码和 DOM 引用。
【6. 清理】
- 删除与“引用”按钮、摘录卡片渲染相关的函数和 CSS（renderSourceList 里的引用按钮逻辑、renderExcerptList 整个函数、.excerpt-card 相关样式可以保留但不再使用，或直接删除）。
- 删除 citeParagraph、findCardByParagraph、sourceCollapsed、cardQuoteCollapsed 等不再使用的变量和函数。
- 保留 scrollToCard，但改为滚动到待批注卡片或批注列表条目。
【约束】
- 不引入外部库，保持单文件 HTML。
- 不破坏思维导图、关联批注、折叠、删除、localStorage 持久化。
- 旧数据迁移后不丢原文和批注。
- 保持绿色系视觉风格。
- 移动端单栏布局正常。
【验收】
- 写笔记视图只有一个“待批注”面板，没有“替换当前原文”按钮，没有独立“摘录卡片”面板。
- 粘贴多段原文后，每段生成一张待批注卡片。
- 卡片可以编辑原文、删除、写批注、稍后批注。
- 保存批注后，卡片从待批注列表消失，出现在批注列表。
- 批注列表显示原文 + 批注，可以编辑和删除。
- 刷新页面后待批注和批注都保留。
- 旧数据里的原文和批注迁移后不丢。
- 思维导图和关联批注功能正常。

## 三、改完后重点检查

1. 粘贴一段原文，是否直接生成待批注卡片，而不是先出现“引用”按钮。
    
2. 写一条批注保存，卡片是否从待批注消失、出现在批注列表。
    
3. 点“稍后批注”，卡片是否留在待批注列表，刷新后还在。
    
4. 旧数据打开后，原来的原文和批注是否都还在。
    
5. 思维导图关联批注是否还能选到卡片——合并后关联批注的数据源还是 `state.cards`，应该不受影响，但要实际点一遍确认。
```



## 三、批注列表页面问题
### 1. 提示词
这个是改完的。现在还有几点要改：1、批注列表要按书分类，一本书下有好几个批注，且每一本书下的批注应该可以折叠。并且在主页面批注时要添加几个可选项，如页面、段落或章节2、删掉原先的按原文排序和按引用排序，改为按添加顺序排序，并增加手动排序

### 2.AI回答
```
这两个改动会同时动数据模型和批注列表的渲染，建议一次做完但按顺序验收。先备份当前文件为 `reading-notes-v7.html`。

## 改动要点

**问题 1：按书分类 + 写批注时填位置**

- 卡片新增 `book`、`chapter`、`page`、`paragraph` 四个字段和 `order` 排序字段。
    
- 写批注/编辑批注时，在批注输入框上方加四个可选输入框：书名、章节、页面、段落。保存时一起写入卡片。
    
- 批注列表按 `book` 分组：有书的进对应组，没填的进“未分类”。每组有组头（书名 + 数量 + 折叠按钮），组内按 `order` 排序。
    
- 批注卡片的 meta 区域显示“《书名》· 章节 · 第 X 页 · 第 X 段”（有哪项显示哪项）。
    

**问题 2：去掉两种排序，改成手动排序**

- 删掉“按引用顺序 / 按原文顺序”分段控件和 `sortMode` 相关 UI。
    
- 批注列表默认按 `order` 排序，`order` 初始值取 `createdAt`，所以默认就是添加顺序。
    
- 每张批注卡片加 ↑ ↓ 两个小按钮，点击后和组内前/后一张交换 `order` 值。组内第一张不能上移，最后一张不能下移。
    
- 待批注卡片不显示 ↑↓，只显示编辑原文、删除、写批注。
    

## 提示词

text

请在我现有的 reading-notes.html 基础上做增量修改，实现“批注按书分组 + 写批注时填位置 + 手动排序”。保留思维导图、关联批注、折叠、删除、localStorage 持久化、待批注工作台等功能。
【1. 数据模型】
- 每张 card 新增字段：book（书名，字符串，默认 ''）、chapter（章节，默认 ''）、page（页面/页码，默认 ''）、paragraph（段落，默认 ''）、order（数字，排序用）。
- load() 迁移：旧卡片没有这些字段时，补 book: ''、chapter: ''、page: ''、paragraph: ''，order 取卡片在 cards 数组中的索引（0,1,2...）。
- 新建卡片（粘贴原文生成待批注）时：book/chapter/page/paragraph 为空字符串，order = 当前 cards 最大 order + 1，没有卡片时从 0 开始。
- persist 时保存这些新字段。
【2. 写批注/编辑批注时填位置】
- 修改 buildNoteEditor：在“我的批注”label 和 textarea 之间，加一个“位置信息（选填）”区域，包含四个输入框：
  - 书名 input，placeholder“书名，如：小王子”，value 取 card.book 或草稿。
  - 章节 input，placeholder“章节，如：第一章”，value 取 card.chapter 或草稿。
  - 页面 input，placeholder“页面/页码，如：P12”，value 取 card.page 或草稿。
  - 段落 input，placeholder“段落，如：第 3 段”，value 取 card.paragraph 或草稿。
- 新增草稿对象 draftMeta = {}，每个 card.id 存 { book, chapter, page, paragraph }。打开编辑时从 card 初始化草稿，输入时更新草稿。
- saveCardNote 时：把 draftMeta[cardId] 的四个字段写回 card，再保存批注。如果草稿不存在，保持 card 原值。
- 待批注卡片和批注列表卡片共用 buildNoteEditor，所以两边都能填位置。
- 移动端四个输入框竖排，桌面端两列 grid（书名+章节一行，页面+段落一行）。
【3. 批注列表按书分组】
- 修改 renderNotesList：
  - 取所有 note 非空的卡片，按 book 分组。book 为空或只含空白的归到“未分类”。
  - 组顺序：按组内最小 order 排序。
  - 每组渲染一个组头：左侧书名（“未分类”用灰色斜体），右侧“N 条批注”+ 折叠/展开按钮。组头可点击切换折叠状态。
  - 组折叠状态存内存即可（新增 collapsedBookGroups = {}），默认展开。
  - 组内卡片按 order 升序排序。
  - 每张卡片的序号用组内序号（01、02...），不用全局序号。
- 组头样式：浅色背景、圆角、和现有卡片视觉一致，用 .note-group 和 .note-group-header。
- 组折叠后隐藏组内卡片，只显示组头。
【4. 卡片 meta 显示位置标签】
- 每张批注卡片的 .note-row-meta 里，在“更新于”之前，加位置标签：
  - 如果 book 非空，显示“《书名》”。
  - 如果 chapter 非空，显示“· 章节”。
  - 如果 page 非空，显示“· P页”。
  - 如果 paragraph 非空，显示“· 段落”。
  - 都没填就不显示。
- 用 span.note-location 包裹，颜色用 muted，字号 11.5px。
【5. 排序：去掉两种排序，改手动】
- 删除 HTML 里 .segmented 分段控件（sortByQuote / sortBySource 两个按钮和它们的容器）。
- 删除 JS 里 sortByQuoteBtn、sortBySourceBtn 的引用和 click 监听，删除 state.sortMode 相关逻辑（字段可保留但不使用）。
- 删除 getSortedCards 里的 sortMode 判断，改为：过滤 note 非空 → 按 order 升序。
- 每张批注卡片（note-row）的 meta 右侧或 actions 区域，加 ↑ ↓ 两个小图标按钮：
  - ↑ 按钮：点击后找组内排序在当前卡片前一张的卡片，交换两张的 order 值，persist，renderNotesList。如果当前是组内第一张，按钮 disabled。
  - ↓ 按钮：同理，和后一张交换。如果当前是组内最后一张，按钮 disabled。
  - 按钮用 btn-ghost btn-sm，图标用现有 chevronUp/chevronDown（需要新增 chevronUp 图标）。
- 待批注卡片不显示 ↑↓。
  
- 手动排序只在组内有效，跨组移动通过编辑批注改 book 字段实现。
【6. 清理】
- 删除 .segmented 相关 CSS。
- 删除 sortByQuote / sortBySource 的 DOM 引用和事件监听。
- 保留 state.sortMode 字段但不使用，避免旧数据兼容问题。
【约束】
- 不引入外部库，保持单文件 HTML。
- 不破坏待批注工作台、思维导图、关联批注、折叠、删除功能。
- 旧数据迁移后不丢原文和批注，未填书名的进“未分类”。
- 保持绿色系视觉风格。
- 移动端组头、位置输入框、↑↓ 按钮都要能正常显示和点击，按钮至少 36px。
【验收】
- 写批注时能看到书名、章节、页面、段落四个输入框，填写后保存，批注列表对应卡片显示位置标签。
- 批注列表按书分组，“未分类”在最前或按最小 order 排，组头可折叠。
- 没有“按引用顺序/按原文顺序”分段控件。
- 批注列表默认按添加顺序，每张卡片有 ↑↓ 按钮，点 ↑↓ 能在组内调整顺序，刷新后顺序保留。
- 组内第一张的 ↑ 禁用，最后一张的 ↓ 禁用。
- 旧数据打开后，原有批注都在“未分类”组，位置字段为空。
- 待批注工作台、思维导图功能正常。
```

## 四、思维导图设计逻辑问题
### 1.提示词
思维导图的设计逻辑也要改，应该按书籍分类，且可以折叠。每本书下可以新建多个主题。并且节点的关联批注应该只显示此书的批注，不包括未分类和其他书籍

### 2.AI回答
```
这次改动同时动数据模型、布局、渲染和关联批注过滤，建议一次做完但分步验收。先备份当前文件为 `reading-notes-v8.html`。

## 改动要点

**书 → 主题 → 子节点 三层**

- 节点新增 `type`：`'book'` 表示书节点（`parentId === null`），其余是主题或普通节点。
    
- 书节点的子节点是主题；主题下再挂普通子节点。
    
- 旧数据迁移：现有所有根节点（主题）挂到一本自动创建的“未分类”书下。
    

**布局与颜色**

- 书节点垂直排列，书与书之间用 `bookGap`。
    
- 书内主题垂直排列，主题之间用 `rootGap`。
    
- 书节点用 `BRANCH_PALETTE[bookIndex]`，主题用 `BRANCH_PALETTE[themeIndex]`，子树继承主题色。
    

**折叠**

- 书节点可折叠，折叠后隐藏其下所有主题和子树。
    
- 主题节点折叠逻辑不变。
    

**按钮**

- 头部“新建主题”改成“新建书籍”。
    
- 书节点操作按钮：“添加主题”“关联批注”“删除”。
    
- 主题/普通节点操作按钮不变。
    
- 最后一本书不能删除。
    

**关联批注过滤**

- 打开关联批注弹窗时，向上找到当前节点所属的书节点（或节点本身就是书节点）。
    
- 只列出 `card.book.trim() === 书节点.text.trim()` 的卡片。
    
- `book` 为空（未分类）和其他书的卡片不显示。
    
- 如果这本书没有匹配的批注，显示空状态。
    

## 提示词

text

请在我现有的 reading-notes.html 基础上做增量修改，把思维导图改成“书 → 主题 → 子节点”三层结构，并让关联批注只显示当前书的批注。保留待批注工作台、批注列表按书分组、手动排序、折叠、删除、localStorage 持久化等功能。
【1. 数据模型】
- 每个 graph 节点新增 type 字段，取值 'book' 或省略。type === 'book' 表示书节点，parentId 必须为 null。
- 书节点的 text 就是书名。书节点的子节点（parentId === 书节点.id）是主题节点，type 省略。
- 主题节点下是普通子节点，type 省略。
- normalizeGraph 增加迁移逻辑：
  - 如果 graph 中存在 type === 'book' 且 parentId === null 的节点，说明已迁移，不再处理。
  - 否则（旧数据）：创建一本 { id: makeId('b'), parentId: null, type: 'book', text: '未分类', collapsed: false, linkedCardIds: [] }，插到 graph 最前面；把所有旧根节点（parentId === null 且不是这本书）的 parentId 改成这本书的 id。
  - 迁移后确保至少有一本书。如果 graph 为空，创建一本“未分类”书。
  - 书节点不能有 parentId 非 null 的情况；如果数据里出现，改成 null。
- 新增 getGraphBooks()：返回 type === 'book' 且 parentId === null 的节点。
- 新增 getBookThemes(bookId)：返回 parentId === bookId 的节点。
- 新增 getBookNodeForNode(node)：从 node 向上找 parentId，直到找到 type === 'book' 的节点；如果 node 本身就是书节点，返回 node。用循环加 visited 防环。
- 保留 getGraphRoots() 返回 books（兼容旧调用），getChildNodes(parentId) 不变。
【2. 新增/删除节点】
- 新增 addGraphBook()：创建 { id: makeId('b'), parentId: null, type: 'book', text: '新书籍', collapsed: false, linkedCardIds: [] }，push 到 graph，进入编辑，persist，renderMindMap，toast“已新建书籍，输入书名后按回车保存”。
- 新增 addGraphTheme(bookId)：创建 { id: makeId('n'), parentId: bookId, text: '新主题', collapsed: false, linkedCardIds: [] }，push 到 graph，进入编辑，persist，renderMindMap。
- 修改 addGraphChild(parentId)：如果 parent 是书节点，改为调用 addGraphTheme(parentId)；否则按原逻辑添加普通子节点。
- deleteGraphNode：
  - 如果节点是书节点，且 getGraphBooks().length <= 1，toast“至少保留一本书，不能删除最后一本书”并 return。
  - 删除书节点时，连同其所有主题和子树一起删除，confirm 提示“确定删除书籍「书名」吗？连同它下面的所有主题和子节点会一起删除。”
  - 删除主题或普通节点时，连同子树一起删除，confirm 逻辑不变。
- 渲染删除按钮时：最后一本书的书节点删除按钮 disabled，title“至少保留一本书”。
【3. 布局】
- getMindLayoutMetrics 增加 bookGap 字段：桌面 72，移动 44。
- computeMindLayout 改为：
  - books = getGraphBooks()，如果为空返回空 layoutMap。
  - 对每本书：
    - 书节点本身：x = 0，width = metrics.rootWidth，height 用测量值或 rootEstHeight。
    - 书节点下主题：遍历 getBookThemes(book.id)，对每个主题调用 build(theme, 1, {})，depth 从 1 开始（书节点 depth 0）。
    - 主题的子树用现有 build 逻辑，xForDepth 用 depth 计算。
    - 书节点 y 放在书组顶部；主题从书节点下方开始，书节点和第一个主题之间留 rootGap。
    - 用 cursor 垂直堆叠：先放书节点，cursor += 书节点高度 + rootGap；然后放主题块，主题块之间用 rootGap；一本书结束后 cursor += bookGap。
  - 折叠的书节点只放书节点本身，不放下面的主题。
  - 折叠的主题不放下面的子树。
- xForDepth 逻辑：depth 0 是书节点，x = 0；depth 1 是主题，x = rootWidth + hGap；depth 2 及以后继续加 nodeWidth + hGap。注意主题节点宽度用 nodeWidth，书节点宽度用 rootWidth。
- sizeMindCanvas、positionMindNodesAndSizeCanvas、drawMindConnectors 不需要大改，它们按 layoutMap 工作。书节点和主题之间的连接线会自动画出（因为书节点是主题的 parent）。
- 书节点和主题之间的连接线颜色用书节点颜色或主题颜色均可，建议用主题颜色。
【4. 颜色】
- computeBranchColors 改为：
  - 遍历 books，每本书用 BRANCH_PALETTE[bookIndex % 长度]，书节点 colors[book.id] = 这个颜色。
  - 每本书内的主题按主题索引取 BRANCH_PALETTE[themeIndex % 长度]，colors[theme.id] = 主题颜色；主题的子树继承主题颜色。
- 书节点和主题节点的 --node-color 都要设置。
【5. 渲染】
- renderMindMap 改为：
  - books = getGraphBooks()，rootIds 改为 bookIds（记录哪些是书节点）。
  - collectVisibleNodes：先对每本书调用 collectVisibleNodes(book)，书节点本身加入 orderedNodes；如果书节点未折叠，再对其 getBookThemes(book.id) 调用 collectVisibleNodes(theme)；主题未折叠时继续收集子树。
  - buildNodeCard：
    - isBook = node.type === 'book'；isTheme = !isBook && node.parentId 是书节点（或 depth 1，简单判断：父节点 type === 'book'）。
    - 书节点加 class is-book，root-tag 文案“书籍”，字号比主题大一点（比如 17px），背景用淡色渐变。
    - 主题节点加 class is-theme，root-tag 文案“主题”，字号和现有 root 接近（16px）。
    - 普通节点保持现有样式。
    - 书节点的折叠按钮：点击 toggleGraphCollapsed(book.id)，折叠后隐藏主题。
    - 书节点的操作按钮：添加主题（调用 addGraphTheme(book.id)）、关联批注、删除。添加按钮文案“添加主题”，title“添加主题”。
    - 主题节点和普通节点的操作按钮：添加子节点、关联批注、删除，文案不变。
    - 书节点的关联 chip 显示“关联 N 条批注”，点击展开摘要，摘要里显示该书的批注（按 linkedCardIds 取）。
- 渲染顺序：先书节点，再书下主题，再子树，保证 DOM 顺序和视觉顺序一致。
【6. 关联批注过滤】
- 修改 openLinkDialog(nodeId)：
  - 找到 node；bookNode = getBookNodeForNode(node)；如果 bookNode 为 null，toast“找不到所属书籍”并 return。
  - 过滤候选卡片：state.cards.filter(card => (card.book || '').trim() === (bookNode.text || '').trim())。
  - 注意：未分类卡片 book 为空字符串，不匹配任何书节点（除非书节点 text 也是空，但书节点 text 不应为空）。所以未分类卡片不会出现在任何书的关联弹窗里。
  - 弹窗副标题改为：“当前节点：“节点名” · 书籍：“书名” · 只显示这本书的批注”。
  - 如果过滤后没有卡片，显示空状态：“这本书还没有批注，先去写笔记视图写一条吧”。
  - 如果节点本身是书节点，bookNode 就是它自己，过滤整本书的批注。
  - 保存关联时仍然写 node.linkedCardIds，逻辑不变。
- 关联摘要展开时，仍然按 linkedCardIds 取卡片；因为只能关联本书卡片，自然只显示本书批注。
【7. 头部按钮】
- 思维导图头部“新建主题”按钮（#addRootNodeBtn）改文案为“新建书籍”，绑定 addGraphBook。
- 全部收起/全部展开逻辑：setAllGraphCollapsed 里，书节点保持 collapsed = false（或按操作设置？建议全部收起时书节点也收起，但至少展开第一本书？简单点：全部收起时所有有子节点的节点（包括书节点）都 collapsed = true，但书节点至少展开一本？用户没说，保持简单：全部收起时所有有子节点的节点都折叠，书节点也折叠；全部展开时全部展开。）
- 保留“全部收起/全部展开”按钮。
【8. 清理】
- 删除 addGraphRoot 函数（被 addGraphBook 替代）。
- 删除 getGraphRoot 的单根逻辑（可保留返回第一个 book，但不再用于渲染）。
- 不修改 localStorage 的 version 和结构，只新增 type 字段和书节点。
【约束】
- 不引入外部库，保持单文件 HTML。
- 不破坏待批注工作台、批注列表按书分组、手动排序、折叠、删除、关联批注功能。
- 旧数据迁移后不丢节点，原有根节点变成“未分类”书下的主题。
- 保持绿色系视觉风格。
- 移动端书节点、主题节点、连接线都要正常显示，按钮至少 36px。
【验收】
- 打开旧数据，自动出现“未分类”书，原来的根节点变成主题。
- 点“新建书籍”创建新书，输入书名保存。
- 书节点下有“添加主题”按钮，点击创建主题并进入编辑。
- 主题下可以正常添加子节点、折叠、删除。
- 多本书垂直排列，书与书之间有明显间距；书内主题垂直排列。
- 书节点可折叠，折叠后隐藏其下主题和子树。
- 最后一本书不能删除，删除按钮禁用并提示。
- 打开某个节点的“关联批注”，只显示 book 字段等于该书名的批注；未分类和其他书的批注不显示。
- 打开书节点的“关联批注”，显示整本书的批注。
- 如果这本书没有批注，关联弹窗显示空状态提示。
- 刷新页面后书、主题、普通节点都保留。
- 待批注工作台、批注列表、手动排序功能正常。
```

## 五、思维导图展示改进
### 1. 提示词
我觉得不要把所有书籍放到一个画布当中，取消大画布，每个书籍展开形成一个思维导图，便于区分

### 2. AI回答
```
这次是结构性调整：**书不再作为画布里的节点，而是变成“书卡片 + 独立小画布”的区块**。每本书有自己的头部和画布，画布里只放这本书的主题和子树；书与书垂直堆叠，各自画自己的连接线，不再共享一个大画布。数据模型不用大改，主要重写思维导图的渲染和布局。

先备份当前文件为 `reading-notes-v9.html`。

## 改动要点

- **书头部**：书名（可点击编辑）+ 主题数 + 折叠按钮 + 添加主题 / 关联批注 / 删除。折叠后只显示头部，隐藏画布。
    
- **书画布**：每本书一个 `position: relative` 的容器，高度按该书子树计算，内部放绝对定位的主题/节点卡片和该书自己的 SVG 连接线。主题是画布内的 depth 0，x 从 0 开始。
    
- **连接线**：只画书内主题到子节点的线，不再画书到主题的线。每本书独立计算 SVG 尺寸。
    
- **颜色**：书头部用书的主色做左边框；主题仍按主题索引取色。
    
- **关联批注**：书头部的关联批注绑定书节点本身；主题/节点仍按所属书过滤，逻辑不变。
    
- **空书**：没有主题时画布里显示空状态提示。
    

## 提示词

text

请在我现有的 reading-notes.html 基础上做增量修改，把思维导图从“一个大画布多本书”改成“每本书一个独立画布”。保留待批注工作台、批注列表按书分组、手动排序、关联批注、折叠、删除、localStorage 持久化等功能。只改思维导图部分。
【1. 整体结构】
- mindTree 容器不再直接放 .node-card 和唯一的 svg.mind-connectors。
- 改为每个书节点渲染一个 .mind-book 区块，垂直堆叠：
  - .mind-book-header：书头部，包含折叠按钮、书名（可点击编辑）、主题数量、操作按钮（添加主题、关联批注、删除）。
  - .mind-book-canvas：该书独立画布，position: relative，overflow: auto，高度按该书内容计算。内部包含该书自己的 svg.mind-connectors 和主题/子节点卡片（position: absolute，坐标相对于该书画布）。
- 书节点本身不再作为 .node-card 渲染在画布里。
- 书与书之间用 bookGap 间距（桌面 40px，移动 24px）。
【2. 布局：按书独立计算】
- 新增 computeBookLayout(bookId, heightMap)：
  - 取该书的所有主题 getBookThemes(bookId)。
  - 如果书折叠或没有主题，返回 { layoutMap: {}, width: 0, height: 0 }。
  - 主题为 depth 0，xForDepth(depth) = depth * (metrics.nodeWidth + metrics.hGap)。
  - 对每个主题调用现有 build(theme, 0, {})，主题之间用 metrics.rootGap 堆叠。
  - 返回 { layoutMap, width: maxX + metrics.padX, height: maxY + metrics.padBottom }。
- 删除旧的 computeMindLayout 多书堆叠逻辑（可保留函数名但改为不再使用，或直接删除）。
- 主题和普通节点的宽度统一用 metrics.nodeWidth，不再区分 rootWidth（书头部不在画布里）。
- getMindLayoutMetrics 保留 nodeWidth、hGap、vGap、rootGap、bookGap、padX、padBottom、nodeEstHeight；rootWidth 和 rootEstHeight 不再需要，可删除或保留不使用。
【3. 渲染：renderMindMap 重写】
- 清空 mindTreeEl。
- books = getGraphBooks()，如果为空创建默认书并 persist。
- 对每本书：
  - 创建 .mind-book，dataset.bookId = book.id。
  - 创建 .mind-book-header：
    - 左侧折叠按钮（chevronRight/chevronDown），点击 toggleGraphCollapsed(book.id)。书折叠时按钮 aria-expanded=false。
    - 书名区域：显示 book.text，点击后变成 input 编辑书名（回车或失焦保存，空值不允许保存并提示），复用现有节点编辑的校验逻辑，但独立实现 book 的编辑函数 startEditBookTitle / finishEditBookTitle。
    - 主题数量：getBookThemes(book.id).length + ' 个主题'。
    - 右侧操作按钮：添加主题（addGraphTheme(book.id)）、关联批注（openLinkDialog(book.id)）、删除（deleteGraphNode(book.id)，最后一本书禁用并提示）。桌面端显示文字按钮，移动端显示图标按钮（复用现有 .node-action-btn 的移动端图标模式）。
    - 书头部用 --node-color 设置为该书颜色（computeBranchColors()[book.id]），左边框 3px 实线。
  - 如果 book.collapsed：
    - 不渲染 canvas，只显示头部。跳到下一本书。
  - 如果未折叠：
    - 创建 .mind-book-canvas。
    - 用 computeBookLayout(book.id, mindMeasuredHeights) 得到 layoutMap、width、height。
    - 如果该书没有主题：canvas 内显示空状态“还没有主题，点击「添加主题」开始梳理”。
    - 否则：
      - 创建 svg.mind-connectors，设置 viewBox/width/height 为 canvas 尺寸。
      - 遍历 layoutMap 里的节点（主题和子树），调用 buildNodeCard 渲染为非书节点卡片，position absolute，left/top/width 用 layoutMap 坐标。
      - buildNodeCard 里 isRoot 改为 false（书不在画布里）；isTheme = node.parentId 是书节点（即 getBookThemes(book.id) 包含该节点）；主题加 class is-theme，root-tag 文案“主题”；普通节点保持现有样式。
      - 画连接线：只画该书内父子关系（主题到子节点、子节点到孙节点），调用 drawBookConnectors(book.id, layoutMap, svg, metrics)。
      - canvas 的 style.height = Math.max(height, 120) + 'px'；canvas 的 style.minWidth = width + 'px'（或内部 wrapper 宽度），保证横向可滚动。
  - 把 .mind-book 追加到 mindTreeEl。
- graphNodeCountEl 显示所有非书节点数量（或保留总节点数，建议显示非书节点数 + 本书数量，例如“3 本书 · 12 个节点”）。
【4. 连接线：drawBookConnectors】
- 签名 drawBookConnectors(bookId, layoutMap, svg, metrics)。
- 只遍历 layoutMap 里的节点，找 parentId 也在 layoutMap 里的父子对，画贝塞尔曲线。
- 起点父卡片底部中心，终点子卡片左侧中心，坐标直接用 layoutMap 里的 x/y/width/height（相对于该书 canvas，不需要 getBoundingClientRect）。
- 颜色用 computeBranchColors()[child.id]。
- 复用现有 buildMindConnectorCandidates 和 mindConnectorCandidateClear 的避让逻辑，但 cardRects 只包含该书 layoutMap 的节点矩形。
- 删除旧 drawMindConnectors 里对全局 layoutMap 和 currentView 的依赖，改为按书调用。
【5. 高度测量与重绘】
- scheduleMindHeightCheck 改为：遍历所有 .mind-book-canvas 内的 .node-card[data-node-id]，测量 offsetHeight，更新 mindMeasuredHeights；如果有变化，调用 renderMindMap() 整体重绘（或只重绘对应书，简单起见整体重绘）。
- refreshMindLayoutFromDom 改为：测量所有当前渲染的非书节点高度，写入 mindMeasuredHeights，然后 renderMindMap()。
- window resize 时如果 currentView === 'mind'，调用 refreshMindLayoutFromDom()。
- ResizeObserver 观察所有 .node-card（非书节点），变化时 scheduleMindHeightCheck。
【6. 选中与键盘】
- selectedNodeId 只对非书节点有效。点击书头部不设置 selectedNodeId（或设置后键盘快捷键忽略书节点）。
- 键盘快捷键 Tab/Enter/Delete 保持现有逻辑，但操作前检查 selectedNodeId 对应的节点不是书节点；如果选中的是书节点，Tab 改为添加主题，Enter 忽略，Delete 删除书（需确认）。
- 点击画布空白处或书头部空白处取消选中。
【7. 样式】
- 新增 .mind-books { display: grid; gap: 40px; }（移动端 24px）。
- .mind-book { border: 1px solid var(--line); border-radius: var(--radius-lg); background: var(--surface); overflow: hidden; }
- .mind-book-header { display: flex; align-items: center; gap: 10px; padding: 12px 14px; background: var(--surface-soft); border-left: 4px solid var(--node-color, var(--accent)); }
- .mind-book-title { font-size: 16px; font-weight: 750; color: var(--ink); cursor: text; padding: 4px 6px; border-radius: 6px; }
- .mind-book-title:hover { background: var(--accent-soft); }
- .mind-book-title-input { font-size: 16px; font-weight: 700; min-height: 36px; padding: 4px 8px; border: 1px solid var(--accent); border-radius: 8px; }
- .mind-book-meta { color: var(--muted); font-size: 12px; margin-left: auto; white-space: nowrap; }
- .mind-book-actions { display: flex; gap: 6px; align-items: center; }
- .mind-book-canvas { position: relative; overflow: auto; padding: 16px 14px 20px; background: #fff; }
- .mind-book-canvas .node-card { position: absolute; }
- 删除或不再使用 .node-card.is-book 相关样式。
- 移动端：书头部按钮变图标，书名输入框字体 16px，canvas padding 缩小，书之间 gap 24px。
【8. 清理】
- 删除旧 renderMindMap 里基于全局 layoutMap、rootIds、collectVisibleNodes 遍历多根的逻辑。
- 删除旧 drawMindConnectors 调用（改为按书调用 drawBookConnectors）。
- 删除 positionMindNodesAndSizeCanvas 和 sizeMindCanvas（改为在每本书渲染时设置 canvas 尺寸）。
- 保留 computeBranchColors，但书颜色用于书头部边框，主题颜色用于画布内节点和连接线。
- 保留 getBookNodeForNode 和 openLinkDialog 的过滤逻辑；书头部关联批注传 book.id，node 是书节点，getBookNodeForNode 返回自身，过滤条件成立。
【约束】
- 不引入外部库，保持单文件 HTML。
- 不破坏待批注工作台、批注列表按书分组、手动排序、关联批注、折叠、删除、localStorage 持久化。
- 旧数据迁移逻辑不变，书、主题、节点都保留。
- 保持绿色系视觉风格。
- 移动端每本书头部、画布、按钮都要正常显示，按钮至少 36px。
【验收】
- 思维导图视图里每本书是一个独立卡片区块，有书头部和下面的画布，书与书垂直堆叠，不再共享一个大画布。
- 书头部显示书名、主题数、折叠按钮、添加主题、关联批注、删除。
- 折叠书后只显示头部，画布隐藏；展开后恢复。
- 书内主题从画布左侧开始排列，连接线只连书内主题和子节点，不同书的连接线不会混在一起。
- 点击书名可以编辑，回车保存。
- 最后一本书的删除按钮禁用并提示。
- 书没有主题时画布显示空状态。
- 打开书头部的关联批注，只显示 book 字段等于该书名的批注。
- 刷新后书、主题、节点、折叠状态都保留。
- 待批注、批注列表、手动排序功能正常。
```

## 六、增加导入导出功能
### 1. 提示词
能不能增加 JSON 导入导出
### 2. AI回答
```
可以，而且值得做。JSON 导入导出对这个作品有几个实际用途：数据备份（localStorage 被清就没了）、换设备迁移、比赛提交时可以附一份演示数据、评审想复现你的演示状态。成本不高，但要做好校验和回滚，不能 `JSON.parse` 直接塞进 `state`，否则脏数据会让渲染崩掉。

## 设计建议

**导出**

- 下载一个 JSON 文件，包含 `version`、`exportedAt`、`cards`、`graph`。
    
- 文件名带日期，如 `shiju-reading-notes-2026-12-26.json`。
    
- 导出前不需要确认，直接下载。
    

**导入**

- 用隐藏的 `<input type="file" accept=".json,application/json">` 触发选择。
    
- 读取后先校验：顶层是对象、`cards` 是数组、每张卡片有 `id` 和 `quote` 字符串、`graph` 是数组（缺失时用默认书）。
    
- 如果 `version` 不是 2，调用现有的 `migrateLegacyData` 迁移。
    
- **导入前把当前 `state.cards` 和 `state.graph` 备份到内存**，校验或迁移失败时回滚，并 toast 具体错误原因。
    
- 导入方式首版只做**覆盖**：`confirm` 提示“导入会覆盖当前所有原文、批注和导图，确定继续吗？”，确认后替换 `state.cards`、`state.graph`，`persist`，`renderAll`。合并导入逻辑复杂、容易出重复 id 问题，首版不做。
    
- 导入成功后 toast“已导入 N 条批注、M 本书”。
    

**按钮位置**  
和之前建议的“清空数据”“恢复演示数据”放在一起。写笔记视图面板头部右侧加一个工具组，四个按钮：`导出 JSON`、`导入 JSON`、`清空数据`、`恢复演示数据`。移动端可以收成图标或换行。

## 提示词

先备份当前文件为 `reading-notes-v11.html`，再交给 WorkBuddy。如果你还没做上一步的“演示数据 + 清空/恢复按钮”，这段提示词里也包含了，可以一起做；如果已经做了，就只加导入导出部分。

text

请在我现有的 reading-notes.html 基础上做增量修改，增加 JSON 导入导出功能，并补上清空数据/恢复演示数据按钮（如果还没有）。保留现有全部功能。
【1. 导出 JSON】
- 在写笔记视图面板头部右侧加一个工具组 .data-tools，包含按钮：导出 JSON、导入 JSON、清空数据、恢复演示数据（后两个如果已存在则复用，不要重复创建）。
- 导出按钮点击后：
  - 构造对象 { version: 2, exportedAt: new Date().toISOString(), cards: state.cards, graph: state.graph }。
  - JSON.stringify 后创建 Blob，type 'application/json'。
  - 用 URL.createObjectURL 生成下载链接，文件名 'shiju-reading-notes-' + YYYY-MM-DD + '.json'。
  - 触发 <a download> 点击，然后 revokeObjectURL。
  - toast“已导出 JSON 文件”。
【2. 导入 JSON】
- 导入按钮点击后触发一个隐藏的 <input type="file" accept=".json,application/json">。
- input 的 change 事件里：
  - 取 file，FileReader 读取为文本。
  - 解析 JSON，进入校验流程（见第 3 点）。
  - 处理完后把 input.value 清空，保证同一个文件可以再次选择。
- 导入前先备份：var backupCards = state.cards; var backupGraph = state.graph; var backupSortMode = state.sortMode;
- 校验通过后，confirm('导入会覆盖当前所有原文、批注和导图，确定继续吗？')，取消则不改 state。
- 确认后：state.cards = imported.cards; state.graph = imported.graph; persist(true); renderAll(); 切换视图到 write 或保持当前视图；toast“已导入 N 条批注、M 本书”。
- 任何一步失败：state.cards = backupCards; state.graph = backupGraph; state.sortMode = backupSortMode; toast 具体错误原因，不改动页面。
【3. 导入校验】
- 新增 validateImportedData(parsed) 函数，返回 { ok: true, cards, graph } 或 { ok: false, reason: '...' }。
- 校验规则：
  - parsed 必须是对象且非 null，否则 reason '文件内容不是有效的 JSON 对象'。
  - parsed.cards 必须是数组，否则 reason '缺少 cards 数组'。
  - parsed.cards 每个元素必须是对象，且有字符串类型的 id 和 quote，否则 reason '第 N 条卡片缺少 id 或 quote'。
  - parsed.graph 如果存在必须是数组；如果不存在或为空，用 createDefaultGraph()。
  - 如果 parsed.version !== 2，调用 migrateLegacyData(parsed) 得到 { cards, graph }，再对迁移结果做一次基本检查（cards 是数组、graph 是数组）。
  - 对 cards 做去重：相同 id 只保留第一条。
  - 对 graph 调用 normalizeGraph 确保结构合法（书节点 parentId 为 null、非书节点有有效 parentId 等）。
- 校验通过返回 { ok: true, cards: normalizedCards, graph: normalizedGraph }。
【4. 清空数据与恢复演示数据（如果还没做）】
- 清空数据：confirm('确定清空所有原文、批注和导图吗？此操作不可恢复。') 后，state.cards = []; state.graph = createDefaultGraph(); persist(false); renderAll(); toast“已清空数据”。
- 恢复演示数据：confirm('确定用演示数据覆盖当前内容吗？') 后，state.cards = buildDemoData().cards; state.graph = buildDemoData().graph; persist(false); renderAll(); toast“已恢复演示数据”。
- 如果上一步已经实现了 buildDemoData 和这两个按钮，直接复用，不要重复创建。
【5. 样式】
- .data-tools { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }
- 按钮用 btn btn-secondary btn-sm，移动端按钮可以只显示图标或缩短文案。
- 写笔记视图面板头部在移动端如果放不下，.data-tools 换行到标题下方。
【6. 约束】
- 不引入外部库，保持单文件 HTML。
- 不破坏待批注、批注列表按书分组、手动排序、思维导图按书分画布、关联批注过滤、折叠、删除功能。
- 导出文件不包含 localStorage 的 demoSeeded 标记。
- 导入后不改变 currentView 以外的全局状态；如果当前在 notes 或 mind 视图，导入后 renderAll 仍然生效。
【验收】
- 点“导出 JSON”，浏览器下载一个带日期的 .json 文件，内容包含 version、exportedAt、cards、graph。
- 点“导入 JSON”，选择一个之前导出的文件，confirm 后数据恢复，批注列表和思维导图正确显示。
- 选择一个非 JSON 文件或结构损坏的 JSON，toast 具体错误，当前数据不变。
- 导入一个 version 为 1 的旧数据文件，能迁移并导入。
- 清空数据后刷新，不会自动载入演示数据；恢复演示数据后内容回来。
- 现有功能全部正常。
```