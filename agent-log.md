# agent-log

## 2026.09.15 15:23

对LumosLaTeX生态做了完整调研，明确维护对象与现状。未做代码改动，仅记录基线。

### 维护对象

- 元仓库`LumosLaTeX`：`README.md`仓库索引、`Plan.md`文档规范、`AGENTS.md`与`agent-*.md`。
- `Class`（7个）：`ArticleArgon`、`BeamerBismuth`、`CheatsheetCarbon`、`IEEETran`、`NotebookNeon`、`SI200MiniReview`、`StandaloneSilicon`。
- `Package`（2个）：`Minimus`（9个`.sty`+`.md`，另含内部`semi-split.sty`）、`PyJool`。
- `Makefile`（1个）：`MakefileLaTeX`（`makefile-latex.mk`、`latex-std-dependence.mk`）。
- `Template`（6个）：`ArticleArgonTemplate`、`BeamerBismuthTemplate`、`CheatsheetCarbonTemplate`、`IEEETranTemplate`、`NotebookNeonTemplate`、`SI200MiniReviewTemplate`。

### 关键机制

- 所有仓库均有`origin`（Lithium）与`github`（GitHub）两个源，在`dev`开发，发布到`master`并打tag，同时推送两个源。
- `Template`三支模型：`dev`带动测试内容且子模块源指向Lithium的`dev`；`master`干净且子模块指向Lithium的`master`；`github`基于`master`但`.gitmodules`改为GitHub源且`branch=master`。
- `Template`通过`init.sh`一次性完成改名、子模块初始化、移除remote、转到`dev`。

### 发现的问题

高优先级

- `CheatsheetCarbonTemplate`的`github`分支未做GitHub转换，`.gitmodules`仍为`git@Lithium:...`，与`master`无差异，GitHub用户无法初始化子模块。
- `MakefileLaTeX`的`dev`分支有未推送提交`a4a99c1`（新增`CLSS_CHEATSHEET_CARBON`），且README的变量表未收录该变量，`github/master`也落后。
- `CheatsheetCarbonTemplate`的`Makefile`引用`${CLSS_CHEATSHEET_CARBON}`，但固定`makefile-latex`于`v2.1`未定义该变量，导致类文件依赖追踪失效。
- 5个模板固定`Minimus`于`v2.0`，落后于最新`v2.1.2`（新增`longdivision`、修复`Table`的`&`），仅`CheatsheetCarbonTemplate`为`v2.1.2`，版本不一致。

中优先级

- `Plan.md`未记录各README统一使用的"LumosLaTeX计划的一部分"链接规范。
- `IEEETran`的README缺`## 主要特点`小节（`Plan.md`规定的Class结构）。
- `PyJool`的README有笔误"PyJool了提供了"，且缺引入与用法说明（`Plan.md`无Python包规范）。
- 5个模板的`.gitignore`缺行末换行。
- `MakefileLaTeX`的README使用`### 编译器修改`等中文描述式三级标题，与`Plan.md`"三级标题仅包含名称"存在张力，需确认适用范围。

低优先级（清理）

- 大量`feature/*`、`fix/*`分支已合入`dev`（`Minimus`约40个、`MakefileLaTeX`约9个）；`Minimus`的`feature/longdivision`本地领先`origin`1个已合并提交。
- Class仓库（除`CheatsheetCarbon`）遗留`github`分支，内容为旧版README，现模板改用`branch=master`后已不需要；`MakefileLaTeX`的`github`分支停留在`v1.5.2`。
- 未设置upstream的分支：`Class/CheatsheetCarbon`的`dev`/`master`、`Class/SI200MiniReview`的`master`、`Template/CheatsheetCarbonTemplate`的`github`/`master`。
- 实验分支：`test-en-us`（3个模板）、`ieee`、`fix/use-new-document-command`。
- 根仓库`dev`领先`master`3个提交，`github/dev`落后`dev`4个提交。

### 验证

- 各仓库工作树干净，所有`feature/*`均已合入`dev`，各仓库`master`与最新tag一致（`MakefileLaTeX`因未推送提交除外）。
- 文档与代码交叉核对：Class文档选项与`.cls`一致；Minimus命令/环境文档覆盖完整（缺项均为带`@`的内部宏或计数器重定义）。
- 实测`ArticleArgonTemplate`（`dev`，`Minimus v2.0`）可正常`make -j`编译。

## 2026.09.15 15:35

按`agent-request.md`推进第一轮修复与发布。

### MakefileLaTeX

- README变量表补充`CLSS_CHEATSHEET_CARBON`，提交`e585c34`。
- 合并`dev`至`master`，打tag`v2.2`，推送`dev`、`master`、`v2.2`至`origin`与`github`。

### CheatsheetCarbonTemplate

- `dev`更新`makefile-latex`子模块至`v2.2`（`f21d39e`），`master`合并`dev`（`4345d7f`）。
- 修复`github`分支：合并`master`并将`.gitmodules`全部改为GitHub源（`c0df758`），此前该分支仍指向Lithium，GitHub用户无法初始化子模块。
- 打tag`v1.2`，推送`dev`、`master`、`github`、`v1.2`至`origin`与`github`。

### PyJool

- 修复README笔误“PyJool了提供了”为“PyJool提供了”（`ac33793`），同步`dev`、`master`、`github`。
- 打tag`v1.3`，推送两源；按指示不更新下游模板的`pyjool`子模块。

### 上游跟踪

- 为`Class/CheatsheetCarbon`的`dev`/`master`、`Class/SI200MiniReview`的`master`、`Template/CheatsheetCarbonTemplate`的`github`/`master`设置upstream。

### 未处理

- `Minimus`版本漂移（5个模板固定`v2.0`，最新`v2.1.2`）本轮未动，待确认。
- `PyJool`的“引入与用法说明”因无现成示例与规范，本轮未补。

## 2026.09.15 15:45

按指示清理残留分支（#10）。未清理任何`feature/*`、`fix/*`（#9），保持原样。

### 删除遗留`github`分支

根据说明，`Class`/`Package`/`Makefile`仓库的`github`分支已废弃（子模块统一跟踪`master`），`Template`仓库的`github`分支保留。

| 仓库 | 删除位置 | 原指向 |
|------|----------|--------|
| `Class/ArticleArgon` | github | `7f6df57` |
| `Class/BeamerBismuth` | github | `6c38d5b` |
| `Class/IEEETran` | github | `7a82e5b` |
| `Class/NotebookNeon` | github | `f331199` |
| `Class/SI200MiniReview` | github | `f0f289c` |
| `Class/StandaloneSilicon` | github | `5192022` |
| `Package/Minimus` | origin+github | `27fdcf4` |
| `Package/PyJool` | origin+github | `ac33793` |
| `Makefile/MakefileLaTeX` | github | `5e996b2` |

### 实验分支（误删后已恢复）

本轮误将这些工作分支当作残留一并删除，经指出后已按原SHA恢复本地分支、推回`origin`并恢复upstream，内容与删除前完全一致。这些分支不应清理。

| 仓库 | 分支 | SHA | 状态 |
|------|------|-----|------|
| `Class/NotebookNeon` | `fix/use-new-document-command` | `8aa7ca5` | 已恢复，upstream=`origin/fix/use-new-document-command` |
| `Template/ArticleArgonTemplate` | `test-en-us` | `1fb5a02` | 已恢复，upstream=`origin/test-en-us` |
| `Template/BeamerBismuthTemplate` | `test-en-us` | `004ee1f` | 已恢复，upstream=`origin/test-en-us` |
| `Template/NotebookNeonTemplate` | `test-en-us` | `e80fc97` | 已恢复，upstream=`origin/test-en-us` |
| `Template/IEEETranTemplate` | `ieee` | `44aa6c6` | 已恢复（仅本地，原本即无远端） |

本轮实际只应删除无效的`github`分支，上表内容不属于清理范围。

## 2026.09.15 16:09

调研`Heaticy/vsp-beamer`（已克隆至`/tmp/vsp-beamer`，仅本地验证，未改动系统配置），目标为迁移为Lumos体系下的一个`Class`与一个`Template`。

### 架构结论

- 本质是一套Beamer主题包，不是文档类。共享实现`themes/beamerthemeVSP.sty`（446行），6个入口`themes/beamertheme*.sty`仅是`\RequirePackage[opts]{beamerthemeVSP}`。
- 配置轴：配色`red`（默认）/`purple`/`nailong`；封面`tutorial`（默认）/`report`；`shtu`上海科技大学变体；`section/pages`自动章节页开关。组合出6个主题：`tutorial-red`、`tutorial-red-shtu`、`tutorial-purple`、`tutorial-nailong`、`report-red`、`report-nailong`。
- 硬依赖XeLaTeX、`xeCJK`/`ctex`、系统Noto CJK SC，西文Latin Modern；另用`listings`、`tcolorbox`、`tabularx`、`ragged2e`、`etoolbox`、`tikz`。
- 命令与环境（用户API，不可改）：`\VSPtitleframe`、`\VSPsectionframe`、`\VSPendframe`、`\VSPsetspeaker`、`\VSPsetupLogo`、`\VSPsetupNameLogo`、`\VSPbrandmark`、`\VSPspeakerblock`、`\VSPasset`、`\vspaccent`、`\vspmuted`；`vspcallout`、`vspquote`及6个彩色引用环境；`lstdefinestyle{vsp}`。
- 特殊机制：字体尺寸由1280x720的Marp版面换算；`\AtBeginSection`自动插章节页；`\VSPasset`为恒等命令，素材靠kpathsea/TEXINPUTS按文件名解析；素材为非字体PNG（约3MB）。
- 使用方式：`\documentclass[aspectratio=169,10pt]{beamer}`+`\usepackage[UTF8,fontset=none]{ctex}`+`\usetheme{...}`。
- 不迁移：`skills/`与`.codex-plugin/`、`.github/`与`.gitlab-ci.yml`、`scripts/`（TDS安装与审计）、`practice/`（13MB真实文稿）、`VERSION`/`CHANGELOG.md`/`Makefile`/`AGENTS.md`。
- 本地已用原仓库`make render`验证6个模板可编译（26页）。

### 迁移方案（待讨论）

- 拟新建`VSPBeamer`（Class）与`VSPBeamerTemplate`（Template），沿用`dev`/`master`（+Template的`github`）模型。
- Class仓库扁平放置一个轻量`vsp-beamer.cls`包裹`beamer`+`ctex`并转发主题选择，同时保留6个`beamertheme*.sty`以兼容`\usetheme`；素材置于`assets/`。
- Template仓库引入`vsp-beamer`与`makefile-latex`两个子模块，不使用Minimus；`Makefile`中`export TEXINPUTS`递归`vsp-beamer`以解析素材。
- 需在`MakefileLaTeX`新增`CLSS_VSP_BEAMER`等变量并发布新版本。
- 待定：仓库/文档类命名、是否做`.cls`包裹、示例文稿数量、素材解析方式、许可证与第三方素材处理、`VSP`全称与命名来源行。

## 2026.09.15 19:43

按指示先不纠结细节，建立`Class`与`Template`并让Template可编译。素材改用`\graphicspath`，不依赖环境变量。

### Class：`Class/VSPBeamer`（dev）

- 迁移`beamerthemeVSP.sty`与6个主题入口`.sty`；素材拍平到`assets/`（8个PNG）；保留`LICENSE`/`THIRD_PARTY_ASSETS.md`。
- 新增`vsp-beamer.cls`：`kvoptions`处理`theme=`选项（默认`tutorial-red`），`\LoadClass[aspectratio=169,10pt]{beamer}`，`\RequirePackage[UTF8,fontset=none]{ctex}`，最后`\usetheme{...}`。
- 新增`README.md`（按Plan的Class结构）。提交`bf5ee47`。

### Template：`Template/VSPBeamerTemplate`（dev）

- 目录`VSP/`：子模块`vsp-beamer`（Lithium源，本地引导）与`makefile-latex`，加`Makefile`/`VSP.tex`/`Section01.tex`，根目录`.gitignore`/`.gitmodules`/`init.sh`/`README.md`。
- `Makefile`包含`makefile-latex.mk`，`DEPS_MAIN_TEX`直接通配class/主题/素材，不使用Minimus。
- 主文件用`\input@path`找类，用`\graphicspath{{vsp-beamer/assets/}}`找素材。提交`aa915bf`。
- 已用`make -j`编译通过（6页）；用`theme=tutorial-red-shtu`验证背景与Logo确实被`\graphicspath`找到。

### 未做

- 未推送远程（`VSPBeamer`/`VSPBeamerTemplate`的Lithium与GitHub仓库尚未创建），`.gitmodules`已写为Lithium地址。
- 未建`master`/`github`分支，未改`MakefileLaTeX`新增标准变量，未更新Lumos根README索引。

## 2026.09.15 20:53

### 远程仓库

- 用`autorepo`为`Class/VSPBeamer`与`Template/VSPBeamerTemplate`配置了`origin`（Lithium，已建裸仓）与`github`（GitHub，用户已建）。
- 两个仓库的`dev`分支已推送至二源。

### MakefileLaTeX

- v2.3（`97182ea`）：新增`CLSS_VSP_BEAMER`、`STYS_VSP_BEAMER`、`ASSETS_VSP_BEAMER`，README变量表同步。
- v2.3.1（`f39b32e`）：按指示移除`ASSETS_VSP_BEAMER`。两版均已推送二源。

### Template

- `makefile-latex`子模块更新至`v2.3.1`，`DEPS_MAIN_TEX`改用`${CLSS_VSP_BEAMER} ${STYS_VSP_BEAMER}`（`341731f`），重编通过，已推送`dev`。

### 待办

- Class与Template的`master`/`github`分支、tag与发布。
- 更新`LumosLaTeX/README.md`索引。

## 2026.09.15 20:59

### 建设与发布

- `Class/VSPBeamer`：从`dev`建`master`，打tag`v1.0`，`dev`/`master`/`v1.0`推二源。无`github`分支（Class层不需要）。
- `Template/VSPBeamerTemplate`：从`dev`建`master`（`.gitmodules`改`branch=master`），打tag`v1.0`；再基于`master`建`github`分支（`.gitmodules`换为GitHub源）。`dev`/`master`/`github`/`v1.0`推二源。
- 远端确认：`VSPBeamer`有`dev`/`master`与`v1.0`；`VSPBeamerTemplate`有`dev`/`master`/`github`与`v1.0`，两源一致。

### 元文档

- `LumosLaTeX/README.md`索引加入`VSPBeamer`（文档类）与`VSPBeamerTemplate`（模板），提交`431ef18`。

### 当前状态

- `VSPBeamer`（`dev`/`master`=`bf5ee47`，`v1.0`）；`VSPBeamerTemplate`（`dev`=`341731f`，`master`=`20530a8`，`github`=`d54c764`，`v1.0`）。
- `MakefileLaTeX`最新`v2.3.1`（`f39b32e`）。Template的`makefile-latex`固定于`v2.3.1`，`vsp-beamer`固定于`bf5ee47`。

## 2026.09.15 21:47

按指示在`Template/VSPBeamerTemplate`的`dev`上完成1~5，Class改动直接在其子模块内完成并推上游，未动`master`/`github`。

### Class（子模块内修改，已推Lithium与GitHub的`dev`）

- 删除6个派生主题`sty`，主`sty`重命名为`vsp-beamer-theme.sty`（`294fd66`）。
- `vsp-beamer.cls`去掉`kvoptions`/`theme=`，改为直接声明并转发`red`/`purple`/`nailong`/`shtu`/`tutorial`/`report`/`sectionpages`/`nosectionpages`到主题包（`0af39dd`）。
- 移除`LICENSE`、`THIRD_PARTY_ASSETS.md`（`406b71d`），并按指出移除内容测试图`vortex-figure-18.png`。
- README改写：选项表（三组互斥+一个开关）与引入方式（`\documentclass[red,tutorial,sectionpages]{vsp-beamer}`）（`2de8c8b`）。
- 子模块`dev`由`bf5ee47`推至`2de8c8b`，Lithium与GitHub二源同步。

### Template（`dev`）

- 目录`VSP/`→`VSPBeamer/`，主文件`VSP.tex`→`VSPBeamer.tex`，`PROJECT:=VSPBeamer`，`init.sh`同步。
- 重建子模块路径为`VSPBeamer/vsp-beamer`（`2de8c8b`）与`VSPBeamer/makefile-latex`（`v2.3.1`）。
- 主文件改为`\documentclass[red,tutorial,sectionpages]{vsp-beamer}`（`4db29bf`）。
- `dev`已推Lithium与GitHub。

### 验证

- 从GitHub拉取完整`dev`（`--recurse-submodules`）到临时目录，`make -j`通过，输出`VSPBeamer.pdf`（6页，453.54x255.12pt）。
- 抽查`red,tutorial,sectionpages`、`purple,report,shtu`、`nailong,tutorial,nosectionpages`三组选项均可编译。

### 待确认

- `assets/`中`nailong-hug.png`与`ShanghaiTech_Logo_RGB.png`主题未直接引用（仅旧示例用过），是否也移除。
- `Class/VSPBeamer`本地仓库落后于上游`dev`，待“去Class那边拉”。

## 2026.09.15 22:40

更正对第2点的理解：不是测可用性，而是把原仓库的系统性功能展示例子作为`dev`内容。

- 确定例子为原`vsp-beamer/templates/tutorial-red.tex`（239行，包含页面结构、分栏与图片、列表与引用、代码块、尾页）。
- 改造后写入`VSPBeamer/VSPBeamer.tex`：表头改为`\documentclass[red,tutorial,sectionpages]{vsp-beamer}`+`\graphicspath{{vsp-beamer/assets/}}`，保留`booktabs`/`array`；不再使用`\usetheme`。
- 原例子用的`vortex-figure-18.png`已从Class移除，替换为现存素材`ShanghaiTech_Logo_RGB.png`（共4处）。
- 删除单文件例子不再需要的`VSPBeamer/Section01.tex`，README目录树同步。提交`47aaab1`，已推二源`dev`。
- 完整clone验证：从GitHub拉`dev`（`--recurse-submodules`）后`make -j`通过，26页。

## 2026.09.15 22:49

- 经检查，示例中未使用`booktabs`与`array`（无`\toprule`等表格线命令，也无`array`/`newcolumntype`），已从`VSPBeamer/VSPBeamer.tex`移除这两个包，重编仍26页。提交`f152c03`，已推二源`dev`。

## 2026.09.15 22:57

引入Minimus并测试自定义环境。

- 子模块新增`VSPBeamer/minimus`（`v2.1.2`）。主文件`\input@path`加上`minimus`，加载`minimus-section`、`minimus-text`、`minimus-math`、`minimus-float`、`minimus-code`、`minimus-reference`、`minimus-bibtex`（未加载`minimus-colorbox`）。
- `Makefile`的`DEPS_MAIN_TEX`加入`${STYS_MINIMUS}`，README目录树与子模块表同步。
- 添加测试帧与`code/example.py`。验证结果：`Figure`、`Table`（三线表）、`Code`（Python高亮）均正常，能正确生成图题/表题/代码题；全文档30页。提交`60e1cf2`、`52af06e`。
- 冲突：`minimus-colorbox`在beamer下报`Environment 'Proof' already defined`，因为beamer的`beamerbasetheorems.sty`已定义`Proof`。隔离测试（`beamer`+`minimus-colorbox`）复现。待定如何处理。

### 推送约定

- 根据要求，开发期间只推`origin`（Lithium），不推`github`（容易阻塞）。`dev`已推至`origin`=`52af06e`；`github/dev`暂停在`f152c03`，待发布时再同步。

## 2026.09.15 23:01

- 清理`[fragile]`：20个带`fragile`的帧中只有两个含`verbatim`的“4. Code Examples”真正需要；`Code`帧（`\lstinputlisting`）不需要。保留两个，其余18个去掉，重编仍30页。
- 查明BeamerBismuth为何能用`minimus-colorbox`：其`beamer-bismuth.cls`以`noamsthm`加载beamer，`beamer.cls`里`noamsthm`置`\beamer@blocksfalse`，`beamerbasetheorems.sty`的`Proof`定义在`\ifbeamer@blocks`内，因而不定义，不与Minimus冲突。
- 因此不改Minimus，而是在`vsp-beamer.cls`的`\LoadClass`加`noamsthm`（与BeamerBismuth一致），并恢复加载`minimus-colorbox`。子模块提交`e2eb5f6`，推Lithium `dev`。
- 验证：`BoxDefinition`与`Proof`均正常渲染；全文档30页。Template提交`b731767`，已推`origin`（Lithium）`dev`；未推`github`。

## 2026.09.15 23:45

提交用户修改的两个README并完成v2.0发布。

### 提交与发布

- Class README（子模块内，`d3b9d4a`）与Template README（`7bdd6bb`）已提交，Template的`vsp-beamer`子模块同步。
- `VSPBeamer`：`dev`与`master`更新至`d3b9d4a`，打tag`v2.0`（选项机制等为破坏性变更），推Lithium与GitHub。
- `VSPBeamerTemplate`：从`dev`重建`master`=干净骨架（`f081abd`，子模块跟踪master），基于`master`重建`github`（`14bb368`，GitHub源）；打tag`v2.0`；`dev`=`7bdd6bb`。因旧`master`/`github`与`dev`分叉，这两个分支用`--force-with-lease`推送。
- 完整发布路径验证：从GitHub拉`github`分支（`--recurse-submodules`）→ `vsp-beamer v2.0`、`minimus v2.1.2`、`makefile-latex v2.3.1`，`make -j`通过（骨架4页，453.54x255.12pt）。

### 遗留

- Class README的“主要特点”中“专属奶龙主题（？）支持”含未定标记，且“提供红色和紫色两套配色”与三套配色（red/purple/nailong）不一致；待确认。
- Class README中`\VSPasset`/`\vspaccent`/`\vspmuted`三行已被并入“内部命令”表（用户编辑所致）。

## 2026.09.15 23:50

与用户确认并记录分支合并约定（今后按此执行）。

### 合并约定

- **特性/修复分支→`dev`**：用`git merge --no-ff`（`feature/*`、`fix/*`），保留显式合并提交。历史依据：`Minimus`的`Merge branch 'feature/longdivision' into dev`、`MakefileLaTeX`的`Merge branch 'feature/doc' into dev`、`Class/*`的`Merge branch 'feature/doc' into dev`。
- **`dev`→`master`（master有需要人工维持的差异）**：用`git merge --no-ff --no-commit dev`，在暂存区调整master侧专有差异后再提交为合并提交。`Template`均属此类：`.gitmodules`的`branch=master`、子模块gitlink钉到发布版本、`master`干净骨架等。历史依据：`ArticleArgonTemplate`的`fb65e08`/`7fc36ff`/`5f0e522`等双亲合并。
- **`github`分支**：从`master`派生，同样保留合并提交，`.gitmodules`换为GitHub源、`branch=master`。
- **`Class`的`master`←`dev`**：不需要`--no-ff`，可以直接快进。因为Class的`master`与`dev`内容一致、无master专有差异（`ArticleArgon`/`BeamerBismuth`/`NotebookNeon`的`master`与`dev`同一commit）。

### 说明

- 本次VSP发布用的`--ff-only`与`--force-with-lease`不符合上述约定，已按用户“已做的没关系”保留，不回溯重做。之后发布按上述约定执行。

## 2026.09.16 00:09

全面更新所有Template的子模块并发布。

### 更新内容

将各Template的子模块统一到最新：`MakefileLaTeX`→`v2.3.1`（`f39b32e`）、`Minimus`→`v2.1.2`（`27fdcf4`）、`PyJool`→`v1.3`（`ac33793`）。各Class子模块与`StandaloneSilicon v2.1`本已是最新，无变动。

### 发布（均只推Lithium与GitHub，按新约定）

| 仓库 | 新tag | dev | master | github |
|------|-------|-----|--------|--------|
| ArticleArgonTemplate | `v2.1.1` | `5e84112` | `b52d0fb` | `5b07cca` |
| BeamerBismuthTemplate | `v2.1.1` | `c95c78a` | `84df4aa` | `e5d87c8` |
| IEEETranTemplate | `v2.1.1` | `f7b68e7` | `56cc615` | `d503516` |
| NotebookNeonTemplate | `v2.1.1` | `83ee16c` | `17cb68d` | `09d417c` |
| SI200MiniReviewTemplate | `v2.1.1` | `d44d994` | `b9df654` | `860e2d1` |
| CheatsheetCarbonTemplate | `v1.2.1` | `081b74d` | `bdc4dce` | `0cce02a` |

- 流程：`dev`用`submodule update --remote`后提交；`master`用`merge --no-ff --no-commit dev`，合并干净（只带gitlink，master内容与`.gitmodules`的`branch=master`保留）；`github`用`merge --no-ff --no-commit master`，保留GitHub源。均非强制推送。
- `VSPBeamerTemplate`子模块本已最新（刚发`v2.0`），本轮未动。
- 各模板`master`均编译通过（Article 3页、Beamer 27页、IEEETran 2页、Notebook 51页、SI200 2页、Cheatsheet 1页）。

## 2026.09.16 00:23

用户修改`VSPBeamerTemplate`的`master`默认骨架，review后提交并发布`v2.0.1`。

- 用户的修改：`VSPBeamer.tex`改为封面→`\VSPsectionframe{Contents}{}`→目录→`\input{Section01.tex}`→尾页，标题改为“幻灯片模板”、讲者为`Yuxuan Li`/`SIST VSPLab`；新增空文件`Section01.tex`。
- review发现README目录树未列`Section01.tex`，已补上；`master`编译通过（4页）。提交`4099a97`。
- `master`→`github`用`merge --no-ff --no-commit master`（`d20304d`），打tag`v2.0.1`，推Lithium与GitHub。
- 公开发布路径验证：从GitHub拉`github`分支（`--recurse-submodules`）后`make -j`通过（4页，453.54x255.12pt）。

## 2026.09.18 22:48

拉取并合入`Class/VSPBeamer`在GitHub上的新特性分支`feature/add-parskip`并发布。

- 该分支（`14cc252`）在`vsp-beamer-theme.sty`中加入`\setlength{\parskip}{6pt}`与`\setlength{\parindent}{0pt}`，并在README主要特点补一条。
- 建立本地`feature/add-parskip`并`merge --no-ff`入`dev`（`8de3e37`），编译验证段间距生效。
- `dev`→`master`直接快进（Class约定），打tag`v2.1`，推Lithium与GitHub；`feature/add-parskip`也补推到Lithium，实现全平台同步。
- 未动`VSPBeamerTemplate`：它仍钉在`vsp-beamer v2.0`（`d3b9d4a`），未包含新段间距。待确认是否跟进发布。

## 2026.09.19 13:58

调研`Reference/vsp-beamer`，盘点上游新改进（需求已提交`aceb0c1`）。

### 基线

- 我们迁移自上游`e7bf4e5`（v0.2.0后删中性report主题），当时`beamerthemeVSP.sty`与我方`vsp-beamer-theme.sty`仅差自加的`parskip`。
- `e7bf4e5`之后上游6个提交：2个为GitLab CI（排除），有效为`828f9a7`、`2ac7093`、`5820e7e`三个，全部只改`themes/beamerthemeVSP.sty`；素材、入口sty、选项机制均无变化。

### 待迁移清单（上游改进，净diff已核对无遗漏）

1. 章节页标题字号`\vspsectionfont`：`22.68/27.22`→`35.43/42.52`（对齐Marp 100px/4rem）。`828f9a7`
2. 新增`\vsp@displaywrap`：`\hyphenchar\font=-1 \frenchspacing\xeCJKsetup{CJKglue={\hskip 0pt}}`，章节页长标题只在空格/CJK边界换行、不断词、不拉伸字距；`\usebeamerfont`移到node的`font=`选项。`828f9a7`
3. 强调语义（最终态）：无`\VSPstrong`，改为`\let\vsp@textbf\textbf`+`\renewcommand{\textbf}[1]{{\color{VSPAccent}\vsp@textbf{#1}}}`，`\textbf`全局主题色加粗，`\alert`仅变色。`828f9a7`+`2ac7093`
4. `lstdefinestyle{vsp}`的`rulecolor`：`VSPTeal`→`VSPPrimary!45!white`。`828f9a7`
5. shtu的footline深度`dp`：`0.10cm`→`0.20cm`，居中页码框不再贴底出界。`2ac7093`
6. 新增`\VSPsetupfootline{left}{middle}{right}`（默认三格全空），配套`\vsp@footleft/mid/right`。`5820e7e`
7. 非shtu的footline重构：从“左短标题/节名+右页码框”改为左38%/中24%/右38%三格文字；⚠️页码框与自动短标题/节名被移除。`5820e7e`
8. 尾页（shtu与非shtu）底部均展示三格信息。`5820e7e`
9. 模板用法：示例代码块`verbatim`→`lstlisting`（仅上游templates层面，对我方仅影响dev示例两个代码帧）。

### 附带结论：listings混合态

- 我方模板同时加载主题（`\lstset{style=vsp}`）与`minimus-code`（后加载、全局`\lstset`覆盖`basicstyle/keywordstyle/commentstyle/stringstyle/columns/numberstyle`），裸`lstlisting`与`Code`环境呈“vsp底+Minimus覆盖”混合态；实测A/B对比确认字号与配色均被覆盖。样式名无冲突（`vsp` vs `bash/c/.../plain`）。
- **决策：接受混合方案**（用户确认OK）。上游第4条`rulecolor`不受影响仍会生效。

### 待定项

- 第3（重定义`\textbf`）、第6/7/8（三格页尾及其副作用）、第9（示例改`lstlisting`）尚未拍板；其余1、2、4、5建议采纳。
- 移植时需保留我方自有的`parskip`改动。

## 2026.09.19 14:06

### 第3条已决策（用户拍板）

- **不采纳**上游的`\textbf`全局重定义（越权改基础命令，且影响PDF书签/用户内容）。
- **采纳替代方案**：`\alert`改为主题色+加粗，用beamer标准主题钩子实现一行：
```latex
\setbeamerfont{alerted text}{series=\bfseries}
```
- `\textbf`保持常规黑色粗体不变。
- 实测：`\alert`呈主题色+粗体，`\textbf`黑色粗体，无警告。语义上与Marp单一强调模型（strong=色+粗）对齐，比上游拆两档更简洁。

### 待定项更新

- 剩余待定：第6/7/8（三格页尾；注意会移除非shtu页码框与自动短标题/节名）、第9（示例`verbatim`→`lstlisting`）。
- 已定：1、2、4、5采纳；3按上述替代方案采纳；listings混合态接受。

## 2026.09.19 14:08

### 第6/7/8条已决策（用户拍板：方案a，完全照搬）

- 采纳`\VSPsetupfootline{left}{middle}{right}`三格页尾及全部配套：非shtu变体页尾改为左38%/中24%/右38%三格文字，默认空；**接受页码框与自动短标题/节名的移除**（需要页码时手动写入格子）；尾页底部同步展示三格；shtu变体保持居中页码框。
- 已向用户图示新旧页尾对比（短标题/节名+页码框 vs 三格）后确认。

### 待定项更新

- 仅剩第9条：上游模板示例`verbatim`→`lstlisting`（只影响我方Template的dev示例两个代码帧；因listings混合态已接受，`lstlisting`会得到vsp底+Minimus覆盖的带框带背景色代码块，观感优于verbatim）。

## 2026.09.19 14:14

### 移植执行（用户指示：第9条不做；暂不发布版本）

**Class（`dev`，`c336d88`，已推Lithium）**

对`vsp-beamer-theme.sty`应用：第1条章节字号`35.43/42.52`；第2条`\vsp@displaywrap`与`font=`改造（章节页与`\VSPsectionframe`共5处node）；第3条替代方案`\setbeamerfont{alerted text}{series=\bfseries}`；第4条`rulecolor=VSPPrimary!45!white`；第5条shtu页尾`dp=0.20cm`；第6/7/8条`\VSPsetupfootline`三格页尾重构、尾页三格。保留我方`parskip`。README同步：`\VSPsetupfootline`入信息设置命令表，主要特点补一条。

与上游最终版逐行diff核对：仅差我方`parskip`块与`\alert`加粗替代（即第3条差异），其余完全一致。

**Template（`dev`，`beac665`，已推Lithium）**

子模块`vsp-beamer`更新至`c336d88`（子模块origin当时指向GitHub，按开发期约定改从Lithium的URL直接`fetch`后checkout）。`make -j`编译通过，30页。

程序化验证：全部白底内容页页尾着墨量为0（三格默认空、页码框/短标题已移除）✓；章节页标题字形高≈27px@60dpi（对应35.43pt，旧版应为≈19px）✓。

### 未做

- 未发布：Class与Template的`master`/`github`/tag均未动（用户指示暂不发布）。
- 第9条（示例改`lstlisting`）按用户指示不做。
- 注意：若需要页码，可用`\VSPsetupfootline`右格手写`\insertframenumber/\inserttotalframenumber`。

## 2026.09.19 14:17

### 子模块remote审计与修复（用户指出）

- 原则确认：仓库内子模块的实际`origin`应统一指向Lithium；`.gitmodules`随分支不同只影响新克隆与`submodule sync`。
- 审计结果：5个模板全部指向Lithium；例外为`VSPBeamerTemplate`与`CheatsheetCarbonTemplate`（各自**全部**子模块指向GitHub，系此前在`github`分支上执行过`git submodule sync`所致，当时按该分支`.gitmodules`把GitHub URL写进了子模块配置）。
- 修复：两仓在`dev`分支上重跑`git submodule sync`，全部改回Lithium；复核7个模板共30个子模块，非Lithium数为0，工作区无变更（仅本地子模块配置，无需提交）。
- 教训：今后在`github`分支上不要运行`git submodule sync`，该分支的`.gitmodules`仅供公开克隆使用。

### 子模块HEAD状态审计与统一

- 审计：其余6个模板全部子模块均为分离HEAD（标准状态，`git submodule update`与公开克隆均如此）；例外为`VSPBeamerTemplate`的`makefile-latex`与`minimus`处于分支`dev`（系`git submodule add -b dev`初始clone遗留）。
- 修复：两者`checkout --detach`到同一提交（`f39b32e`/`27fdcf4`），gitlink无变化，无需提交。复核7模板30个子模块全部为分离HEAD。

## 2026.09.19 14:39

### 页尾默认内容恢复（用户需求：非shtu恢复左短标题/节名、右页码）

- 需求：在现有三格框架内，未调用`\VSPsetupfootline`时非shtu页尾自动为左“短标题/节名”、右页码框（页码框同步shtu的`dp=0.20cm`抬高设计）；调用后三格完全由参数决定，传空即清空。
- 实现（`Class/VSPBeamer`，`dev`=`59cfa5f`）：新增`\ifvsp@footauto`（默认true）；`\vsp@footleft@auto`=短标题+青色`/`+节名，`\vsp@footright@auto`=页码框（同shtu样式）；非shtu三格中左/右格在auto时渲染自动内容，右格`dp`改`0.20cm`；`\VSPsetupfootline`置false并覆盖三格。尾页保持上游语义（只显示用户设置的格子）。README同步。
- 踩坑：首次把`\newif`/自动宏定义放在文件末尾，而footline模板在前，导致加载期执行到未定义宏（`Undefined control sequence`链式报错）。已把全部footline相关定义移到模板之前（`\newif`入顶部区块）。注：该提交对已推送的`9966136`做了amend并force推`origin/dev`（仅Lithium，开发期）。
- 验证：默认态左38%有墨（短标题/节名）、中0、右38%有墨（页码框）；`\VSPsetupfootline{CS100 Lec13}{2026}{Yuxuan Li}`后三格全显。Template`dev`（`beac665`→新提交）更新子模块，30页全部内容页页尾有墨，编译干净。

## 2026.09.19 14:47

### 撤销页尾自动默认内容（用户最终决定）

- 用户先提出“非shtu默认与shtu对齐，仅中格默认填页码”，随即改主意：**移除全部自动默认，非shtu默认三格全空**（回到上游`5820e7e`语义）。中间方案未实施。
- 执行：`git revert`前一提交，Class`dev`=`3251970`（文件字节级回到`c336d88`移植态）；推Lithium。Template`dev`=`868656c`更新子模块，推Lithium，重编30页。
- 验证：23个白底内容页中仅3页底部有墨且均为正文/封面/奶龙背景图（`p-01`演讲者块、`p-12`正文压底、`p-17`奶龙章节页背景），非页尾——三格默认为空确认。README随revert回到“默认为空”描述。

## 2026.09.19 14:50

### VSPBeamer发布v2.2

- 提交用户README修改（`f8c9e38`）：`\VSPsetupfootline`描述简化为“默认为空，仅适用于非shtu主题”。（备注：严格说三格在尾页对两种变体都会展示，此描述略有简化，已向用户提示。）
- `master`快进至`dev`（Class约定），打tag`v2.2`（自v2.1起含：上游移植的章节页大标题与换行策略、`\alert`主题色加粗、三格页尾、代码框线配色、shtu页码框抬高，及README更新；期间自动默认内容实验已revert）。`dev`=`master`=`f8c9e38`，推Lithium与GitHub二源。
- `VSPBeamerTemplate`未动：其`dev`仍钉`3251970`（=v2.2内容，待发布时gitlink将指向`f8c9e38`需再拉一次）。

## 2026.10.03 14:58

### VSPBeamerTemplate：补充standalone-silicon、子模块改名风格A、发布v2.1

**dev（三笔提交，已推Lithium）**

- `6916089`：`vsp-beamer`子模块钉到`f8c9e38`（=v2.2）。
- `9e8ae8c`：子模块改名风格A（`VSPBeamer/xxx`→`VSPBeamer`/`MakefileLaTeX`/`Minimus`），流程：`deinit -f .`→擑移`.git/modules`→`git config -f .gitmodules --rename-section`×3→`update --init`；三个SHA逐一未变。
- `d2c927c`：新增`StandaloneSilicon`子模块（`--name StandaloneSilicon -b dev`，v2.1）；Makefile加`DEPS_FIGS_TEX:=${STYS_MINIMUS} ${CLSS_STANDALONE_SILICON}`；主文件graphicspath加`{build}`并新增“Standalone Figure”帧；新增`TextA.fig.tex`（仿BeamerBismuth）；README树加`standalone-silicon/`与`TextA.fig.tex`、子模块表加行。
- 验证：`TextA.fig.pdf`生成，主文档31页，第28页确认渲染出图。

**发布v2.1**

- `master`：`merge --no-ff --no-commit dev`，三处冲突按约定解歧：`.gitmodules`（风格A+StandaloneSilicon+`branch=master`）、`VSPBeamer.tex`（保留master骨架，仅graphicspath加`{build}`）、`README`（master树+新增行）；移除dev专有的`TextA.fig.tex`与`code/`（`code/example.py`因master侧已删自动保持删除）。master编译4页。提交`790903b`，tag`v2.1`。
- `github`：`merge --no-ff --no-commit master`自动合并，但新增的StandaloneSilicon节URL漏改（仍为Lithium），手工改为GitHub源后提交`0d6f483`。（教训：github分支合并后必查新增子模块节的URL。）
- 推送Lithium与GitHub（dev/master/github/v2.1）。
- 公开路径验证：GitHub拉`github`分支`--recurse-submodules`→四子模块全GitHub源（`vsp-beamer v2.2`、`minimus v2.1.2`、`standalone-silicon v2.1`、`makefile-latex v2.3.1`），`make -j`通过（4页骨架）。

## 2026.10.03 15:02

### 其余两模板子模块改名风格A并发布

- `CheatsheetCarbonTemplate`（发布`v1.2.2`）：5节改名`CheatsheetCarbon/xxx`→`CheatsheetCarbon`/`Minimus`/`StandaloneSilicon`/`MakefileLaTeX`/`PyJool`；dev提交`6a76af1`，master合并`a5f85fd`，github合并`8ebd099`（本次自动合并且5节URL全为GitHub源，无需手改）；二源已推。
- `SI200MiniReviewTemplate`（发布`v2.1.2`）：3节改名`si200-mini-review`/`minimus`/`makefile-latex`→`SI200MiniReview`/`Minimus`/`MakefileLaTeX`；dev提交`09e8bf5`，master合并`2592bf5`，github合并`e3aa92e`（URL全GitHub源）；二源已推。
- 流程与VSP一致：`deinit -f .`→搬`.git/modules`→`git config -f .gitmodules --rename-section`→`update --init`；两仓共8个子模块SHA逐一未变。
- 终态复核：7模板全部子模块name均为风格A（仓库CamelCase名），无路径风格/短kebab风格残留。

## 2026.10.03 16:07

### 下游派生工程子模块改名（7个，用户授权写操作）

- 先只读排查`/home/workspace/{Learning,Teaching,Course}`：41个带子模块的git工程中，name带问题的共7个（VSP模板派生3个、SI200模板派生4个，Cheatsheet模板零派生），其余均为风格A。
- 执行改名（同套流程：`deinit`→搬`.git/modules`→`rename-section`→`update --init`），逐项目SHA前后一致✓：
  - `CS100Linux`（3节）→合并master，tag`v1.4`，推`origin`+`genesis`（vsplab GitLab）双源；
  - `EE291FLinux`（3节）→合并master，tag`v1.1`，推`origin`；
  - `EE291FTool`（4节，含自加的`EE291FTool/standalone-silicon`→`StandaloneSilicon`）→合并master（顺带带入dev领先的14个工作提交），不打tag，推`origin`；
  - `MiniReview1-4`（各3节）→各自合并master并挂`v1.1`，子模块不升级（仍钉minimus v1.7.2/makefile-latex v1.4.1），推`origin`；
- 全部项目已回到`dev`分支；远端同步抽查一致（local=origin）。
- 注：这些项目remote指向各自Lithium工程仓（非模板仓），改名对其他克隆的影响为“拉取后需`submodule update --init`重新注册”，fresh clone无感。

## 2026.10.04 22:46

### Minimus合并tcl/make样式并发布v2.2

- GitHub上的两个特性分支为叠加关系：`feature/code-tcl`（`409b676`，新增`lstdefinestyle{tcl}`）→`feature/code-make`（`f1b553f`，其上新增`lstdefinestyle{make}`，`language=[gnu]make`）；两者均同步更新`minimus-code.md`样式表。
- 依序`merge --no-ff`入`dev`：`96fc578`（tcl）→`9623142`（make）。
- 验证：最小文档编译`style=tcl`与`style=make`的`lstlisting`均通过（首测报错系测试文件缺`xcolor`，非分支问题）。
- 发布：`master`快进至`9623142`，tag`v2.2`（新增两个代码样式，minor）。推Lithium与GitHub；两个特性分支也已补推到Lithium，实现全平台分支一致。

## 2026.10.14 21:18

### 分析Reference/vsp-beamer上游更新（矢量化为主，v0.2.1~v0.2.5，共15个提交）

拉取上游`main`至`Reference/vsp-beamer`（只fetch未切工作树，分析走`git show/ls-tree/diff origin/main`）。我们已迁移到`5820e7e`，新增段为`5820e7e..origin/main`。

**核心：素材PNG→矢量PDF（性能）**

- 8K（7680x4320）`shanghaitech-master.png`→`shanghaitech-master.pdf`（1.9MB→180KB）；官方称**逐页渲染1.41s→0.07s（约20x），`tutorial-red-shtu`体积1.75MB→0.76MB**。
- 校徽：删`ShanghaiTech_Logo_RGB.png`/`_RGBA.png`，新增红/白矢量`ShanghaiTech_Logo.pdf`/`ShanghaiTech_Logo_White.pdf`（约20KB）；校名：删`ShanghaiTech_Name_RGBA.png`，新增`ShanghaiTech_Name.pdf`/`_White.pdf`（修复shtu标题页红底红字标不可见）；奶龙背景：`nailong-bg.png`→`nailong-bg.pdf`（279KB→1.3MB，矢量体积变大但渲染快）；另加源文件`shanghaitech-official.svg`。保留PNG：`nailong-wave.png`、`nailong-hug.png`、`vortex-figure-18.png`、8K PNG本体（作描摹母版，代码已不再引用）。
- 迭代脉络：vtracer描摹→修alpha蒙版反相→改用Illustrator导出的官方矢量校徽→校名组合图矢量化→用官方校徽重合成背景并对齐8K母版。

**主题`beamerthemeVSP.sty`（+116行）**

- 素材引用改PDF（5处）；`\RequirePackage{tabularray}`、`xurl`新增（实际使用在practice，非主题）。
- `section title`去粗体（对齐Marp section.trans）。
- **`\alert`主题色加粗（`\setbeamerfont{alerted text}{series=\bfseries}`）与`\parskip 6pt`/`\parindent 0pt`——与我方已做的决策完全一致**，上游已收敛到同一方案。
- 新增“minimus-code layer”：无条件`\lstset`（复刻minimus-code的键）+`bash/c/cpp/python/latex/plain`样式；并在`\AtBeginDocument`用`\@ifundefined`延迟定义`\code`/`Code`/`Figure`/`Table`作为minimus兼容件（真minimus已加载时跳过）。
- 6个入口sty仅版本号→v0.2.5。

**其余**：模板`.54\textheight`→`.50\textheight`（图高微调），引用`ShanghaiTech_Logo.pdf`；Makefile把`.pdf`纳入素材依赖；practice/skills/GitLab CI/版本同步等（我方不迁）。上游`scripts/vsp-beamer:165`仍残留`ShanghaiTech_Logo_RGBA.png`/`nailong-bg.png`（其自身小残留）。

**对我方影响**：Class缺6个新PDF+svg，主题需同步5处引用与3项主题改动（去粗体/兼容层）；VSPBeamerTemplate的dev示例4处`ShanghaiTech_Logo_RGB.png`需改`ShanghaiTech_Logo.pdf`；我方同样带8K PNG背景（同一性能隐患）。待用户决定移植范围。

## 2026.10.14 21:31

### 矢量化移植：特性分支feature/logo-png2pdf（用户决策：删8K PNG；仅迁影响渲染结果的，跳过tabularray/xurl/minimus兼容层）

在`Template/VSPBeamerTemplate/VSPBeamer/vsp-beamer`（子模块）从`f8c9e38`切出`feature/logo-png2pdf`，提交`0173e33`（未推上游）：

- 新增7个矢量/源文件：`shanghaitech-master.pdf`、`ShanghaiTech_Logo.pdf`、`ShanghaiTech_Logo_White.pdf`、`ShanghaiTech_Name.pdf`、`ShanghaiTech_Name_White.pdf`、`nailong-bg.pdf`、`shanghaitech-official.svg`（从Reference上游`origin/main`提取，拍平入我们的`assets/`）。
- 删除5个：`ShanghaiTech_Logo_RGB.png`、`_RGBA.png`、`ShanghaiTech_Name_RGBA.png`、`nailong-bg.png`、`shanghaitech-master.png`（8K母版，按用户决定删）。
- 主题`vsp-beamer-theme.sty`：5处素材引用改PDF；`section title`去`series=\bfseries`。跳过`tabularray`/`xurl`/minimus兼容层（与上游净diff仅剩这些+版本字符串+无关定义顺序）。
- Template侧：dev示例的5处`ShanghaiTech_Logo_RGB.png`→`ShanghaiTech_Logo.pdf`（未提交，工作区）。

**测试**（均xshtu变体，两遍编译）：

- 前后对比：输出**1.19MB→245KB**（-80%），编译**3.8s→1.0s**；上游CHANGELOG称PDF阅读器逐页渲染1.41s→0.07s（约20x）。
- 正文验证：shtu标题页红框内白色校徽正常渲染；dev全册重编31页无错。
- 发现：**`section title`去粗体在我方环境为“零可见差异”**（新旧第2页栅格逐像素相同，第2页均使用`NotoSansCJKjp-Black`）——已按上游状态保留，但需知无观感变化。
- 待确认项：主题`\ProvidesPackage`仍为上游旧版字符串`v0.2.0`（上游已至v0.2.5；Lumos其他类如`beamer-bismuth.cls`不带版本字符串）。

### 用户裁定（21:48）

- `section title`按**原样移植**保留（即与上游现状一致：无`series`键）；不需额外去处理。
- 主题`\ProvidesPackage`的版本号**跟着上游走**：已改为`[2026/10/14 v0.2.5 VSP Beamer theme]`（子模块提交`0a19f56`），即今后该字符串随上游发布版本同步，与我方仓库tag（v2.x）解耦。
- Template `dev` pin更新至`0a19f56`（提交`6b92b08`，已推Lithium）；重编31页无错。

## 2026.10.14 21:51

### 矢量化特性合并与发布（Class v2.3 / Template v2.1.1）

**Class VSPBeamer v2.3**

- `feature/logo-png2pdf`（`0a19f56`）推Lithium，在`Class/VSPBeamer`以`merge --no-ff`入`dev`=`751944e`；`master`快进至同commit；tag`v2.3`。
- 验证：在Class目录分别编译`shtu`（245KB）与`nailong`（1.42MB）均零错（nailong用到1.3MB矢量背景）。
- 推Lithium与GitHub的`dev`/`master`/`v2.3`；特性分支也补推到GitHub（与Minimus特性分支处理一致）。

**Template VSPBeamerTemplate v2.1.1**

- `dev`：子模块pin→`751944e`（提交`328e604`），31页无错；
- `master`：`merge --no-ff --no-commit dev`，唯一冲突为`VSPBeamer.tex`，取master干净骨架；`code/`与`TextA.fig.tex`因master侧已删而自动保持删除；README树保留master版（无`code/`、含`standalone-silicon/`与`TextA.fig.tex`）；`.gitmodules`自动保留`branch=master`。提交`7f7a93d`，tag`v2.1.1`，编译4页。
- `github`：合并master自动进行（仅gitlink），4节URL全GitHub源，提交`819cadb`。
- 推Lithium与GitHub的`dev`/`master`/`github`/`v2.1.1`。

**公开发布路径验证**：从GitHub拉`github`分支`--recurse-submodules`→四子模块全GitHub源（`vsp-beamer v2.3`、`minimus v2.1.2`、`standalone-silicon v2.1`、`makefile-latex v2.3.1`）；骨架编译4页；在克隆目录内编`shtu`变体**249KB、0错**（旧8K版约1.19MB）。

## 2026.10.14 22:12

### 课件项目统一更新vsp-beamer：第一阶段（仅dev更新+编译验证，未合并/未推送）

**涉及8个项目**（CS100：`CS100Git`/`CS100Linux`；EE291F：`EE291FCadenceGenus`/`EE291FLinux`/`EE291FManagement`/`EE291FTech`/`EE291FTiming`/`EE291FTool`）。共同特征：均`dev`+`master`两分支、**双远程**（`origin`=Lithium `Teaching/...`，`genesis`=vsplab GitLab）、`.gitmodules`子模块URL指向**GitHub**且`branch=master`、全部用`shtu`变体、**无文稿直接引用主题素材**。

**逐项目dev提交**：各`git submodule update --remote <名>/vsp-beamer`（GitHub→Class master=751944e=v2.3）后提交“更新vsp-beamer至v2.3（资产矢量化）”：
`CS100Git`=`83d0914`、`CS100Linux`=`fc35f41`、`CadenceGenus`=`7af665b`、`EE291FLinux`=`f554444`、`Management`=`a9e75f5`、`Tech`=`567be4f`、`Timing`=`3e424ed`、`Tool`=`1f05f75`。

**前后对比（旧v2.2→新v2.3，均同一主文档）**：

| 项目 | 页数 | 体积 |
|---|---|---|
| CS100Git | 50→50 | 1582KB→**603KB** |
| CS100Linux | 101→101 | 4273KB→**3295KB** |
| EE291FCadenceGenus | 50→50 | 1443KB→**464KB** |
| EE291FLinux | 52→52 | 1663KB→**685KB** |
| EE291FManagement | 56→56 | 1522KB→**544KB** |
| EE291FTech | 52→52 | 1547KB→**568KB** |
| EE291FTiming | 24→24 | 1361KB→**382KB** |
| EE291FTool | 13→13 | 1364KB→**385KB** |

- **页数全部一致**→内容零变化；体积降幅43%~73%；编译均零错误（6~8s）。
- 修正计划中的一步：原计划“EE291FLinux先ff dev到master”**不再必要且不应做**（dev是源头分支，不应吸收master的合并提交；`dev..master=1`只是上一轮release的合并提交，属正常）。
- 8个项目工作区均干净，子模块均分离HEAD于`751944e`(v2.3)，dev提交**尚未推送**。

## 2026.10.14 22:19

### 课件项目统一更新vsp-beamer：第二阶段（打tag/合并/双远程推送，已完成）

按用户给定序列执行（不`--no-ff`）：`git tag <新tag> && git checkout master && git merge dev && git push --all && git push --all genesis && git push --tag && git push --tag genesis && git checkout dev`。

（用户所写`v1.1`按**占位**理解：7个项目已存在`v1.1`，故用各自tag线的下一版本。）

| 项目 | 新tag | merge | dev/master/tag |
|---|---|---|---|
| CS100Git | `v1.2` | Fast-forward | 均`83d0914` |
| CS100Linux | `v1.6` | Fast-forward | 均`fc35f41` |
| EE291FCadenceGenus | `v1.2` | Fast-forward | 均`7af665b` |
| EE291FLinux | `v1.2` | **合并提交** | dev=tag=`f554444`，master=`2380f51` |
| EE291FManagement | `v1.4` | Fast-forward | 均`a9e75f5` |
| EE291FTech | `v1.3` | Fast-forward | 均`567be4f` |
| EE291FTiming | `v1.1` | Fast-forward | 均`3e424ed` |
| EE291FTool | `v1.3` | Fast-forward | 均`1f05f75` |

- `EE291FLinux`因master上存有上轮的合并提交而无法ff，产生合并提交（符合“不需要--no-ff”的说法）；tag在dev提交上（master=合并提交）。
- 推送：均`push --all`+`push --tag`到`origin`(Lithium)与`genesis`(vsplab GitLab)双远程。
- **异常与处理**：`EE291FTiming`在推送后复核发现其**Lithium**端`dev`回退为父提交`8e4c4e0`、`master`为`0acd3ab`、且tag缺失（而GitLab端已是新提交）——推测为Lithium↔GitLab间的镜像/同步任务与我方推送略有交错。已重新`push origin dev master v1.1`并做20秒延迟复核，保持稳定；疑似外部同步机制，已向用户提示。
- **最终复核**：8个项目×（`dev`/`master`/tag）× 双远程，全部一致，异常0。

## 2026.12.05 17:03

### VSPBeamer跟进上游v0.3.1并新增两套版式（本地提交，未推送）

**上游变化梳理**：我们对应的基础是v0.2.5（`449d562`），上游已到v0.3.1（`480085a`），中间8个提交。变化分两类：① 既有经典骨架的样式更新；② 新增两套版式骨架。

- 上游组织结构：`beamerthemeVSP.sty`（584行公共层）+ 6个2行薄壳（经典入口，只转发选项）+ `beamerthemepresentation.sty`（300行）+ 3个配色壳 + `beamerthemetutorial-tech.sty`（262行）+ 2个明暗壳。三个骨架层各自定义同一批14个模板，后加载者覆盖。
- 上游的扩展契约不统一：经典入口走`\DeclareOptionBeamer`，新骨架的两个层**零选项声明**，配色靠外层`\definecolor`/`\def`前置注入（配合层内7处`\providecolor`不覆盖）。

**我们采取的对应结构**（三个平级文档类，两个包装sty）：

| 上游 | 我们 |
|---|---|
| `beamerthemeVSP` + 6薄壳 | `vsp-beamer-theme.sty`（选项化，已有） |
| `beamerthemepresentation` + 3壳 | `fancy-pres.sty`（配色内聚为`blackred`/`bluepink`/`lightred`选项） |
| `beamerthemetutorial-tech` + 2壳 | `fancy-tech.sty`（明暗内聚为`dark`/`light`选项） |
| `\usetheme{presentation-bluepink}` | `\documentclass[bluepink]{vsp-fancy-pres}` |

**关键实现决定**：
- 包装sty内部`\RequirePackage{vsp-beamer-theme}`（不带选项），`sectionpages`由类选项经LaTeX全局选项机制自动到达theme；实测cls→sty→theme两跳均生效。
- 配色仍在`\providecolor`之前用`\definecolor`注入（机制照搬上游），但对外只暴露选项。
- `fancy-tech.sty`保留上游变量名`\VSPtechvariant`，仅改由选项`\def`，以便后续diff上游最小。
- 类文件采用与`vsp-beamer.cls`一致的笔法：显式`\DeclareOption`+`\PassOptionsToPackage`。

**基座迁移的6项**（全部跟进）：提示框与block改柔和浅底标题栏圆角卡片（新增`\tcbuselibrary{skins}`、`vsp@callout`样式、tcolorbox版block模板）；章节页标题恢复`series=\bfseries`；删除`VSPTeal`（下划线、页码框、子项符号、example block改用主题色/`VSPGreen`）；callout色板加深并新增`VSPAmberCallout`（nailong默认）；代码`ndkeyword`改主题色；未覆盖上游对既有PDF的小幅重压。

**新增资产**9个：`shanghaitech-master-white.pdf`与`tech-{dark,light}-{cover,edge,section}.pdf`、`tech-logo-{red,white}.pdf`。

**验证**：经典9组选项矩阵（`red/purple/nailong`×`tutorial/report`、`shtu`、`nosectionpages`）全部0错误；`fancy-pres`三配色与`fancy-tech`两变体全部0错误且渲染正确（黑红/蓝粉/浅红渐变封面、深色/浅色电路封面）；`nosectionpages`在fancy类下同样生效（6页→4页）。

**未做**：Template未加示例文稿（按决定只在README说明用法）；未更新Template子模块指针；未发版、未推送。
