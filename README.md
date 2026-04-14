# 方块单词游戏 (Tetris-Word)

一个基于Canvas的单词消除游戏，结合了俄罗斯方块的掉落机制和语音识别功能。

## 🎮 游戏玩法

1. **方块下落**：单词长条从顶部随机生成并下落
2. **同色融合**：相邻的同色长条自动融合为更长的单词（N个同色块 → 最长块长度 + N - 1）
3. **语音消除**：说出屏幕上显示的单词即可消除对应方块
4. **长按发音**：长按任意方块可听到该单词的英文发音

## 📱 平台

手机版 (Mobile)

## ✨ 核心特性

- **10×15 网格**，30px 格子大小
- **6种颜色**的长条系统
- **链式融合**：支持水平/垂直多块连续融合，自动触发二次融合
- **3级语音匹配**：
  - L1 精确匹配
  - L2 清理空白字符后匹配
  - L3 包含匹配（子串/超串）
- **音效系统**：移动、消除、融合各配专属音效
- **难度递进**：短条更高概率出现（2格30% → 10格1%）
- **可见性规则**：
  - 被上方覆盖的长条显示字母
  - 底层长条在有堆叠时也可见并可消除
- **最大长度保护**：达到网格宽度的长条不再参与融合

## 🔧 技术栈

- 纯 HTML + CSS + JavaScript（单文件）
- Canvas 2D 渲染
- Web Speech API（语音识别 + 语音合成）
- Web Audio API（麦克风音量监测）

## 🚀 运行方式

直接在浏览器中打开 `index.html` 即可运行。

> ⚠️ 需要 Chrome 浏览器以支持语音识别功能。需要麦克风权限。

## 📂 项目结构

```
方块单词游戏/
├── index.html          # 游戏主文件（单文件完整应用）
├── sound/              # 音效资源
│   ├── 小气泡音.mp3    # 移动音效
│   ├── 奖励音.mp3      # 消除音效
│   └── 消除音.mp3      # 融合音效
└── README.md           # 项目说明
```

## 🎯 词库范围

| 长度 | 单词示例 |
|------|----------|
| 2 | it, at, on, in, up... |
| 3 | cat, dog, sun, fun, run... |
| 4 | love, hate, play, game, time... |
| 5 | happy, world, dream, smile... |
| 6 | friend, garden, summer, winter... |
| 7 | rainbow, journey, kitchen, morning... |
| 8 | children, teacher, football, mountain... |
| 9 | adventure, chocolate, birthday, elephant... |
| 10 | knowledge, beautiful, everything, basketball... |

## 📋 版本信息

**v1.0 手机版**
