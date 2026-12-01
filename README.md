# 引言与相关工作写作 Skill（intro-related-work-writer）

把材料写成可进入论文的引言与相关工作，四部分齐全且彼此承接。重点解决四个难点：

| 难点 | 机制 |
|-|-|
| 立得住 | 背景落到具体未解决问题，不写泛泛的重要性铺垫 |
| 分得清 | 按问题/方法/路线分组，同维度比较转述各工作结论与局限 |
| 说得实 | 空白由已引文献缺口推出，并说明本文如何填补 |
| 对得上 | 贡献条目逐一映射本文方法/图表/结果，引用与论断一一对应 |

## 目录

```
SKILL.md                    Skill 本体（规则、工作流、异常处理）
templates/intro-schema.json 比较维度、贡献条目示例、字段字典
README.md                   本文档
```

## 使用流程

1. 读 /input/case.json、/input/task.md、本文材料与相关文献库。
2. 研究背景（落到具体未解决问题）。
3. 相关工作分组比较（问题设定/方法路线/数据评价）。
4. 研究空白推导（由文献缺口推出）。
5. 贡献表述（每条映射正文证据）。
6. 引用覆盖核对。
7. 写 /app/output/result.json（introduction + background_gap + related_work_groups + contributions + citation_map）。

## 结果自检

写完运行 `python3 /skills/weekly-skill/scripts/audit.py --kind intro --case /input/case.json --result /app/output/result.json --report /app/work/audit.json`。修复全部 errors 后重跑；再逐句核对引用、空白推导与贡献证据。

## 限制

- 材料不足标 partial，不编造文献与结论；引用查不到原文标 [[待核]]。
- 空白缺乏依据时如实说明，不硬编。
- 正式案例与白板由平台提供，本仓库不预置任何正式案例答案。
