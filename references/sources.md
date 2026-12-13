# 来源记录

核对日期为 2026-12-13。下列名称按实际入口的 frontmatter 记录。所有源文件及许可链接均固定到本次核对的提交。多个项目名为 design-review，此次选取含运行中页面截图协议的实现。

| 实际名称 | 正文与许可 | 采用的方法及边界 |
| --- | --- | --- |
| design-review | [源文件](https://github.com/julianoczkowski/designer-skills/blob/c259656c76d9758d7ead46b0d2f125cbe84f8665/design-review/SKILL.md) · [Apache-2.0](https://github.com/julianoczkowski/designer-skills/blob/c259656c76d9758d7ead46b0d2f125cbe84f8665/LICENSE) | 桌面和手机分别截图，把问题定位到画面及组件，并按影响排序。此处用同一任务的断点和状态选择取证位置。 |
| ui-ux-pro-max | [源文件](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/a1f412b4217817b7a6425351b3e8611aa1c4489e/.claude/skills/ui-ux-pro-max/SKILL.md) · [MIT](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/a1f412b4217817b7a6425351b3e8611aa1c4489e/LICENSE) | 逐个检查可观察的可用性结果，包含焦点是否被覆盖、表单标签及真实背景对比。触控体验与网页标准的数值分开判断。另读 [规则表](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/a1f412b4217817b7a6425351b3e8611aa1c4489e/src/ui-ux-pro-max/templates/base/quick-reference.md)。 |
| frontend-design | [源文件](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/frontend-design/SKILL.md) · [Apache-2.0](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/frontend-design/LICENSE.txt) | 从产品内容出发选择字族、字号层级和强调色，用对齐与分组表达结构，再回到实际页面核验。 |
| reference-design-contract | [源文件](https://github.com/nexu-io/open-design/blob/b7b1fc18b5e15c70f8fc50b183a04c4325bcea8b/skills/reference-design-contract/SKILL.md) · [Apache-2.0](https://github.com/nexu-io/open-design/blob/b7b1fc18b5e15c70f8fc50b183a04c4325bcea8b/LICENSE) | 注明直接观察与推断，把参考中值得迁移的关系写成组件约束和验收条件。另读同目录的 [检查表](https://github.com/nexu-io/open-design/blob/b7b1fc18b5e15c70f8fc50b183a04c4325bcea8b/skills/reference-design-contract/references/checklist.md)。 |
| design-taste-frontend（Taste Skill） | [源文件](https://github.com/Leonxlnx/taste-skill/blob/952435f63acece7d2fcb4b4d3c1786c1c43603e0/skills/taste-skill/SKILL.md) · [MIT](https://github.com/Leonxlnx/taste-skill/blob/952435f63acece7d2fcb4b4d3c1786c1c43603e0/LICENSE) | 借鉴共同边线、区段主次与浏览器内复查。将节奏用于现有任务分组，保留数据密集页面需要的信息密度。 |
| emil-design-eng | [源文件](https://github.com/emilkowalski/skills/blob/8191efe18fc813cc77854c0b7dc10960d18130fa/skills/emil-design-eng/SKILL.md) · [MIT](https://github.com/emilkowalski/skills/blob/8191efe18fc813cc77854c0b7dc10960d18130fa/LICENSE) | 按交互频率决定时长，按压及时回应，浮层从合理的位置进入，只过渡指定属性并支持减少动效。焦点循环及关闭回归另核对 WAI-ARIA APG。 |

本机 `~/.codex/skills/frontend-design/` 中的正文与许可分别和所链接的 Anthropic 版本逐字节一致，SKILL.md 的 SHA-256 为 `d91970639e9f5c37682ac7ab60094d35f1c7c1f38d731bd56396563aee10c1d3`。表内许可对应所读源文件或其仓库根许可。此 Skill 以中文重述方法，工作流不调用上述项目的脚本、钩子或服务。

磨砂玻璃的适用面、稳定阅读底色、原项目改造范围和同场景复查来自本次任务要求。示例颜色、间距和材质数值供试调，不代表 Apple 官方参数。网页对比与命中区例外可查 [WCAG 1.4.3](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) 与 [WCAG 2.5.8](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html)。模态框焦点行为见 [WAI-ARIA APG](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/)。
