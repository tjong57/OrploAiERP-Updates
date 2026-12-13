# Orplo AI ERP · Windows x64 更新中心

[查看最新发布](https://github.com/tjong57/OrploAiERP-Updates/releases/latest) · [查看历史版本与发布说明](https://github.com/tjong57/OrploAiERP-Updates/releases)

适用于 Windows 64 位的 Orplo AI ERP。请先核对产品名称和系统平台，请勿跨产品安装。

## 下载哪个文件？

打开版本页，在 **Assets** 中按文件后缀选择。

| 文件后缀 | 用途 |
| --- | --- |
| `.zip` | Windows 更新包 |
| `.json` | 更新清单 |
| `.sig` | 数字签名 |
| `.zip.sha256` | 更新包的 SHA-256 校验值 |

请使用同一版本的更新包和校验文件。GitHub 自动生成的 **Source code** 压缩包不包含应用更新。

## 安装前检查

1. 阅读版本说明，核对适用平台与升级条件，先备份业务数据。
2. 在下载目录运行下方命令，将文件名换成实际包名。
3. 将输出的 SHA-256 与同版本校验文件逐位比对。如果不一致，请停止安装。

~~~powershell
Get-FileHash -Algorithm SHA256 .\package.zip
~~~

[返回 ORPLO 产品目录](https://github.com/tjong57/tjong57) · [查看 ORPLO ERP Linux 更新](https://github.com/tjong57/OrploERP-Updates)
