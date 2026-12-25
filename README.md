<p align="center">
  <img src="docs/images/icon.svg" width="96" height="96" alt="浏览器 Compass Browser 图标" />
</p>

<h1 align="center">浏览器 · Compass Browser</h1>

<p align="center">
  <strong>通透如水，疾速如风。</strong><br/>
  基于真实 Chromium 内核，在安卓端 1:1 复刻 Apple Safari iOS 26 液态玻璃浏览体验：网页实时曲面折射、自定义搜索引擎、独立无痕隔离、跨站追踪拦截，闭源免费无广告。
</p>

<p align="center">
  <a href="https://cndichengyu.github.io/compass-browser/"><strong>🌐 访问官方网站</strong></a>
  &nbsp;·&nbsp;
  <a href="https://gh-proxy.org/https://github.com/cndichengyu/compass-browser/releases/download/v1.0.0/compass-browser-v1.0.0.apk"><strong>⚡ 国内高速下载 (v1.0.0)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/cndichengyu/compass-browser/releases"><strong>📦 全部版本</strong></a>
</p>

---

## 实机画面一览

<p align="center">
  <img src="docs/images/web_refraction.png" width="185" alt="网页实时液态玻璃折射" />
  <img src="docs/images/web_dark_refraction.png" width="185" alt="网页暗区自动切换深色玻璃" />
  <img src="docs/images/start_wallpaper.png" width="185" alt="液态壁纸起始页与四段水滴栏" />
  <img src="docs/images/tab_overview.png" width="185" alt="标签页概览与无痕切换" />
</p>

<p align="center">
  <img src="docs/images/page_menu.png" width="185" alt="网页菜单与阅读器/拦截器" />
  <img src="docs/images/search_engines.png" width="185" alt="自定义搜索引擎二级页" />
  <img src="docs/images/address_search.png" width="185" alt="贴键盘悬浮地址栏与即时联想" />
  <img src="docs/images/customize_start.png" width="185" alt="自定义起始页与 11 款壁纸" />
</p>

## 核心特色

- **真·网页实时液态玻璃折射（iOS 26 Liquid Glass）**：
  - Android 13+ 硬件高斯模糊 + AGSL 实时光学曲面折射、棱镜色散、45° 对角高光与极细暗玻璃外轮廓；
  - 独创双缓冲 Chromium WebView 底部条带捕获引擎，任意网页（含图片与暗黑区块）都能实时弯曲折射在悬浮底栏内，并依据底栏后方 12 点像素亮度自动切换浅色/深色玻璃与黑/白图标；
  - 原生高刷解锁（`preferredDisplayModeId` + Android 15 `frameRateBoostOnTouchEnabled`），滑动期间掉帧率仅 **5.96%**（GPU P50 = 14ms）。
- **真实 Chromium Blink / V8 内核与完整浏览能力**：
  - 8 标签页 LRU 休眠复用池、滑动自动收起/展开底栏、左右横划地址栏快速切标签页；
  - `WebViewFeature.MULTI_PROFILE` 真·无痕隔离配置文件，关闭即清、绝不落盘；
  - 支持纯净 4 主题 Safari 阅读器模式、请求桌面网站、无级缩放（50%–200%）、页内查找、系统打印/导出 PDF、算法深色网页、HTML5 全屏视频与文件上传下载。
- **自定义搜索引擎与 0ms 地址栏联想**：
  - 内置百度、必应、Google、DuckDuckGo、搜狗，提供独立「搜索引擎」二级管理页；
  - 支持一键填入 **秘塔AI / Perplexity / B站 / 小红书 / GitHub / 知乎**，也支持任意自定义名称与 `%s` 网址模板；
  - 贴键盘悬浮搜索框 0ms 本地联想 + 在线补全 + `.com`/`.cn`/剪贴板直达。
- **隐私报告与跨站追踪防护**：内置 100+ 常见广告与行为统计域名拦截管线，首页实时展示拦截统计与分类详情。
- **多节点 4 线程分片高速应用内更新**：支持官网 + jsDelivr + GitHub API 多源检测、国内加速线路自动测速与 4 线程 HTTP Range 分片并发下载。

## 下载安装

> 说明：本仓库为**闭源免费发布仓库**，仅托管官方网站、实机截图与编译签名后的正式版 APK，不含应用源代码。

- **[国内高速线路 1（推荐）](https://gh-proxy.org/https://github.com/cndichengyu/compass-browser/releases/download/v1.0.0/compass-browser-v1.0.0.apk)**
- **[国内高速线路 2](https://gh-proxy.com/https://github.com/cndichengyu/compass-browser/releases/download/v1.0.0/compass-browser-v1.0.0.apk)**
- **[国内高速线路 3](https://gh.ddlc.top/https://github.com/cndichengyu/compass-browser/releases/download/v1.0.0/compass-browser-v1.0.0.apk)**
- **[国内高速线路 4](https://git.yylx.win/https://github.com/cndichengyu/compass-browser/releases/download/v1.0.0/compass-browser-v1.0.0.apk)**
- **[GitHub 官方直链 (compass-browser-v1.0.0.apk)](https://github.com/cndichengyu/compass-browser/releases/download/v1.0.0/compass-browser-v1.0.0.apk)** · [查看 Releases 页面](https://github.com/cndichengyu/compass-browser/releases/tag/v1.0.0)

## 请开发者喝杯咖啡 ☕

完全免费、无广告、零追踪。如果它让你更享受手机浏览体验，欢迎随心请开发者喝杯咖啡：

<p align="center">
  <table>
    <tr>
      <td align="center" width="220">
        <img src="docs/images/qr_wechat.png" width="180" alt="微信支付" /><br/>
        <strong>微信支付</strong>
      </td>
      <td align="center" width="220">
        <img src="docs/images/qr_alipay.png" width="180" alt="支付宝" /><br/>
        <strong>支付宝</strong>
      </td>
    </tr>
  </table>
</p>

---

同系列作品：[备忘录 · Memo Notes](https://cndichengyu.github.io/memo-notes/) · [图书 · Folio Books](https://cndichengyu.github.io/folio-books/) · [地图 · Atlas Maps](https://cndichengyu.github.io/atlas-maps/) · [输入法 · iOS Keyboard](https://cndichengyu.github.io/ios-keyboard/) · [天气 · Atmos Weather](https://cndichengyu.github.io/atmos-weather/) · [播客 · Wave Podcasts](https://cndichengyu.github.io/wave-podcasts/)
