# Firecrawl Local → Multica Docs

从 GitHub 导入 `skills/firecrawl-local-docs` 目录，绑定负责资料的 Agent。执行流程和退出码见 [Skill](skills/firecrawl-local-docs/SKILL.md)。

`examples/service.html` 是模拟服务台网页。安装 PyMuPDF 后，运行 `python examples/make_pdf.py 21 examples/fixtures` 可在本机生成两份模拟 PDF：文字版 `exchange.pdf` 和包含扫描页的 `scan.pdf`。换用参数 `17` 和另一输出目录可生成旧版条款，测试知识更新。

在装有 Firecrawl Local 的环境中验证单页网页（从仓库根目录运行）。示例服务只在回环地址提供所选文件，命令结束即关闭。把原件参数替换为读者可访问的固定版本链接。

```sh
python3 examples/serve_one.py examples/service.html python3 skills/firecrawl-local-docs/scripts/extract.py '{url}' --source-id demo-service-desk --original "$original_url" --output service.md
```

首次使用运行 `python skills/firecrawl-local-docs/scripts/setup_local.py`。Agent 根据结果提供一次选择，经确认可按需配置 Word (`python-docx`)、Excel (`openpyxl`)、PowerPoint (`python-pptx`)、PDF (`PyMuPDF`)、扫描页 OCR (`rapidocr-onnxruntime`)、网页、浏览器或 MCP 的 Node 环境。宿主和隔离测试用不同的 `FIRECRAWL_DOCS_HOME`。

在装有上述三个 Office 解析库的环境运行 `python examples/make_office.py`，会在 `examples/fixtures/` 生成 `cap.docx`、`freight.xlsx` 和 `colour.pptx` 三份模拟附件。预期定位分别为 Word 表 1 第 2 行第 2 列、Excel「运费补贴」B2 和 PowerPoint 第 2 张幻灯片。旧格式 `.doc`、`.xls`、`.ppt` 需分别另存为对应的新格式。

原件和每次提取的 Markdown 应在授权范围内交付。仓库只保存工具和模拟资料。
