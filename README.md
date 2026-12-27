# Spidey Buddy · 桌宠

一只住你桌面上的蜘蛛侠：倒挂在屏幕右上角，会眨眼转头、会聊天、会饿、会冷、能陪你玩三个小游戏。Electron + Canvas 实现，全屏透明悬浮层，不占用你的鼠标。

![开机默认状态](docs/images/hero-hanging.png)

## 下载

**[SpideyBuddy-v0.3.1-win-x64.zip](https://github.com/Angelica6979/spidey-pet/releases/download/v0.3.1/SpideyBuddy-v0.3.1-win-x64.zip)**（约 112 MB，Windows x64，免安装便携版）

安装：解压 → 双击 `SpideyBuddy.exe` → 完成。首次启动自动注册开机自启，不想要可在任务管理器 → 启动应用 里禁用。

> Release 为无 key 版本，不含任何 API key。AI 对话需自备 `config.local.json`（放在 `SpideyBuddy.exe` 同级目录，格式见包内安装说明），否则对话自动使用内置台词库。

## 产品说明

完整产品需求文档（功能设计、交互规则、UI 规范、性能要求与设计取舍）见 **[PRD.md](PRD.md)**，含界面截图。

## 功能一览

- **宠物本体**：倒挂/站立双状态、眨眼转头、拖动、最小化、闲置台词
- **互动**：摸头（冬装冒雪花）、投喂（酸黄瓜三明治 / 黑咖啡）、戳一下、冬装发抖与 HEAT SUIT 加热
- **聊天**：DeepSeek 对话 + 本地人设台词库降级，打字机输出
- **换装**：CLASSIC / WINTER 逐帧同步双皮肤，各自独立台词
- **小游戏**：WEB SWING（无限距离荡蛛丝）、WEB STRIKE（10 关蛛网射击，4 种敌人 + 6 种技能）、SPIDER SENSE（扫雷，两档难度）
