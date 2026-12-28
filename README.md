# DailyKit · 日常工具箱

Windows 本地小工具，可批量拆分 PDF、制作 XLSX 模板。下载后双击运行，无需安装。

**[下载完整工具箱](https://github.com/miziwu1-lgtm/DailyKit/releases/latest/download/DailyKit.exe)**　·　[查看更新说明和全部文件](https://github.com/miziwu1-lgtm/DailyKit/releases/latest)

| 下载 | 包含功能 |
| --- | --- |
| [日常工具箱](https://github.com/miziwu1-lgtm/DailyKit/releases/latest/download/DailyKit.exe) | 同时使用以下两个工具，支持添加本机程序和导出独立工具 |
| [PDF 拆图](https://github.com/miziwu1-lgtm/DailyKit/releases/latest/download/DailyKit-PDF.exe) | 按页输出 JPG 或 PNG，支持批量转换、拆分历史和分组复制 |
| [XLSX 模板制作](https://github.com/miziwu1-lgtm/DailyKit/releases/latest/download/DailyKit-XLSX.exe) | 内置排班、暖场舞和 Demo 登记表，支持导入工作簿并设置填写规则 |

适用于 64 位 Windows 10 / 11，需 .NET Framework 4.8。只需下载所需的 EXE。仓库用于发布程序和说明，GitHub 自动生成的 Source code 压缩包仅含仓库文档。

## 快速使用

- **PDF 拆图**　拖入 PDF，选择图片格式、清晰度和保存目录。图片按文档名称分文件夹保存。重复拆分时可以保留旧内容。微信辅助勾选依赖客户端布局，请先核对勾选结果，再手动转发。
- **制作表格**　先选择表名，点击「制作模板」，按该模板的要求填写并导出。使用「导入模板」可打开普通 .xlsx 文件，原有内容默认固定。选中单元格或区域，添加文字、数字、名单、日期或连续编号等规则。保存后可反复使用。公式区域受保护，模板需预留足够的行。
- **检查更新**　在工具箱首页或独立工具右上角点「检查更新」。选择下载位置后，程序会校验文件大小和 SHA-256。确认下载完成后关闭旧程序，再手动运行新版。同一 Windows 账号下的分享版可沿用原有设置。

## 文件与隐私

PDF 和表格在本机处理。检查更新时会访问此仓库的 GitHub Releases，下载文件时会访问 GitHub 的下载服务。更新功能不会上传文档、模板或使用记录。导入的工作簿会保留本机副本，清空单元格不能保证清除隐藏页或历史数据。请仅使用可信文件。

程序未做代码签名。请核对下载来源，可在 PowerShell 中运行 `Get-FileHash .\DailyKit.exe -Algorithm SHA256`，与同一版本的 [SHA256SUMS.txt](https://github.com/miziwu1-lgtm/DailyKit/releases/latest/download/SHA256SUMS.txt) 对照。
