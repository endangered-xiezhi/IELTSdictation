# IELTS & English Listening Dictation (Mac 本地离线听写语料库)

一个专为 **macOS 离线听写与英语听力/雅思词汇备考** 设计的单文件网页应用。无需安装依赖、无需联网或注册账号，双击 HTML 文件即可用 Safari / Chrome 直接练听写，并配有完整的错因诊断与错题复盘系统。

> **在线体验（开启 GitHub Pages 后可用）**：`https://endangered-xiezhi.github.io/IELTSdictation/`  
> **数据与版权说明**：本仓库应用代码基于 **MIT License** 开源；内置王陆语料库词汇数据版权归原作者及出版方所有，**仅限个人学习与非商用**（详情见 [NOTICE.md](NOTICE.md)）。

---

## 核心特性

### 1. 完整语料库（共 6,220 条）
- **高频基础与视听专项（Ch.1–Ch.7，347 条）**：覆盖高频核心动词、逻辑陷阱词、易混拼写重灾区、数字比例时间表达、AI/政法/教育/健康主题词及高频意群短语。
- **王陆语料库全集（第 3、4、5、11 章，共 32 节 5,873 条）**：按章节折叠收纳，包含完整 **IPA 音标** 与 **中文释义**，大章节自动按 **100 词/批（打字）** 或 **50 词/批（纸笔）** 切片练习。
- **自定义词库（Ch.8）**：支持在网页内直接粘贴批量导入新词（格式：`单词 | 中文 | 提示`）。

### 2. 专为 Mac 优化的本地发音体验
- 自动读取 macOS 系统自带英语语音，优先选用自然语音（如 `Samantha 美音`、`Daniel 英音`、`Karen 澳音`），自动屏蔽变声/电子音效音色。
- 支持调速（`0.75x / 0.9x / 1.0x / 1.15x`）、每词朗读 `1 / 2` 遍、顺序/乱序切换。
- 针对缩写与特殊词条（如 `sth.`、`sb.`、`RA(research assistant)`、`a` 弱读、英/美拼写变体 `organise/organize`、`archaeologist/archeologist`）做了专门适配与容错。

### 3. 三种实战模式 + 智能错题复盘中心
- **⌨️ 打字听写模式**：
  - 实时逐字母 Diff 对比，直观标出漏双写、多写或元音错误；
  - 快捷键操作：`Enter` 提交/下一题、`F2` 或 `\` 重播、`Tab` 显示中文与首字母提示、`Esc` 跳过。
- **📝 纸笔连播模式**：
  - 自定义每词间隔（`3s / 4.5s / 6.5s / 9s`），自动连续播报，真正拿纸笔还原考场手感；播完统一展开核对并勾选错题。
- **🎯 错题复盘中心**：
  - 自动诊断错因（`少写了字母`、`多写了字母`、`形近/元音混淆`、`短语漏词/词尾问题`、`不会/直接跳过`）；
  - 记录上次错拼与个人笔记，支持**「连续拼对 2 次自动出师」**巩固机制；
  - 内置 **🃏 考前翻卡过眼（Flash Review）** 与 **一键专攻高危错题**；
  - 支持导出含“纸笔遮盖自测版”的 `.txt` 错题复盘报告。
- **📖 词表总览**：支持点击单听及一键全局搜索全部 6,220 条词库。

---

## 快速开始

### 方式一：本地离线使用（推荐 Mac 用户）
1. 下载仓库中的 [`英语视听本地听写语料库.html`](英语视听本地听写语料库.html)。
2. 双击用 **Safari / Chrome / Edge** 打开即可使用（数据自动保存在浏览器 `localStorage` 中）。

### 方式二：GitHub Pages 在线访问
在仓库 **Settings → Pages** 中将 Source 设为 **Deploy from a branch**，分支选 `main`、目录选 `/ (root)`，保存后访问：
`https://endangered-xiezhi.github.io/IELTSdictation/`（`index.html` 会自动跳转至听写工具）。

---

## 致谢与协议

- **代码协议**：[MIT License](LICENSE)
- **词库致谢与版权声明**：详见 [NOTICE.md](NOTICE.md)，感谢 [zyxlele/wanglu-dictation](https://github.com/zyxlele/wanglu-dictation) 与 [PipiTang233/wanglu-dictation-app](https://github.com/PipiTang233/wanglu-dictation-app) 的开源整理工作。
