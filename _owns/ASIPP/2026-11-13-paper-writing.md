---
title: "论文撰写和投稿"
author: chgwan
render_with_liquid: false
mermaid: true
---

## 论文署名

**下面署名一个标点符号都不能错**

中文名：中国科学院合肥物质科学研究院等离子体物理研究所，合肥 230031，中国

英文名：Institute of Plasma Physics, Hefei Institutes of Physical Science, Chinese Academy of Sciences, Hefei 230031, China

中文名：中国科学技术大学，合肥 230026，中国

英文名：University of Science and Technology of China, Hefei 230026, China

**满足毕业条件后，建议将署名的第一单位改为合肥物质科学研究院**，这样的话，不仅可以拿到科研奖励，对于未来的职业发展也有帮助。

用到EAST数据，需要在作者名列表中**加上 EAST team**, 其中 EAST team 的 affiliation 是 Institute of Plasma Physics, Hefei Institutes of Physical Science, Chinese Academy of Sciences, Hefei 230031, China


## 软件和 LaTeX 模板

- 论文撰写 -- **优先使用 LaTeX**（也兼容 LyX），基于 IOP 模板
- 文献管理 -- 使用 Zotero，配置方法见 [AI tokamak 入门指南](../AI-tokamak-tutorial/#文献管理)
- IOP 模板下载位置：https://www.kdocs.cn/l/cbc9uJBTrkSa，[IOP 模板安装方法](../../texlive-install-IOP-template/)
- Nuclear Fusion 相关模板，请**优先基于该 LaTeX 模板进行撰写**，该模板的格式经过本人优化，看起来更加优美，能让审稿人看的更爽，模板见 [NFTemplate](https://github.com/chgwan/chgwan.github.io/tree/gh-pages/assets/codes/NFTemplate)，包括 [Nuclear_Fusion.tex](/assets/codes/NFTemplate/Nuclear_Fusion.tex)、[Library.bib](/assets/codes/NFTemplate/Library.bib)（如需 LyX 版本亦提供 [Nuclear_Fusion.lyx](/assets/codes/NFTemplate/Nuclear_Fusion.lyx)），请修改 Preamble 部分中的作者部分，需要改为 第一作者 et al 的形式。

## 论文排版技巧
- 所有的图片，除非没有 pdf 版本的图片，否则的话**全都使用 pdf 矢量图**。
- 如果喜欢 latex overleaf, 建议使用 **中国科技云** overleaf 共享网站 https://latex.cstcloud.cn/project。
- 其他格式 一般按照 Nuclear Fusion 格式，特别注意文献引用和图表引用
- 最好保证自己的**英文论文能用 pdflatex 编译不出错**，这样才是各类英文期刊比较容易通过的格式。
- 除非必要否则不要出现 Unicode，特别是 .bib 文件同样不允许出现 Unicode。如果使用的 Zotero，设置方法是 Settings ->  Better BibTex -> {BibLaTex, BibTex, Export BibTex }-> Export unicode as plain-text latex commands.

## 论文撰写

- 如果需要写专利的话，**专利提交和公开一定要在论文**之前。专利的申请日要在论文发表日之前。
- 投稿之前一定要让 chenguang.wan@ipp.ac.cn 确认作者列表，这个十分重要！！！
- 如果合适的话，在论文投稿之前，最好写一个 **专利和软著**
- 论文投稿之前，需要在 pinboard 上 **公示**（[公示方法参考](#等离子体所论文投稿流程-deprecated)），并按照 2026 年新规完成投稿前审查与发表后缴存（详见 [合肥物质院学术论文管理新规](#合肥物质院学术论文管理新规)）。
- 基本流程：论文初稿 &rarr; 专利 &rarr; 软著 &rarr; 投稿前审查（获取审查编号） &rarr; 投稿 &rarr; 录用后关联数据缴存（ScienceDB）与论文缴存（PubScholar） &rarr; ARP 核查获取论文唯一编号。
- 所有论文全都用我的账号投稿，这样我能最快的和编辑沟通。（惨痛经验可以详询 Minglong Wang）

### 论文撰写其他需要注意的细节

- 不要中英文标点混排，因为半角和全角符号的处理方式不一样，容易出现很奇怪的错误。比较容易出错的有：中文:"（）", 和英文 "(),", 即括号，逗号，句号，引号。
- `~ 是 \sim 而不是直接敲 ~`
- `.bib` 文件， Key 最好以 author-FirstName.capitalize+year, 姓首字母大写 + 年份，如果重复的话，即后面缀上 a,b,c 用以区别。即 `Wan2025c` 这种格式
- 最好每个参考文献都有 doi，没有 doi 的时候最好有 url，而且**只能出现一个链接**，doi 优先，没有 doi 再选择其他链接, 可以使用 [bibclean](/assets/codes/bib/bibclean) 脚本检查和清理：`python bibclean refs.bib -i`，运行后没有出现 warning 即可。

## 论文致谢
这个部分非常重要，关系到科研项目是否能顺利结项。

1. 如果用到EAST数据需要添加下列语句：
    > We thank the staff members at EAST in Hefei (https://cstr.cn/31130.02.EAST ), for providing technical support and assistance in data collection and analysis.
2. 其次对于所有在本论文中帮助过你的人，但是不在论文作者中，需要在致谢部分给出
3. 项目致谢，这部分需要让 chenguang.wan@ipp.ac.cn 确认

> **高技术处提醒**：高技术项目在发表论文时，建议**不标注具体的项目类别等信息**，且**不建议与国防机构共同发表论文**（项目验收时按项目组成员身份、执行期内发表及与项目研究内容相关等方面判断资助归属）。
{: .prompt-warning }

### 推荐审稿人列表

[不宜公开内容，列表见链接](https://kdocs.cn/l/cewDvJxZMyPX)


## 推荐引用的论文

请从下列论文中挑选与自己工作相关的进行引用，不需要全部引用。

- [Zotero](https://www.zotero.org/chenguangwan)
- [Google Scholar](https://scholar.google.com/citations?user=ncURiLEAAAAJ&hl=en)


## 合肥物质院学术论文管理新规

- **政策依据**：《合肥物质院学术论文管理暂行规定》（科合院发科规字〔2026〕5 号）。
- **适用范围**：合肥物质院全体科研人员（含研究生）以合肥物质院为署名单位发表的全部学术论文。
- **已发表论文唯一编号制度**：每篇论文须完成 **① 投稿前审核 → ② 论文关联数据缴存（ScienceDB） → ③ 录用论文缴存（PubScholar）** 三项手续，经 ARP 核查通过后由科研规划处统一赋予**唯一编号**（纳入合肥物质院论文管理台账，是认定已发表论文的唯一凭证）。
- **2026年1月1日起发表的全部论文**：须按要求缴存至 PubScholar，并及时在 ScienceDB 缴存关联数据（中科院要求首发比例不低于 80%、缴存比例不低于 95%）；**涉及专利的，须在专利申请/发表后再公开缴存**，避免影响专利新颖性。

> **2027年1月1日起强制执行**：所有以合肥物质院为署名单位发表的学术论文，**必须取得已发表论文唯一编号**。未取得唯一编号的论文，财务处**不予报销版面费/APC**，研究生处导师评优和遴选**不予认定**，人事处考核和岗位聘用**不予认定**，全院各类考核、评价、奖励等工作中均**不予认定**。
{: .prompt-danger }

```mermaid
flowchart LR
  A["1. 投稿前审核（ARP / 审查表）"] --> B["获得审查编号后投稿"]
  B --> C["2. 关联数据缴存（ScienceDB）"]
  B --> D["3. 录用论文缴存（PubScholar）"]
  C --> E["4. ARP 核查（档案馆 → 文情中心 → 科研规划处）"]
  D --> E
  E --> F["生成已发表论文唯一编号"]
```

### 1. 投稿前审核（获取“论文审查编号”）

- **提交时机**：首次投稿前必须完成审查（此后如有重大修改需重新审查）；办理版权转让协议、非涉密证明等出版社要求的盖章证明文件前，也须先提交审查表。
- **申报材料**：填写[《中国科学院合肥物质科学研究院学术论文、著作审查表》](https://www.hf.cas.cn/lmjx/glbm/kyghc/kyc_kyghc/bgxz/lwsc/)，附**投稿全文**；走 ARP 线上审查时，须同时上传**投稿全文**和签字的**承诺书**（两项均为必选附件）。
- **原始数据与归档**：表中须填写科研数据原始记录存放地（所/中心、室/课题组），作者应按要求妥善保存和处理科研原始记录；审查表纳入归档管理，保存期限一般为 3–5 年备查。
- **签字与回避要求**：
  - 须由第一作者、通讯作者、导师签字（研究生发表论文须经导师签字审核；导师为通讯作者时以上两栏可合并签字）。
  - **审核人员不得为本论文作者**。
  - 如需申请专利，**请先申请专利**，以免造成新颖性丧失。
- **审批路径**：
  - **公开项目**：研究室/课题组负责人审核 → 科研规划处审批（康升红）。正在推进通过新一代 ARP 系统线上审核（`学术论文管理` → `学术论文、著作审查`，拟 2026年12月正式运行）。
  - **内部 / 秘密项目**（走线下审查）：研究室/课题组负责人审核 → 定密责任人审核（参与过涉密课题的人员署名的论文须经定密责任人审核） → 高技术与质量处审核（李中阳） → 科研规划处审批（康升红）。
- **盖章办理**：
  - **版权转让协议**：审查表审核通过后，线上申请用章，由院办盖章，审查表存档备查。
  - **非涉密证明**：由科研规划处出具审查表复印件（或网上打印审批单），交保密办盖章，审查表存档备查。
- **学术交流 / 成果展示提醒**：提交学术交流材料、成果展示材料或信息简报前，同样须先提交《学术交流、成果展示审查表》及附件材料（参与项目类型为“公开”的可在 ARP 线上提交 `学术报告、宣传交流审查`）。

> **学生开通 ARP 账号**：如学生作为第一作者线上申请论文审核，可将姓名、邮箱、所属部门等信息发送至 `arp.nic@hfcas.ac.cn`，信息中心完成审批即可使用。
{: .prompt-tip }

### 2. 论文关联数据缴存（ScienceDB）

- **缴存平台**：[ScienceDB 科学数据银行](https://www.scidb.cn)（使用邮箱注册激活，也可通过中国科技云、GitHub、ORCID 或微信账号登录）。
- **时机与自主归档**：
  - 论文录用后及时缴存至 ScienceDB；投稿过程中期刊要求上传关联数据供审核的，**应优先选择 ScienceDB**。
  - 已在其他平台（如 figshare、Zenodo、CCDC 等）发布的数据，须同步在 ScienceDB 进行**自主归档**补缴：著录页“数据集是否已在其他平台发布”选择“是”，填写原平台**数据集 DOI**（非论文 DOI）与访问链接；标题、简介、作者、文件须与原平台一致，否则将被退回修改。
- **提交范围**：直接支撑论文结论和图表的原始数据及衍生数据（“作者用于直接支撑论文结论的数据”为**必须提交类型**），包括实验数据、代码、模型/算法、晶体结构、分子式、实验视频、图表原始数据等。
- **填报与操作要点**：
  - **语言与许可**：数据集语言选 `English` 时仅填写英文；选 `中文` 时需填写中英文版本（可使用页面翻译器）。公开数据集推荐选择 **CC BY 4.0** 许可协议。
  - **审稿期隐私保护**：未发表或审稿期间不希望公开的数据，可先保存草稿（自最后编辑起保留 6 个月，超期自动清理）或设置保护期（最长 12 个月，自“发布”之日起算，审稿超期可邮件申请延期）；在 `我的数据中心` → `我的数据` → `查看` → `私有链接` 获取**私有访问链接**或**匿名私有链接**（双盲评审用）发给编辑部。论文发表后通过“关联论文维护”修改论文状态并补填论文 DOI（不产生新版本）。
  - **文件上传**：小文件通过 HTTP 直接上传；单文件超过 4 GB 且总量小于 1 TB 时使用 FTP 上传（FileZilla 或 FlashFXP）；GitHub 上的代码支持外部导入。
  - **审核与版本**：提交后平台人工审核一般 **5 个工作日**内完成；发布后 1–2 个工作日内完成数据集 DOI / CSTR 注册（与论文 DOI 独立）。已发布数据永久保存，修改文件或元数据走“新增版本”（DOI 不变）。
- **下载存证证明**：右上角头像 → `我的数据中心` → `我的数据` → `预览` → 点击数据集封面右上角蓝色存证徽章 → 下载保存《科学数据资产存证证明》。

> **填报避坑（极易退回）**：本单位作者的机构名称**必须通过搜索统一选择标准名称“合肥物质科学研究院”**，切勿手动输入非标准名称（否则影响数据归集与年度统计）；同时**请勿将论文手稿、发表文章的文本或发表文章的成图作为数据集上传**。
{: .prompt-warning }

### 3. 录用论文缴存（PubScholar）

- **缴存平台**：[合肥物质院 PubScholar 机构知识库](https://ir.scholarin.cn/hf)（建议使用**中国科技云通行证**直接登录，也支持手机号、邮箱、微信注册登录）；详见 [PubScholar 科研人员操作说明](https://pubscholar.cn/news/0Ss48VfTf-K2Ape9qExWNQoDAhPNblEwwOMp1Cr-sxy8FzG1QrT2kyjM769BIfJM)。
- **内容与时机**：论文被正式接收后，缴存经同行评议录用的**最终审定稿**或**开放获取（OA）出版稿**。
- **操作方式**：先在右上角头像 → `我的主页` → `编辑简历` 完善个人信息；再进入论文发表缴存页面选择 **缴存成果**（手动上传 PDF 全文，最大 30 MB；附件仅支持 zip，最大 100 MB；AI 自动解析元数据；按版权与个人意愿选择「公开可见」或「非公开可见」及 CC BY 系列许可协议）或 **认领成果**（核查系统自动采集的题录、作者、期刊、年份等信息后点击「成果确认」）。

> **代为缴存提示**：如不方便本人操作，可在个人成果主页右上角「授权管理」授权他人代缴（无需对方审核即生效）或申请代管他人成果（需机构管理员审核），也可由研究单元二级管理员在后台集中提交。
{: .prompt-tip }

### 4. 获取论文唯一编号（ARP 线上核查）

1. 完成投稿前审查，获得**论文审查编号**。
2. 分别在 ScienceDB 和 PubScholar 完成论文关联数据缴存与录用论文缴存，并保存缴存凭证。
3. 登录新一代 ARP 系统 → `学术论文管理` → `已发表学术论文审查`，填报《已发表学术论文核查表》（填写审查编号、论文标题、接收时间、论文 DOI 等信息，并上传两个平台的缴存凭证）。
4. 依次经 **档案馆** → **文献情报与期刊中心** → **科研规划处** 审核确认后，生成**已发表论文唯一编号**，可在“查询”处下载论文核查表单。

### 5. 工作联系人

| 事项 | 部门 | 联系人 / 联系方式 |
|---|---|---|
| 论文审查 | 科研规划处 | 康升红 / 65357 |
| 涉密与高技术项目审查 | 高技术与质量处 | 李中阳 / 62030 |
| 关联数据缴存（ScienceDB） | 档案馆 | 汪瑶 / 61656 |
| 论文缴存（PubScholar） | 文献情报与期刊中心 | 代恩梅 / 61417（65591417，`daiem@hfcas.ac.cn`） |
| ARP 账号开通与系统支持 | 信息中心 | 潘婉苏 / 62754（学生开通发 `arp.nic@hfcas.ac.cn`） |

## 等离子体所论文投稿流程 (Deprecated)
1. [论文上传链接](http://202.127.204.44/pinboard/index.php) 给论文上传到Pinboard上
2. PPT给室秘书安排报告
3. 安排报告之后论文的approver才可以批准你的论文，进行接下来的流程。
4. [申请表两张](http://202.127.204.44/pinboard/index.php)
    1. 科技论文投稿申请表 提交至 310 罗老师
        * 工作组审核意见 投稿公示EDM负责人 
        * 专项办意见 专项办负责人 可以先去给罗老师看一下 她会告诉你应该找谁签字
        * 分管所领导意见 徐国盛  4#-227
    2. 保密审查表和文章首页一起提交至 2号楼 356 康老师
    3. 若未带纸质版文章首页可以 email 至 [康老师email](mailto:shkang@issp.ac.cn)
5. 完成上述工作就可以选择合适的期刊投稿.

目前论文投稿流程，请自行咨询师兄师姐或者室秘书。

## 可投期刊推荐

### 一区 TOP 类可投
1. Nature Machine Intelligence: 这个比较简单，目测是很容易拿下的子刊
2. Nature Physics
3. Nature Energy
4. Nature Communications
5. Communications Physics：该期刊一般是 Nature Communication 投不中的选择
6. Cell Reports Physical Science
7. Nuclear Fusion，其中有 Nuclear Fusion Letter，Letter 属于 NF 中比较重要的文章。
8. Nature Machine Intelligence
9. The Innovation (Cell Press)
10. Journal of Fusion Energy
11. Science Advance：和 NC 类似

### 二区期刊可投

1. Nuclear Materials and Energy
2. NUCLEAR ENGINEERING AND DESIGN
3. PPCF

### 纯 AI 领域
- NeurIPS, AI for Science Workshop
- ICLR，ICML，AAAI， AI for Science

### 可投水刊列表

1. IEEE Transactions on Nuclear Science
2. Fusion Engineering and Design
3. IEEE Transactions on Plasma Science