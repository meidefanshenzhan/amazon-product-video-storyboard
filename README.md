# Amazon Product Video Storyboard

面向亚马逊创意工作室的 Codex Skill。把商品图片和卖点整理成逐镜参考帧、动作提示词、字幕和配音稿。

## 安装

在 PowerShell 中运行以下命令，然后重新打开 Codex。

```powershell
git clone https://github.com/meidefanshenzhan/amazon-product-video-storyboard.git "$HOME/.codex/skills/amazon-product-video-storyboard"
```

已有同名目录时先备份本地定制内容。通过 Git 安装的版本可在仓库目录运行 `git pull --ff-only` 更新。

## 使用示例

> 使用 $amazon-product-video-storyboard，根据我提供的图片制作一条 16 秒德国站视频分镜。保持外观一致，加入自然的使用动作，提供逐镜英文提示词、德语字幕和配音稿。

提供目标站点、参考图、核心卖点和时长即可。若有必须固定的结构、指定动作或后台生成限制，一并说明。

## 工作流程

1. 核对参考图，确定可动区域与机位。
2. 按整体展示、使用动作、细节和收尾安排节奏。
3. 将参考帧和对应提示词送入视频生成工具。
4. 检查动作连续性，按时间表添加字幕、配音和片尾。

默认横版 16:9，支持按目标市场调整语言和画幅。完整流程见 [SKILL.md](SKILL.md)。

## 隐私

公开仓库仅维护通用方法与文字模板。请将实际商品资料、生成文件及账户信息保存在自己的工作区，提交反馈前清除可识别信息。
