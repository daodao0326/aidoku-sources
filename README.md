# 漫源 · Aidoku

中文漫画源，适用于 Aidoku 0.8.3 及以上版本。仅面向成年人。

## 添加订阅

在 Aidoku 的源列表中添加以下地址，然后选择「鸟鸟韩漫」或「韩漫基地」安装。

```text
https://raw.githubusercontent.com/daodao0326/aidoku-sources/main/index.min.json
```

已订阅的用户刷新「漫源 · Aidoku」即可看到两个源。也可以下载下方安装包，在「文件」中分享给 Aidoku 打开。

| 漫画源 | 安装包 |
| --- | --- |
| 鸟鸟韩漫 | [下载 v4](https://raw.githubusercontent.com/daodao0326/aidoku-sources/main/zh.niaoniao-v4.aix) |
| 韩漫基地 | [下载 v4](https://raw.githubusercontent.com/daodao0326/aidoku-sources/main/zh.hanmanjidi-v4.aix) |

## 韩漫基地 v4

将线路检测升级为与鸟鸟韩漫一致的测速功能，可直接覆盖更新 v3。

- 「测速当前线路」显示实际生效网址的毫秒耗时，自订网址优先。
- 「测速全部线路」依次检测 hmjd8.com、hmjd9.com，显示可用数量和最快线路。
- 在「各线路测速结果」分别查看移动端和桌面端 UA 的记录。测速后可手动选择线路。
- 保留原有图源 ID、作品和章节编号、网址设置及静态设置页。

[下载韩漫基地 v4 源码](https://raw.githubusercontent.com/daodao0326/aidoku-sources/main/zh.hanmanjidi-v4-source.zip)

已通过 Wasm 编译、包校验及离线回归测试，尚未进行 Aidoku iOS 实机测试。

## 鸟鸟韩漫 v4 和韩漫基地 v3

本次更新改用静态设置，修复打开「图源设置」时出现的「解码错误」。保留原有的图源 ID、作品和章节编号，可直接覆盖更新。

- 在「默认网址」中选择内置线路。站点更换域名后，可在「自订网址」中填写完整的站点根网址，留空时恢复所选的默认网址。
- 在「网页请求」中可切换移动端 UA，并检测当前使用的线路。
- 鸟鸟韩漫还可对 9 条内置线路测速。在「各线路测速结果」中查看移动端和桌面端的记录，测速后可手动选择线路。

本仓库只提供阅读器扩展及订阅文件，不存储漫画内容。
