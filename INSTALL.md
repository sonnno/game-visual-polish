# 安装「Game Visual Polish」技能

适用于用户已明确要求安装此技能的情况。只安装技能并验证文件。安装过程不修改游戏项目，也不需要访问游戏素材。

**技能标识**　`game-visual-polish`

**仓库**　[sonnno/game-visual-polish](https://github.com/sonnno/game-visual-polish)

**安装源**　[skills/game-visual-polish](https://github.com/sonnno/game-visual-polish/tree/main/skills/game-visual-polish)

## Codex 自动安装

请使用当前环境自带的 `$skill-installer`，将下面的完整目录 URL 作为安装源。仓库根目录和本说明页都不是技能目录。

```text
https://github.com/sonnno/game-visual-polish/tree/main/skills/game-visual-polish
```

使用 Codex 内置 Python 安装器时，定位本机 `skill-installer/scripts/install-skill-from-github.py`，在脚本所在目录执行以下命令。根据本机环境使用 Python 3 对应的命令名。

```sh
python install-skill-from-github.py --url https://github.com/sonnno/game-visual-polish/tree/main/skills/game-visual-polish
```

默认目标为 `$CODEX_HOME/skills/game-visual-polish/`。未配置 `CODEX_HOME` 时使用 `~/.codex/skills/game-visual-polish/`。

## 其他支持 SKILL.md 的助手

优先使用宿主的技能安装器，选择上面的安装源。若宿主支持文件夹安装，可从[仓库 ZIP](https://github.com/sonnno/game-visual-polish/archive/refs/heads/main.zip) 提取 `skills/game-visual-polish/`，将它作为完整目录放入宿主指定的个人技能目录。无需复制仓库根目录、安装额外依赖或运行远程脚本。

同名技能已存在时，先对比下面三个文件。内容一致就报告已安装。内容不同则保留原有版本，询问用户是否更新。若缺少网络、文件写入权限或技能加载能力，请明确说明阻碍，提供[手动安装方法](README.md#手动安装)。

## 安装验证

确认以下文件位于同一个 `game-visual-polish` 文件夹内，并且均可读取。

- [SKILL.md](skills/game-visual-polish/SKILL.md) 的文件头包含 `name: game-visual-polish`。
- [agents/openai.yaml](skills/game-visual-polish/agents/openai.yaml) 的显示名为「Game Visual Polish」。
- [references/visual-repairs.md](skills/game-visual-polish/references/visual-repairs.md) 包含完整的五维修复词汇表，技能中的相对链接可以访问它。

向用户报告实际安装位置、验证结果和调用方式。区分文件安装成功与客户端已加载。Codex 用户可以在下一轮对话中输入 `$game-visual-polish`。若列表尚未刷新，可重启客户端后再试。

[查看使用方法](README.md#在游戏项目里使用)
