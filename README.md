<div align="center">
  <img src="assets/images/app_icon.png" width="96" alt="元知 · Origo X">
  <h1>元知 · Origo X</h1>
  <p>跨平台现代电子书阅读与 AI 知识空间</p>
  <p>支持 iOS · Android · macOS · Windows · Linux</p>

  <p>
    <strong>简体中文</strong> ·
    <a href="README.en.md">English</a>
  </p>

  <p>
    <a href="https://origox.site/"><strong>官方网站</strong></a> ·
    <a href="https://github.com/miloquinn/origo-x/releases/latest"><strong>下载最新版</strong></a> ·
    <a href="https://github.com/miloquinn/origo-source-protocol"><strong>ORSP 书源协议</strong></a> ·
    <a href="LICENSE"><strong>AGPL-3.0 许可</strong></a>
  </p>
</div>

---

## 官方下载

> 本仓库主页聚焦于 **元知 · Origo X** 官方跨平台发行版与问题反馈；当前跟踪源码树保留可独立构建的本地阅读核心（详见下方说明）。

| 平台 / 渠道 | 说明 | 入口 |
| --- | --- | --- |
| **官网下载中心** | 各平台最新直装包、更新日志与使用文档 | [origox.site/download](https://origox.site/download) |
| **iOS / macOS (App Store)** | 苹果官方商店正式版，支持多端同步与原生订阅 | [App Store](https://apps.apple.com/us/app/id6756944051) |
| **iOS 公测版 (TestFlight)** | 抢先体验新功能与稳定性更新 | [加入 TestFlight](https://testflight.apple.com/join/zxGMgZ5X) |
| **Android (Google Play)** | Google Play 官方商店发行版 | [Google Play](https://play.google.com/store/apps/details?id=com.niki.xxread) |
| **GitHub Releases** | Android APK · Windows 安装包 · macOS DMG · Linux · 未签名 IPA | [Releases](https://github.com/miloquinn/origo-x/releases/latest) |

---

## 界面预览

<table>
  <tr>
    <td width="25%" align="center"><img src="docs/showcase/zh/phone-home.webp" alt="首页与阅读节奏" /></td>
    <td width="25%" align="center"><img src="docs/showcase/zh/phone-reading.webp" alt="日间与夜间原生排版" /></td>
    <td width="25%" align="center"><img src="docs/showcase/zh/phone-personalize.webp" alt="阅读主题与排版定制" /></td>
    <td width="25%" align="center"><img src="docs/showcase/zh/phone-aloud.webp" alt="沉浸听书体验" /></td>
  </tr>
  <tr>
    <td align="center"><sub>首页与阅读节奏</sub></td>
    <td align="center"><sub>日夜原生分页排版</sub></td>
    <td align="center"><sub>主题与版式微调</sub></td>
    <td align="center"><sub>沉浸式朗读播放器</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/showcase/zh/tablet-themes.webp" alt="平板多主题双页阅读" /></td>
    <td width="50%" align="center"><img src="docs/showcase/tablet-reading.webp" alt="平板双页正文排版" /></td>
  </tr>
  <tr>
    <td align="center"><sub>平板浅色 / 深色主题与细粒度设置</sub></td>
    <td align="center"><sub>大屏双页沉浸排版</sub></td>
  </tr>
</table>

<p align="center">
  <img src="docs/showcase/desktop-reading.webp" width="88%" alt="桌面端双页阅读" />
</p>

---

## 核心特性

- **无 WebView 原生排版引擎**：基于 Flutter 原生文本排版与分页，支持 TXT / EPUB 解析、可变字重精细调节（300–700）、自定义字体、居中/两端对齐，以及上下滚动、水平滑动、无动画与仿真折页翻页模式，大屏自适应双页阅读。
- **沉浸听书体验**：支持系统 TTS 与云端听书，提供精简控制半屏与多套拖动条样式，支持原地平滑切句跟随、后台跨章保活与定时停止。
- **多端实时云同步**：支持书架、阅读进度、书签与笔记跨设备实时同步，打开书籍即可衔接最新位置。
- **元知 AI 知识空间**：内置阅读辅助、正文长按查词与翻译、AI 书源诊断修复等智能能力。
- **开放书源协议**：支持用户自行添加符合 [Origo Source Protocol (ORSP)](https://github.com/miloquinn/origo-source-protocol) 的外部内容服务，保持本地优先与直接连接。

---

## 官方发行版与开源版本说明

为保障产品长期稳定的多端适配与持续迭代，自 `v2.4.6` 起，完整商业版转为闭源维护；本仓库当前同步保留**可独立编译的本地阅读核心源码**。

| 维度 | 官方正式版（元知 · Origo X） | 当前仓库开源版（本地阅读核心） |
| --- | --- | --- |
| **定位** | 面向全平台用户的完整产品 | 面向开发者的纯本地阅读核心源码 |
| **阅读与排版** | TXT / EPUB 原生分页引擎、主题、字体、书签、笔记 | 复用同款 TXT / EPUB 分页排版、书签笔记与本地统计 |
| **听书能力** | 系统 TTS + 云端听书 + 后台跨章增强 | 操作系统原生 TTS（Linux 暂不支持） |
| **书源与扩展** | ORSP 开放协议、书源诊断与多端适配 | 不包含在线书源引擎与扩展实现 |
| **云端与 AI 服务** | 多端云同步、账号体系、元知 AI 知识空间 | 不包含账号、内购、云同步、AI 与后端集成 |
| **获取方式** | 基础阅读免费，增值能力按需订阅/开通 | [AGPL-3.0](LICENSE) 开源，可自行编译与学习 |

> 历史全量开源版本 `v2.4.5` 及早期 MIT 许可版本均完整保留在 Git 历史中。后续我们计划将社区开源代码迁移至独立的社区仓库维护，使本仓库专注于官方版本分发与社区反馈。

### 从源码运行本地阅读版

使用 Flutter 3.44.4（Dart 3.12 及以上）：

```sh
flutter pub get --enforce-lockfile
flutter gen-l10n
flutter run
```

平台工程使用中性的示例应用标识，不包含维护者签名凭据。需要签名的平台请配置本地开发签名。源码边界与校验规则见 [PUBLIC_SOURCE_SCOPE.md](PUBLIC_SOURCE_SCOPE.md)。

---

## 书源合规边界与开源许可

- **第三方书源声明**：Origo X 官方发行版不预装、不内置、不推荐任何第三方书源，也不运营或分发官方书源目录。应用仅在用户主动添加后直接请求外部服务。详见 [SOURCE_POLICY.md](SOURCE_POLICY.md)。
- **权利报告与反馈**：如发现仓储或官方材料存在权利问题，请通过[官网反馈入口](https://origox.site/zh-CN/complaints)或 [GitHub Issues](https://github.com/miloquinn/origo-x/issues) 联系我们。
- **开源许可**：当前仓库阅读器代码采用 [AGPL-3.0-only](LICENSE) 许可，历史提交至 `v1.0.0` 的 [MIT 许可](LICENSE-MIT-LEGACY) 保持有效，随附字体许可保存在 `assets/fonts/licenses/`。完整说明见 [LICENSING.md](LICENSING.md)。
