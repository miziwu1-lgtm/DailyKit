# DailyKit · 日常工具箱

Windows 本地小工具，可批量拆分 PDF、制作 XLSX 模板。下载后双击运行，无需安装。

**[下载完整工具箱](https://github.com/miziwu1-lgtm/DailyKit/releases/latest/download/DailyKit.exe)**　·　[查看更新说明和全部文件](https://github.com/miziwu1-lgtm/DailyKit/releases/latest)

| 下载 | 包含功能 |
| --- | --- |
| [日常工具箱](https://github.com/miziwu1-lgtm/DailyKit/releases/latest/download/DailyKit.exe) | 同时使用以下两个工具，支持添加本机程序快捷入口 |
| [PDF 拆图](https://github.com/miziwu1-lgtm/DailyKit/releases/latest/download/DailyKit-PDF.exe) | 按页输出 JPG 或 PNG，支持批量转换、拆分历史和分组复制 |
| [XLSX 模板制作](https://github.com/miziwu1-lgtm/DailyKit/releases/latest/download/DailyKit-XLSX.exe) | 内置排班、暖场舞和 Demo 登记表，支持导入工作簿并设置填写规则 |

适用于 64 位 Windows 10 / 11，需 .NET Framework 4.8。只需下载所需的 EXE。仓库用于发布程序和说明，GitHub 自动生成的 Source code 压缩包仅含仓库文档。

## 快速使用

- **PDF 拆图**　拖入 PDF，选择图片格式、清晰度和保存目录。图片按文档名称分文件夹保存。重复拆分时可以保留旧内容。微信辅助勾选依赖客户端布局，请先核对勾选结果，再手动转发。
- **制作表格**　先选择表名，点击「制作模板」，按该模板的要求填写并导出。使用「导入模板」可打开普通 .xlsx 文件，原有内容默认固定。选中单元格或区域，添加文字、数字、名单、日期或连续编号等规则。保存后可反复使用。公式区域受保护，模板需预留足够的行。
- **分享下载地址**　在「检查更新」中点「复制 GitHub 地址」，即可分享[发布页](https://github.com/miziwu1-lgtm/DailyKit/releases)链接。即使暂时无法获取版本信息也能复制。从 v2.13.0 起，首页移除了程序导出功能，独立工具仍可从发布页下载。
- **更新程序**　保存工作后点「更新并重启」。工具箱会核对更新签名、SHA-256、程序类型和版本，直接替换正在运行的 EXE 并重启，保留文件名和位置。点「稍后再说」可继续工作。请将 EXE 放在可写目录，验证失败时保留原程序，启动失败时尝试恢复旧版。

从 v2.8.0 升级到后续版本时，正常情况下只需点一次「更新并重启」。从更早版本升级到 v2.8.0 时，旧程序仍可能要求确认「运行」。手动打开下载的文件或电脑有额外安全策略时也可能出现 Windows 提示。

使用 v2.5.x 时，请通过原有「检查更新」下载并手动打开一次新版，之后即可使用自动更新。

## 下载加速

工具箱、PDF 和 XLSX 会优先检查 GitHub 接口和官方发布页。检查结果会在本机缓存 15 分钟，窗口会标明缓存时间。点「重新检查」可跳过缓存。所有线路都不可用时，24 小时内的旧记录仅供参考。

遇到接口限流时，程序会记住等待时间。启动检查会在后台等待，手动检查窗口会显示下次重试时间。保持相应窗口打开即可自动重试，最多两次。关闭检查窗口可停止该窗口的重试，重新打开也会遵守剩余等待时间。

从 v2.15.0 起，两条官方线路都不可用时，程序会从 gh-proxy.com、ghproxy.net 和 gh-proxy.org 获取签名清单，从响应中选择通过 DailyKit 发布签名验证的最高版本。镜像可能延迟同步。下载失败或过慢时会自动切换线路，安装前会再次核验签名、程序大小、SHA-256、程序类型和版本。

镜像默认开启。可在「检查更新」中取消勾选「GitHub 连接不畅时，允许通过镜像检查和下载更新」，本机三个程序共用这一设置。若旧版完全无法访问 GitHub，首次请从可信渠道手动获取对应的 v2.15.0 或更高版本。

## 文件与隐私

PDF 和表格在本机处理。检查更新和下载时会访问 GitHub，开启镜像时也可能访问上述第三方服务。使用镜像时，第三方服务可见请求 IP 和公开文件地址。程序不会向镜像发送登录凭据、文档、模板或本机使用记录。导入的工作簿会保留本机副本，清空单元格不能保证清除隐藏页或历史数据。请仅使用可信文件。

DailyKit 更新签名用于应用内校验。EXE 尚无 Windows Authenticode 代码签名。请核对下载来源，可在 PowerShell 中运行 `Get-FileHash .\DailyKit.exe -Algorithm SHA256`，与同一版本的 [SHA256SUMS.txt](https://github.com/miziwu1-lgtm/DailyKit/releases/latest/download/SHA256SUMS.txt) 对照。
