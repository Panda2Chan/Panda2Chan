<h1 align="center">Hi, I'm PanChan 👋</h1>

<p align="center">
  <b>AI 应用 / 前端工程化 / Web3 数据工具 / 浏览器自动化</b>
</p>

<p align="center">
  <a href="https://panda2chan.github.io/panchan.github.io/">Resume</a>
  ·
  <a href="https://github.com/Panda2Chan">GitHub</a>
  ·
  <a href="https://github.com/Panda2Chan?tab=repositories">Projects</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/React-149ECA?style=flat-square&logo=react&logoColor=white" alt="React" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/Vue-42B883?style=flat-square&logo=vuedotjs&logoColor=white" alt="Vue" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
</p>

---

## 当前项目

### FileX

<p>
  <img src="https://raw.githubusercontent.com/Panda2Chan/filex/main/docs/assets/filex-mark.svg" alt="FileX 图标" width="56" align="left" />
  <a href="https://github.com/Panda2Chan/filex"><strong>FileX</strong></a> 是一款现代、轻量、极速的本地文件搜索、应用关键文件解剖与磁盘空间透视工具。
</p>

它面向 Windows / macOS 重度效率场景，将 Everything 级索引检索、Spotlight / Raycast 风格全键盘悬浮窗、WizTree 级文件夹体积与 Treemap 可视化，以及软件安装/卸载残留清理融进一个约 8 MB 的原生桌面应用。

项目重点关注：

- 现代、克制的深色悬浮面板与多屏鼠标跟随唤起
- Windows NTFS `$MFT` 零 syscall 体积扫描与 USN 实时增量监听
- 全键盘操作流、Frecency 智能学习排序与图片/代码实时预览
- 一键定位应用主启动 `.exe`、卸载程序、注册表键与残留缓存目录
- 交互式 Squarified Treemap、缓存黑洞快筛与 SHA-256 重复大文件检测
- 后台静默常驻（Windows 免 UAC 服务模式 + macOS 纯色菜单栏）

技术栈包括 Rust、Tauri 2.0、React、TypeScript、Tailwind CSS 和 Windows API。

官网：[filex.panchan.top](https://filex.panchan.top/)

源码：[github.com/Panda2Chan/filex](https://github.com/Panda2Chan/filex)

下载：[GitHub Releases](https://github.com/Panda2Chan/filex/releases)

### Easy ADB

<p>
  <img src="https://raw.githubusercontent.com/Panda2Chan/easy-adb/main/docs/assets/easy-adb-mark.svg" alt="Easy ADB 图标" width="56" align="left" />
  <a href="https://github.com/Panda2Chan/easy-adb"><strong>Easy ADB</strong></a> 是一款简单、轻量、中文友好的 Android 设备管理工具。
</p>

它通过图形界面封装常用的 ADB 操作，帮助用户连接 Android 手机、电视和电视盒子，并完成 APK 安装。

项目重点关注：

- 现代、清晰的桌面 UI
- 简单易懂的操作流程
- 中文用户的使用体验
- USB、局域网和无线调试连接
- Windows 和 macOS 支持
- 面向 Android 电视和电视盒子的实际使用场景

技术栈包括 React、TypeScript、shadcn/ui、Vite、.NET 和 Android ADB。

官网：[easyadb.panchan.top](https://easyadb.panchan.top/)

源码：[github.com/Panda2Chan/easy-adb](https://github.com/Panda2Chan/easy-adb)

下载：[GitHub Releases](https://github.com/Panda2Chan/easy-adb/releases)

---

### 关于我

我是一名偏产品落地的全栈开发者，长期围绕 **AI 工具、前端工程化、管理后台、支付/钱包/交易系统、数据平台、多语言站点和浏览器效率工具** 做工程实践。

我喜欢把复杂流程拆成可验证、可复盘、可持续迭代的系统：从用户界面、业务流程、数据链路，到日志、缓存、超时、降级和自动化脚本，都尽量做到能解释、能定位、能优化。

---

### 项目经历

#### AI 产品与自动化

- [kol-scout](https://github.com/Panda2Chan/kol-scout)：在 Chrome 侧边栏按关键词发现 TikTok、YouTube 和 X 上的创作者，按粉丝数筛选，并将已保存的名单导出为 CSV。
- AI 达人匹配与 TikTok 召回工具：围绕关键词优化、候选召回、负向过滤、评分排序、第三方数据缓存、超时日志和结果复盘做全链路优化。
- AI 客服与自动化工具：结合移动端/管理端场景，处理用户资料、素材上传、脚本化任务和效率工具链。

#### 前端工程与中后台系统

- 多套管理后台与客户后台：覆盖权限、表格、筛选、数据看板、表单流转、运营配置等高频业务场景。
- [easy-adb](https://github.com/Panda2Chan/easy-adb)：用图形界面管理 Android 手机、电视和电视盒子，支持通过 USB 或无线网络连接设备，安装本地或下载链接中的 APK。
- 多端前端技术栈：熟悉 React / Next.js / Vue / Vite / Tailwind CSS / Ant Design / Element UI / ECharts 等技术体系。

#### 数据、支付与交易系统

- 支付、收银台、商户后台、钱包 App 等项目经验：关注交易链路、状态流转、风控信息、账务展示和用户操作闭环。
- [binance-alpha-dog](https://github.com/Panda2Chan/binance-alpha-dog)：区块链交易查询与统计工具，支持地址交易记录分析、交易量统计和积分数据展示。
- AI Agent 跟单与交易工具：围绕信号跟踪、交易执行、通知提醒和命令行工具做自动化实践。

#### 全栈与工程基础设施

- [glm-spider](https://github.com/Panda2Chan/glm-spider)：TypeScript monorepo，包含落地页、管理后台、API 和 Worker，适合快速组织端到端业务闭环。
- 文件处理、下载中心、离线计算、脚本执行平台等项目：覆盖 Node.js 服务、队列、缓存、搜索、日志和数据处理链路。
- Node.js API 服务：实践过 NestJS / ThinkJS / Express / Koa / Hono 等服务框架，以及 Redis、Elasticsearch、文件存储和定时任务。
- Chrome Extension / Tampermonkey：[tampermonkey-scripts](https://github.com/Panda2Chan/tampermonkey-scripts) 用脚本解决重复操作和浏览器端效率问题。

#### 落地页与增长工具

- 多套营销落地页、活动页和下载页：关注加载速度、素材管理、表单转化、设备适配和投放链路稳定性。
- 国际化与多语言站点：处理过多地区、多语言、多端适配和静态化构建相关工程问题。
- 个人站点：[panchan.github.io](https://github.com/Panda2Chan/panchan.github.io) / [在线简历](https://panda2chan.github.io/panchan.github.io/)。

> 部分商业项目不公开源码，这里只保留领域与能力总结。

---

### 正在关注

- 把 AI 从“问答助手”变成能参与业务链路的系统能力。
- 用更稳定的数据召回、评分、缓存和复盘机制提升 AI 产品体验。
- 用 TypeScript / React / Vue / Node.js 快速搭建可维护的业务工具。
- 将浏览器脚本、Chrome Extension 和后台服务组合成更顺手的自动化工作流。

---

### GitHub Stats

<p align="center">
  <img height="165" src="./assets/github-stats.svg" alt="GitHub stats" />
  <img height="165" src="./assets/top-langs.svg" alt="Top languages" />
</p>

<p align="center">
  <sub>数据由 GitHub API 生成，每天自动刷新；不依赖第三方统计图片服务。</sub>
</p>
