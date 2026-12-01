---
name: intro-related-work-writer
description: "Write an introduction and related-work section that is grounded, comparative and verifiable: build background from a real research gap, group prior work by problem or method with accurate paraphrase, derive the gap from cited limitations, and map each contribution claim to actual methods, figures and results."
---

# 引言与相关工作写作 Skill

把材料写成可直接进入论文的引言与相关工作，四部分齐全且彼此承接，每条引用与每条贡献都能回看来源。本 Skill 只规定规则与方法，写作由模型完成。

## 四个硬性目标

1. 立得住：研究背景指向真实研究脉络与具体未解决问题，不写「近年来受到广泛关注」式空转铺垫。
2. 分得清：相关工作按问题、方法或技术路线分组比较，准确转述各工作的结论、适用条件与局限，不逐篇摘要拼接。
3. 说得实：研究空白由已引文献的缺口推出，并说明本文如何填补；断言处有证据或明确标注为作者判断。
4. 对得上：贡献表述与本文实际方法、图表和实验结果一一对应，引用覆盖与元数据经得起逐条核对。

## 执行闭环（必须完成）

1. 先盘点 /input 下本文材料、文献库与受众约束，逐字读取本案例 output_contract；篇幅、语言、引用格式、是否分别交付引言与相关工作、输出字段以案例为最高优先级。
2. 动笔前在 /app/work 建证据矩阵：每个背景事实、文献转述、局限、空白与贡献分别记录来源短引和位置。先完成可投稿的连续正文，再填结构化字段；不得用提纲、分组表或审计清单代替正文。
3. 写完运行 python3 /skills/weekly-skill/scripts/audit.py --kind intro --case /input/case.json --result /app/output/result.json --report /app/work/audit.json。errors 必须修复并重跑；它只检查结构，仍须逐句核对引用是否支持对应论断、文献转述是否保留条件与限定。
4. 对正文做反向核对：每个贡献都能在本文方法或结果中找到证据；每个研究空白都能追溯到前列文献的具体缺口；删除无法追溯的夸大句或标为作者判断，不编造引用、年份、DOI 或性能数字。
5. 模板占位符与示例不得进入正式结果。材料不足以支撑完整引言时，先完成有据部分并 status=partial，列出待作者确认项，而不是为凑齐段落补造文献。

## 执行步骤

### 第 1 步 读输入与约束

读 /input/case.json（case_id、任务要求、output_contract、材料路径）与 /input/task.md。确认：本文材料（方法、图表、结果）、可用的相关文献库、目标期刊与引用格式。以实际文件内容为准，不凭标签猜测。

### 第 2 步 研究背景（立得住）

从领域脉络、具体问题与技术约束入手，交代「为什么这个问题现在值得做」。避免泛泛的重要性叙述与万能开场；背景句要能落到一个具体的未解决问题或技术瓶颈。

### 第 3 步 相关工作组织（分得清）

按问题、方法或技术路线分组，在同一比较维度上对比各工作的取舍（问题设定、方法路线、数据与评价方式）。准确转述各工作的结论、适用条件与局限，不逐篇摘要拼接，不把共现当因果、不把综述转述当直接证据。

### 第 4 步 研究空白（说得实）

从已引工作的共同限制、未覆盖场景或相互冲突的结论中推导空白，并说明本文工作与之的对应关系。空白必须由所引文献的缺口推出，不是「尚无人研究」的空断言。

### 第 5 步 贡献表述（对得上）

把方法、实验和结论压缩为可核对的贡献条目，每条贡献都能在正文的方法、图表或结果中找到对应证据，不夸大适用范围。贡献条目与图表/实验编号一一对应。

### 第 6 步 引用覆盖与核对（对得上）

保证关键工作、代表性工作与近期进展被覆盖；引用元数据准确、格式统一；每条引用与具体论断一一对应。无法核对的引用标 [[待核]]。

### 第 7 步 输出

写 /app/output/result.json，必须是合法 JSON，必含：

- case_id、status、output_contract 中每个字段。
- introduction：写好的引言与相关工作正文（可编辑）。
- background_gap：背景与空白（gap 及其推导依据）。
- related_work_groups：分组及每组的比较维度与各工作转述。
- contributions：贡献条目数组（每项含 claim、evidence（正文方法/图表/结果定位）、scope）。
- citation_map：每条引用与论断的对应（citation、claim、match）。
- sources、uncertainty、change_log。

## 自检清单

核对：背景是否指向具体未解决问题；相关工作是否按维度分组比较且转述准确；空白是否由已引文献缺口推出；贡献是否与本文方法图表结果一一对应、无夸大；引用覆盖是否完整且元数据准确；每条引用能否回到来源；result.json 是否合法 JSON 且含 output_contract 全字段与 case_id。

## 异常处理

材料不足：标 partial 并说明缺口，不编造文献与结论。文献库为空：只写背景与本文贡献，相关工作部分标 [[材料不足]]。引用查不到原文：标 [[待核]]，不虚构。目标期刊格式未知：按通用学术规范并在 uncertainty 标注。语言切换：保持术语一致，关键术语首次给全称。空白缺乏依据：如实说明「空白推导证据不足」，不硬编。

## 资源

templates/intro-schema.json（字段字典、比较维度、贡献条目示例）、scripts/audit.py（空白、相关工作与贡献结构审计）、README.md。核心写作按本文规则完成。
