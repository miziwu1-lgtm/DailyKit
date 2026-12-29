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
- **更新程序**　从 v2.6.0 起，启动后在后台检查正式版。发现新版时点「更新并重启」，程序会下载、检查 SHA-256 和版本、按当前程序的实际路径替换原文件并打开新版，无需选择目录。点「稍后再说」可继续工作，之后从右上角手动检查。请将 EXE 放在可写目录。Windows 可能要求确认运行。若取消或新版未能正常打开，程序会尝试恢复旧版。从 v2.6.1 起，更新提示会显示原文件的路径。从 v2.7.1 起，更新窗口不再提供另存入口。已是最新版时不会显示下载按钮。文件只读或目录不可写时，保留原文件，请检查权限后重试。

使用 v2.5.x 时，请通过原有「检查更新」下载并手动打开一次新版，之后即可使用自动更新。

## 下载加速

从 v2.7.0 起，下载会优先使用 GitHub 官方线路。连接失败或 2.5 秒后仍未完成时，程序会尝试备用线路，采用最先通过校验的文件。镜像仅用于公开的安装文件，版本号和 SHA-256 始终从 GitHub 获取。可在每次下载前取消勾选「官方线路慢时允许镜像加速」，仅使用 GitHub。更新旧版到 v2.7.0 时，仍由旧版下载。

## 文件与隐私

PDF 和表格在本机处理。启动检查和手动检查时会访问此仓库的 GitHub Releases，下载文件时会访问 GitHub 的下载服务。启用镜像加速且触发备用线路时，第三方镜像 gh-proxy.com 可见请求 IP 和公开文件地址。更新功能不会上传文档、模板或使用记录。导入的工作簿会保留本机副本，清空单元格不能保证清除隐藏页或历史数据。请仅使用可信文件。

程序未做代码签名。请核对下载来源，可在 PowerShell 中运行 `Get-FileHash .\DailyKit.exe -Algorithm SHA256`，与同一版本的 [SHA256SUMS.txt](https://github.com/miziwu1-lgtm/DailyKit/releases/latest/download/SHA256SUMS.txt) 对照。
