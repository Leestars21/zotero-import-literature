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
- 通过 Zotero Connector 导入干净的 BibTeX/RIS 记录。
- 导入后重新搜索 Zotero 记录，并分别报告已导入、已存在跳过、输入重复跳过、需要人工复核的条目。
- 对 PDF 默认只提取元数据；是否附加 PDF 文件是单独动作。

## 依赖

本 skill 依赖 `$zotero:Zotero`。它负责底层 Zotero Desktop 操作，例如：

- 检查 Zotero local API 和 Connector 是否可用；
- 列出 Zotero collections；
- 读取当前 Zotero 选中的 library/collection；
- 搜索已有 Zotero 文献；
- 通过 Zotero Connector 导入 BibTeX/RIS。

如果 `$zotero:Zotero` 没有安装或无法加载，Codex 应先判断当前用户环境是否可以安全安装或配置该依赖。涉及新的全局配置变更时，应先征得用户许可；如果依赖无法提供，则不应继续执行 Zotero 写入操作。

## 安装方式

### 方式一：让 Codex 安装

你可以在 Codex 中对它说：

```text
请从 https://github.com/Leestars21/zotero-import-literature 安装 zotero-import-literature skill 到我的 Codex skills 目录，并验证它可用。
```

Codex 应执行的动作是：

1. 打开或克隆 [Leestars21/zotero-import-literature](https://github.com/Leestars21/zotero-import-literature)。
2. 复制仓库中的 `zotero-import-literature/` 文件夹到 Codex skills 目录。
3. 运行 `skill-creator` 的 `quick_validate.py` 校验 skill。
4. 如新对话中未立即显示该 skill，提示用户重开 Codex 对话或刷新会话。

### 方式二：手动安装

打开项目主页 [Leestars21/zotero-import-literature](https://github.com/Leestars21/zotero-import-literature)，下载或克隆仓库，然后将仓库里的 `zotero-import-literature/` 目录复制到你的 Codex skills 目录。

Windows PowerShell 示例：

```powershell
Copy-Item -Recurse .\zotero-import-literature "$env:USERPROFILE\.codex\skills\zotero-import-literature"
```

然后验证：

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
Use $zotero-import-literature to import these DOIs into my "Graph ML" Zotero collection:
10.1145/nnnnnnn.nnnnnnn
10.1109/example.2024.123456
```

```text
Use $zotero-import-literature to import these paper titles into the currently selected Zotero collection. Deduplicate first and show anything that needs review.
```

```text
Use $zotero-import-literature to extract metadata from these PDFs and import only clean records into my "Survey Papers" Zotero collection. Do not attach PDFs unless I explicitly approve it.
```

更多示例见：

- `examples/sample-requests.md`
- `examples/sample-requests.en.md`
- `examples/import-manifest.example.tsv`

## 重要注意事项

Zotero Connector 会导入到 Zotero 当前选中的 library 或 collection。它不是通过命令行传入 collection name 来指定目标位置。

因此，在任何 connector 导入前，Codex 都应使用 `$zotero:Zotero` 提供的 selected-target 检查，并确认当前 Zotero 目标与用户批准的目标一致。除非用户明确选择根 library，否则不要导入到根 library。

`key-audit` 不是普通 connector 导入的强制步骤。只有当已安装的 helper 提供该命令，并且任务涉及低层 Zotero 维护或修复时，才把它作为额外诊断。

PDF 默认作为元数据来源。应优先使用本地可用工具，例如 `pypdf`、`pymupdf`、`pdfinfo` 或 Zotero indexed full text，提取 XMP、首页文本、可见 DOI 和标题。不要只根据文件名猜测书目信息。

## 反馈

如果你在安装、导入、去重、PDF 元数据识别、Zotero collection 选择或 `$zotero:Zotero` 依赖方面遇到问题，欢迎向作者反馈建议或提交 issue/PR。反馈时建议附上：

- 你的操作系统和 Codex 使用方式；
- Zotero Desktop 是否已打开；
- 是否已安装 `$zotero:Zotero`；
- 触发问题的输入类型，例如 DOI、标题、BibTeX/RIS 或 PDF；
- 错误信息或 Codex 的阻塞说明。

请不要在 issue 中粘贴私有文献库、Zotero 数据库、API key、完整 PDF 或其他敏感资料。

## License

MIT License. See `LICENSE`.
