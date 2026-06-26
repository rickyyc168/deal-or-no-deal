<div align="center">

# 🤑 Deal or No Deal — 一掷千金

**经典电视节目《Deal or No Deal》的网页版复刻，纯前端实现，开箱即玩。**

[![GitHub Stars](https://img.shields.io/github/stars/rickyyc168/deal-or-no-deal?style=social)](https://github.com/rickyyc168/deal-or-no-deal)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/rickyyc168/deal-or-no-deal/pulls)

🎮 [立即试玩](https://rickyyc168.github.io/deal-or-no-deal) · 📋 [报告问题](https://github.com/rickyyc168/deal-or-no-deal/issues)

</div>

---

## 🎯 这是什么？

还记得那个让人肾上腺素飙升的电视节目吗？26 个箱子，里面藏着从 **$0.01** 到 **$1,000,000** 的奖金。你选一个箱子，然后一个一个打开其他箱子——每次开箱都是一次心跳加速。银行家会适时打来电话报价，而你要做出选择：

> **Deal（成交）💰** 还是 **No Deal（拒绝）❌？**

这个游戏用纯 HTML/CSS/JavaScript 还原了完整的节目体验，包括：

- 🎵 **沉浸式音效系统** — Web Audio API 合成，还原电视节目风格
- 📞 **银行家来电** — 紧张的电话铃声 + 阴暗的背景氛围
- 💬 **议价还价** — 不满意报价？跟银行家讨价还价！
- 🎊 **胜利彩花** — 成交时的庆祝特效

## ✨ 特性

| 特性 | 描述 |
|------|------|
| 🎮 **即开即玩** | 无需安装，打开浏览器就能玩 |
| 📱 **响应式设计** | 桌面、平板、手机都能完美适配 |
| 🔊 **程序化音效** | 全部音效由 Web Audio API 实时合成，无需加载音频文件 |
| 💾 **自动存档** | 游戏进度自动保存到 localStorage，刷新不丢失 |
| 🧮 **期望值计算** | 实时显示剩余奖金期望值和银行家报价折扣 |
| 🎯 **完整游戏流程** | 选箱 → 开箱 → 银行报价 → Deal/No Deal → 最终对决 |

## 🕹️ 玩法

1. **选箱** — 从 26 个箱子中选一个作为你的私人宝箱
2. **开箱** — 每轮按规则打开指定数量的箱子，揭晓里面的金额
3. **银行家报价** — 每轮结束后银行家会打来电话，给出一个报价
4. **做决定** — 接受报价（Deal）还是继续游戏（No Deal）？
5. **最终对决** — 剩最后两个箱子时，你可以选择拿走报价或打开自己的箱子

### 📊 报价逻辑

银行家的报价基于剩余奖金的**期望值**，并根据游戏进程动态调整：
- 前期报价偏保守（约 30-50% 期望值）
- 后期逐渐慷慨（可达 70-90% 期望值）
- 还支持**议价还价**——输入你的心理价位，银行家会考虑加价

## 🚀 快速开始

### 直接打开

```bash
# 克隆仓库
git clone https://github.com/rickyyc168/deal-or-no-deal.git

# 用浏览器打开
open deal-or-no-deal/index.html
# 或者
xdg-open deal-or-no-deal/index.html  # Linux
```

### 本地服务器（推荐）

```bash
cd deal-or-no-deal
python3 -m http.server 8080
# 访问 http://localhost:8080
```

### 部署到 GitHub Pages

1. Fork 本仓库
2. 进入 Settings → Pages
3. Source 选择 `main` 分支，目录选 `/ (root)`
4. 保存，等待几分钟即可访问

## 🛠️ 技术栈

- **HTML5** — 语义化结构
- **CSS3** — Grid 布局、渐变、动画、响应式
- **Vanilla JavaScript** — 零依赖，纯原生实现
- **Web Audio API** — 程序化音效合成（无外部音频文件）
- **localStorage** — 客户端持久化存档

> 没有任何构建工具、没有 npm 依赖、没有框架——就是一个 HTML 文件，打开就跑。

## 🎵 音效系统

游戏内置完整的程序化音效引擎，所有音效均由 Web Audio API 实时合成：

| 音效 | 触发时机 | 风格 |
|------|---------|------|
| 🔔 选箱叮咚 | 选择宝箱时 | 明亮上行三连音 |
| 🔓 金属卡扣 | 点击开箱时 | 金属弹簧声 |
| 💨 嗖声揭晓 | 箱子打开瞬间 | 风声 + 重击 + 微光扫频 |
| 🎺 大额揭晓 | > $100,000 | 管弦乐重击 + 合唱泛音 |
| 🎻 悲伤长号 | < $100 | 经典 "wah waaah" |
| 📞 银行家来电 | 报价阶段 | 双频电话铃 + 阴暗低频 |
| 💓 紧张心跳 | 开箱阶段背景 | 双心跳脉冲 + 小调弦乐 |
| 🎺 成交凯旋 | 接受报价时 | 铜管和弦上行 + 闪烁瀑布 |
| ⬇️ 拒绝刺音 | 拒绝报价时 | 戏剧下行铜管 + 低沉隆隆 |

## 📁 项目结构

```
deal-or-no-deal/
├── index.html          # 完整游戏（单文件，包含 HTML + CSS + JS）
├── vercel.json         # Vercel 部署配置
└── README.md           # 就是你正在看的这个
```

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

1. Fork 本仓库
2. 创建你的特性分支：`git checkout -b feature/amazing-feature`
3. 提交你的修改：`git commit -m 'feat: 添加了某个超棒的功能'`
4. 推送到分支：`git push origin feature/amazing-feature`
5. 提交 Pull Request

## 📜 许可证

本项目基于 [MIT License](LICENSE) 开源。

---

<div align="center">

**如果觉得好玩，给个 ⭐ Star 鼓励一下吧！**

Made with ❤️ and Web Audio API

</div>
