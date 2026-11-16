# Zotero Import Literature

中文 | [English](README.en.md)

这是一个用于 Zotero 文献导入的 Codex skill。它不会直接替代 Zotero，而是让 Codex 在导入前完成元数据检查、去重、目标分类确认，并在导入后复查结果，降低重复导入、导入到错误分类、PDF 元数据误判等问题。

项目主页：[Leestars21/zotero-import-literature](https://github.com/Leestars21/zotero-import-literature)

Skill 本体位于 `zotero-import-literature/` 目录。

## 功能

- 将用户输入拆分为论文标题、DOI、URL、BibTeX/RIS 片段和 PDF 路径。
- 导入前检查书目信息，优先使用 DOI 做元数据核验。
- 在当前导入批次内去重，并与 Zotero 已有馆藏去重。
- 写入前要求明确目标 Zotero collection，或明确批准使用当前选中的 Zotero 位置。
- 根据可用能力，通过 Zotero MCP 或 Zotero Connector 导入已核验的记录。
- 导入后重新搜索 Zotero 记录，并分别报告已导入、已存在跳过、输入重复跳过、需要人工复核的条目。
- 对 PDF 默认只提取元数据；是否附加 PDF 文件是单独动作。

## 依赖

本 skill 需要可用的 Zotero 集成。它可以使用支持相应操作的 Zotero MCP（例如 llm-for-zotero），也可以使用 `$zotero:Zotero` 及 Zotero Connector。不同工具支持的导入格式、目标分类和附件行为可能不同，使用前需要确认实际能力。

如果没有可用的导入工具，Codex 仍可整理待导入文献并说明缺少的能力；只支持读取的连接不能完成导入。

## 安装方式

### 方式一：让 Codex 安装

你可以在 Codex 中对它说：

```text
请从 https://github.com/Leestars21/zotero-import-literature 安装 zotero-import-literature skill 到我的 Codex skills 目录，并验证它可用。
```

Codex 通常会帮你完成：

1. 打开或克隆 [Leestars21/zotero-import-literature](https://github.com/Leestars21/zotero-import-literature)。
2. 复制仓库中的 `zotero-import-literature/` 文件夹到 Codex skills 目录。
3. 校验 skill 是否可用。
4. 如新对话中未立即显示该 skill，提示用户重开 Codex 对话或刷新会话。

### 方式二：手动安装

打开项目主页 [Leestars21/zotero-import-literature](https://github.com/Leestars21/zotero-import-literature)，下载或克隆仓库，然后将仓库里的 `zotero-import-literature/` 目录复制到你的 Codex skills 目录。

Windows PowerShell 示例：

```powershell
Copy-Item -Recurse .\zotero-import-literature "$env:USERPROFILE\.codex\skills\zotero-import-literature"
```

可选：如果你已经安装了 Codex 的 `skill-creator` 工具，可以用下面的命令做一次高级验证：

```powershell
conda run -n envpymc5 python "$env:USERPROFILE\.codex\skills\.system\skill-creator\scripts\quick_validate.py" "$env:USERPROFILE\.codex\skills\zotero-import-literature"
```

期望输出：

```text
Skill is valid!
```

如果安装后当前对话看不到该 skill，请新开一个 Codex 对话或刷新会话。

## 使用示例

```text
使用 $zotero-import-literature 把这些 DOI 导入到我的 Zotero「Graph ML」分类中：
10.1145/nnnnnnn.nnnnnnn
10.1109/example.2024.123456
```

```text
使用 $zotero-import-literature 把这些论文题目导入到 Zotero 当前选中的分类中。请先去重，并列出需要人工复核的条目。
```

```text
使用 $zotero-import-literature 从这些 PDF 中提取元数据，只把干净记录导入到我的 Zotero「Survey Papers」分类中。除非我明确批准，否则不要附加 PDF 文件。
```

更多示例见：

- `examples/sample-requests.md`
- `examples/sample-requests.en.md`
- `examples/import-manifest.example.tsv`

## 重要注意事项

Zotero Connector 会导入到 Zotero 当前选中的 library 或 collection。开始导入前，请确认 Zotero 里当前选中的分类就是你想导入的位置。

如果你在提示词里指定了分类名，Codex 会核对当前 Zotero 选中位置是否匹配。除非你明确选择根 library，否则不建议导入到根 library。

普通文献导入不需要做底层数据库检查。只有在你要求修复 Zotero 存储、附件或数据库同步问题时，Codex 才会进入低层维护流程。

PDF 默认作为元数据来源。应优先使用本地可用工具，例如 `pypdf`、`pymupdf`、`pdfinfo` 或 Zotero indexed full text，提取 XMP、首页文本、可见 DOI 和标题。不要只根据文件名猜测书目信息。

## 反馈

如果你在安装、导入、去重、PDF 元数据识别、Zotero collection 选择或 `$zotero:Zotero` 依赖方面遇到问题，欢迎向作者反馈建议或提交 issue/PR。反馈时建议附上：

- 你的操作系统和 Codex 使用方式；
- Zotero Desktop 是否已打开；
- 是否已安装 `$zotero:Zotero`；
- 触发问题的输入类型，例如 DOI、标题、BibTeX/RIS 或 PDF；
- 错误信息或 Codex 给出的失败原因。

请不要在 issue 中粘贴私有文献库、Zotero 数据库、API key、完整 PDF 或其他敏感资料。

## License

MIT License. See `LICENSE`.
