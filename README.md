# Game Visual Polish

让 AI 编程助手在现有游戏项目中定位并修复画面问题。它会沿用项目的美术风格和玩法，检查模型、材质、灯光与镜头。有可运行的工程时，它会尽量复现问题，修改代码或资产，再用同一机位验证结果。

## 让 AI 助手安装

把下面这一行发给能联网、能写入本地技能目录的助手。

```text
请安装「Game Visual Polish」技能，按这个链接完成安装并验证文件，先不要改游戏项目。https://github.com/sonnno/game-visual-polish/blob/main/INSTALL.md
```

**在 Codex 中**，也可以直接发送安装命令。

```text
$skill-installer 安装 https://github.com/sonnno/game-visual-polish/tree/main/skills/game-visual-polish
```

安装包只包含 Markdown 和 YAML。安装时无需运行本仓库的脚本。能否自动写入取决于助手的工具和权限，普通聊天助手只能给出操作说明。

## 在游戏项目里使用

打开需要修改的项目，新开对话或在下一轮输入技能名。若技能列表仍未刷新，重新启动客户端。

**整体增强**

```text
$game-visual-polish
```

只输入技能名时，助手会优先修复实机中最影响游玩的画面问题。需要限制修改范围时，直接在技能名后写清楚。

**只修模型**

```text
$game-visual-polish 修复角色跑动时披风穿过肩甲的问题。保留现有骨架和动作节奏，复查跑动、急停和转身。
```

**只调光影**

```text
$game-visual-polish 调整夜间关卡的光影，让玩家能看清台阶和敌人的攻击范围。保留夜景氛围，不改关卡布局。
```

**只给诊断**

```text
$game-visual-polish 根据截图定位画面问题，按影响列出修复建议和验收标准，不改文件。
```

只有截图时，助手可以分析可见现象。实际修改需要可编辑的工程或资产。无法启动游戏时，助手应说明哪些效果尚未经过实机验证。

## 能处理哪些问题

| 方向 | 关注内容 |
| --- | --- |
| 需求还原度 | 角色特征、玩法约束、交互反馈、镜头与动作 |
| 几何结构与精细度 | 造型、比例、结构、雕刻、细节 |
| 材质与纹理质感 | 材质表现、纹理、透明度、表面质感 |
| 光影表现 | 高光、阴影、反射、发光 |
| 画面设计与美感 | 配色、构图、空间层次、氛围感 |

可直接阅读[技能说明](skills/game-visual-polish/SKILL.md)和[游戏画面强化与 3D 建模正向修复词汇表](skills/game-visual-polish/references/visual-repairs.md)。

## 手动安装

1. [下载仓库 ZIP](https://github.com/sonnno/game-visual-polish/archive/refs/heads/main.zip) 并解压。
2. 找到 `skills/game-visual-polish`，复制整个 `game-visual-polish` 文件夹，保留其中的 `agents` 和 `references` 子目录。
3. 对于 Codex，将该文件夹放进 `$CODEX_HOME/skills/`。未配置 `CODEX_HOME` 时，Windows 默认位置为 `%USERPROFILE%\.codex\skills\`，macOS / Linux 为 `~/.codex/skills/`。
4. 确认技能路径以 `skills/game-visual-polish/SKILL.md` 结尾。已有同名技能时，先比较内容，保留自己的修改。

其他支持 `SKILL.md` 的助手请按各自的技能目录与调用方式安装。详见[安装与验证](INSTALL.md)。
