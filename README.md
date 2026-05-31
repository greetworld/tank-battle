# 🎮 坦克大战 (Tank Battle)

一个使用 HTML5 Canvas 制作的经典坦克大战网页游戏。

## 🎯 游戏特色

- **流畅的 Canvas 渲染** — 60fps 游戏循环，粒子爆炸特效
- **智能敌人 AI** — 敌人会追踪玩家、避开障碍物、协同射击
- **可破坏地形** — 砖墙可被子弹摧毁，钢铁墙壁不可破坏，水域减速
- **道具系统** — 护盾 🛡、速射 ⚡、加速 🏃、额外生命 ❤
- **关卡递进** — 15个关卡，难度逐步提升，敌人越来越强
- **小地图** — 右下角实时小地图显示敌我位置
- **音效反馈** — Web Audio API 合成的射击、爆炸、拾取音效

## 🕹️ 操作说明

| 按键 | 功能 |
|------|------|
| `W A S D` / `↑ ↓ ← →` | 移动坦克 |
| `空格` / `J` | 发射炮弹 |
| `P` | 暂停/继续 |
| `R` | 重新开始（游戏结束后） |

## 🚀 快速开始

1. 克隆仓库：
   ```bash
   git clone https://github.com/YOUR_USERNAME/tank-battle.git
   ```

2. 直接用浏览器打开 `index.html` 即可开始游戏！

> 无需安装任何依赖，纯原生 HTML/CSS/JS。

## 📁 项目结构

```
tank-battle/
├── index.html    # 游戏主文件（包含全部游戏逻辑）
└── README.md     # 项目说明
```

## 🎮 游戏截图

![screenshot](screenshot.png)

## 🛠️ 技术栈

- HTML5 Canvas
- CSS3 动画
- Vanilla JavaScript (ES6+)
- Web Audio API

## 📝 License

MIT
