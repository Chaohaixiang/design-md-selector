# Design MD Selector

一个 Codex skill：在制作 HTML、React 或 Figma 界面前，从 [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) 中筛选设计参考，解释各方向的适用场景与取舍，再由用户确认。

## 包含内容

- `SKILL.md`：触发条件、筛选流程和确认规则。
- `scripts/select_design_md.py`：按产品领域、视觉风格和关键词对设计参考排序。
- `references/design-md-map.md`：设计参考分类速查表。
- `agents/openai.yaml`：Codex 界面显示信息。

## 安装

将本仓库克隆到 Codex 的 skills 目录，文件夹名称保留为 `design-md-selector`：

```powershell
git clone https://github.com/Chaohaixiang/design-md-selector.git "$env:USERPROFILE\.codex\skills\design-md-selector"
```

如果该目录已经存在，请先备份或使用其他目标位置，避免覆盖现有版本。私有仓库需要有访问权限的 GitHub 账号。

## 设计参考库

本仓库只包含 skill，不包含上游设计参考库。请单独克隆：

```powershell
git clone https://github.com/VoltAgent/awesome-design-md.git "D:\AI workdata\awesome-design-md"
```

`SKILL.md` 保留了原版默认路径 `D:\AI workdata\awesome-design-md`。如果使用其他位置，请调整该文件中的路径；命令行脚本通过 `--repo` 指定位置。

## 使用

在 Codex 中输入：

```text
使用 $design-md-selector，为一个简洁的 SaaS 管理后台推荐设计参考。
```

也可以直接运行筛选脚本，需要 Python 3.9 或更高版本，无第三方依赖。脚本按英文关键词匹配；中文需求可先提炼为英文关键词：

```powershell
python scripts/select_design_md.py --repo "D:\AI workdata\awesome-design-md" --query "minimal saas dashboard" --limit 8
```

添加 `--format json` 可输出 JSON。选定的参考用于指导色彩、排版、间距和组件语言，使用时应适配实际产品，避免复制品牌标识或受保护文案。
