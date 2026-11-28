---
name: skill-authoring
description: 创建或优化 Agent Skill，明确触发条件、编写执行指令并组织所需资源。
---

# 创建与优化 Agent Skills

先确定目标 skill 要接住哪类请求，以及用户拿到什么才算完成。用这两个判断决定哪些指令值得留下。

- **创建新 skill** 时，按[新建指南](references/create.md)把工作流写成可用的技能目录。
- **优化已有 skill** 时，按[修订指南](references/revise.md)定位影响使用的问题，直接修改目标文件。若用户只要求评审，交付发现和建议即可。

## 验证与交付

核对 `SKILL.md` 的 `name` 与目录名是否一致、`description` 是否符合实际用途、相对链接能否打开。修改触发条件时，单看描述，判断一条应当使用它的请求和一条措辞相近、意图不同的请求会如何匹配。修改执行方式时，用代表性输入走一遍受影响的路径，检查交付物和停止位置。修订时也覆盖一项应保留的行为。

在授权范围内修复验证中发现的问题，复查受影响的部分。交付技能路径，简述验证过的行为和仍待确认的事项。

设计依据见 [OpenAI《Rethinking skills and prompts for GPT-6 Astra》](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra)。
