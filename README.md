# MD5Verifier · MD5 校验器

基于 Python 标准库 Tkinter 的图形界面工具，用于生成和校验文件 MD5，原为 OpenPrepTools 工具合集中的 0002 号工具。

## 功能特点

- **生成文件 MD5**：选择一个或多个文件，计算并显示 MD5 哈希值。
- **校验文件 MD5**：选择文件，与预先保存的 MD5 值进行比对，校验文件完整性。
- **快速模式**：可勾选“仅计算文件的前 256KB”，用于大文件的快速校验。
- **结果导出与进度显示**：支持查看进度、复制结果，历史记录会写入 JSON 文件。
- **单文件运行**：只依赖 Python 标准库，无需安装额外第三方包。

## 环境要求

- Python 3.8 及以上（Windows 官方安装包自带 Tkinter）

## 运行

```bash
python md5_verifier.py
```

`logo_2.ico` 为窗口图标，请与脚本放在同一目录。

## 许可证

[MIT](LICENSE)

---

返回 [Opivern 项目索引](https://github.com/Opivern/Index)
