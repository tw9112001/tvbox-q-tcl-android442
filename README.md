# TVBox Q · TCL Android 4.4.2 专用影视源

本仓库为 **TCL 电视 Android 4.4.2 + TVBox Q Java 32位版** 单独建立，不与其他项目混用。

## 电视配置地址

```text
https://raw.githubusercontent.com/tw9112001/tvbox-q-tcl-android442/main/tvbox.json
```

在 TVBox Q 的 **点播配置/配置地址** 中粘贴上述完整链接，确认后返回首页，让软件加载配置。若手机扫码推送导致直播字段同步为相同网址，属于 TVBox Q 的配置行为，无需单独填写直播源。

## 内容与兼容性

- 10 个普通苹果CMS `type: 1` 点播源；不含外部 JAR、JS 爬虫。
- `spider` 为空，`parses` 为空，配置为普通 JSON。
- 附 1 条 IPv6 直播地址作为可选备用；IPv6 支持因网络而异。
- 源站与视频播放的可用性取决于 TCL 实机网络、TLS、编码、源站限制等；未在该电视上逐一验证。
- 如播放失败，请优先反馈具体影视源名称，以及失败发生在列表、详情还是播放阶段。

## 筛选依据（2026-12-25）

- [maccms-source-checker 播放抽查报告](https://github.com/WDXwang/maccms-source-checker/blob/main/output/report.md)
- [tvbox-config 独立推荐名单](https://github.com/hebijunge/tvbox-config/blob/main/README.md)

第三方服务器上通过播放抽查不等于电视端一定可用。仅访问有合法观看权限的内容。
