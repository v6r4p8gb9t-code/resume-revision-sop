# resume-revision-sop

草履虫级别改简历 SOP：按八个步骤把一份"不知道怎么写"或"写得像流水账"的简历，改成针对目标岗位的版本。附带一个可直接给 AI Agent 使用的 Skill。

## 适用人群

- 第一次写简历，完全不知道从哪里下手
- 写了三个小时，只憋出来三行字
- 明明做过很多事情，却觉得没什么可写
- 简历像工作流水账，突出不了个人优势
- 投了很多简历，迟迟收不到面试邀约
- 想转行或跳槽，不知道怎么调整原有简历
- 反复用 AI 改简历，越改越不满意

## 八步流程

| Step | 内容 | 产出 |
|---|---|---|
| 01 | 确定求职方向 | JD 关键词表 |
| 02 | 建立简历母稿 | 简历母稿 |
| 03 | 深挖每一段经历 | 经历深挖表 |
| 04 | 根据 JD 筛选内容 | 能力—经历映射、岗位版素材 |
| 05 | 使用 AI 优化表达 | 「工作内容 + 具体方法 + 实际成果」条目 |
| 06 | 调整内容优先级与排版 | 排版稿 |
| 07 | 投递前最终自查 | 14 项自查结果、HR 三问 |
| 08 | 投递后持续迭代 | 投递记录表 |

核心原则：按步骤依次执行，不跳步，不边写边改；先完成，再完善。完整内容见 [SOP.md](SOP.md)。

## 项目经历撰写规范

在八步之外补充了两条规则，详见 [SOP.md](SOP.md#补充项目经历撰写规范)：

- **厂商名称全程脱敏**：客户、供应商、合作厂商及其品牌一律用代称，从母稿阶段执行，投递前复查。
- **突出 AI 难以替代的核心价值**：每条项目描述至少落到判断、行动、协调、担当四类之一；工具（含 AI）写成方法，不写成成果。

## 目录结构

```
resume-revision-sop/
├── SKILL.md                        AI Agent 执行用：八步工作流、硬规则、事实核对清单
├── SOP.md                          改简历 SOP 全文 + 项目经历撰写规范
├── references/
│   ├── ai-prompt.md                AI 优化指令、执行方式、分步骤指令
│   └── notes.md                    内容构成与转写备注
├── assets/
│   ├── master-resume-template.md   简历母稿模板 + 经历深挖表
│   ├── jd-keyword-table.md         JD 关键词表
│   └── application-tracker.csv     投递记录表
├── README.md
└── LICENSE
```

## 安装

把整个目录放到 Agent 的技能目录下：

- WorkBuddy 用户级：`~/.workbuddy/skills/resume-revision-sop/`
- WorkBuddy 项目级：`<项目>/.workbuddy/skills/resume-revision-sop/`
- 其他兼容 SKILL.md 规范的 Agent：放到对应的 skills 目录即可

```bash
git clone https://github.com/v6r4p8gb9t-code/resume-revision-sop.git ~/.workbuddy/skills/resume-revision-sop
```

安装后新开会话生效。

## 使用

**只看文档**：直接按 [SOP.md](SOP.md) 从 Step 01 做起，模板在 `assets/`。

**交给 AI Agent**：

```text
/resume-revision-sop 我想投售后技术支持岗，这是 5 份 JD 和我的经历，帮我走一遍八步
```

也可以直接粘贴 `references/ai-prompt.md` 里的指令：

```text
请根据我提供的目标岗位 JD 和真实工作经历，优化我的简历表达。重点突出岗位所需能力、
个人贡献、具体工作方法及实际成果。语言简洁、专业，避免堆砌行业黑话。不得虚构数据、
拔高职责或添加未经确认的经历。如果信息不足，请向我提问，不要自行补充。
```

Skill 的硬约束：

1. 不跳步
2. 事实只来自用户，母稿里没有的数据不写
3. 信息不足先问，不替用户补全
4. 逐段处理，不一次性生成整份简历
5. 新引入的专业术语必须附解释
6. 厂商名称全程脱敏

## 说明

- SOP 主体逐条转写；项目经历撰写规范、三个模板、补充指令和 SKILL.md 为本仓库补充内容，清单见 [references/notes.md](references/notes.md)。
- 这是一种参考路径，不是唯一正确的写法，按行业和岗位习惯调整。

## License

[MIT](LICENSE)
