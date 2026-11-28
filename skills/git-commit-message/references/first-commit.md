# 首次提交

即使尚无 `HEAD`，`git diff --cached` 也能读取已暂存的变化。用目标改动说明首次引入了什么。按默认范围拟写且暂存区为空时，说明情况并按所需语言和格式给一个通用候选，如 `初始化仓库` 或 `Initial commit`。

有具体改动且格式未定时，默认先给简洁动作句，再给 Conventional Commits 写法。类型取决于提交内容，例如仅添加文档可用 `docs:`。若模块名能帮助读者定位改动，可再给一个方括号模块前缀的候选。

例如，多模块仓库首次加入拟写提交信息的 skill，同一项改动可以这样写。

| 风格 | 示例标题 |
| --- | --- |
| 简洁动作句 | `Add a skill for drafting commit messages` |
| Conventional Commits，按实际改动选类型 | `feat(Skills): Add a skill for drafting commit messages` |
| 方括号模块前缀，使用实际模块名 | `[Skills] Add a skill for drafting commit messages` |

如果用户偏好冒号分隔的模块前缀，可用 `skills: Add a skill for drafting commit messages`。偏好 Django 的过去时写法时，可用 `Added a skill for drafting commit messages.`。首次提交若是导入已有项目，可用 `Import <项目名> <版本>`，其中版本须有依据。
