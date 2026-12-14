# AI Resource Router

一个给 Codex 用的资源调度 Skill。它根据任务、已连接的服务和预算，在 Google AI Pro、rhTV（RunningHub）与本地工具之间分配工作。

比如，你已经写好歌词，要用 rhTV 做一首歌。这个 Skill 会选择 Suno V6 Custom，保留原词，检查歌名和风格标签，并在提交前核实账号能否使用这个模型。

## 安装

在电脑上已安装 Git 的情况下，选择对应终端运行。命令将仓库放到 Codex 的用户级技能目录。如果已安装同名私人版本，请先比较配置，避免覆盖。

**Windows PowerShell**

```powershell
$codexDir = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME '.codex' }
git clone https://github.com/FengLairh/ai-resource-router.git (Join-Path $codexDir 'skills/ai-resource-router')
```

**macOS / Linux**

```sh
git clone https://github.com/FengLairh/ai-resource-router.git "${CODEX_HOME:-$HOME/.codex}/skills/ai-resource-router"
```

重新打开 Codex，在新会话中输入下面这段话验证安装。这个例子只需读取仓库内的预设。

```text
使用 $ai-resource-router 离线规划一个 rhTV 视频任务。
我有首帧和尾帧，想做一段 480p 视频。请给出模型和输入类型，不要提交。
```

若没有项目覆盖项，预期选择 HappyWan 的 `START_END_VIDEO`，模型代码为 `start-end-video-alibaba-happywan-preview`，分辨率为 `480p`。在线可用性和价格留到真正执行时核对。

## 可以怎么用

| 给 Codex 的任务 | Skill 会考虑什么 |
| --- | --- |
| 这批视频留在本地，帮我规划处理方式 | 本机算力和已安装工具，素材不外传 |
| 帮我检查 Colab 能否使用 A100 80GB，只查资格 | 账户权益、余额和硬件选项，不启动实例 |
| 用 rhTV 给这段片子做无歌词 BGM | Mureka V9 伴奏，检查提示词和报价 |
| 请给已有歌词谱曲，保留每一句 | 选用 rhTV 时走 Suno V6 Custom，关闭自动写词 |
| 对照三份资料检查文章中的引文 | 核对来源和原文，按授权选择本地资料或 NotebookLM |

## 接入自己的工具

仓库提供 Codex 执行时读取的规则和参数预设。安装本身不会启动后台服务，也不包含任何账号、会员权益、模型权重或付费额度。

- **Google**　按需要连接 Gemini、Antigravity、Colab、Drive、Flow 等产品。已有 `$google-ai-pro` 扩展时可以配合使用。独立安装也能通过当前会话已有的工具工作。
- **rhTV**　在 Codex 配置官方 Remote MCP，使用自己的账号授权。[18 个模型入口](references/rhtv-model-defaults.json)包含 2 个图片、13 个视频和 3 个音乐入口。供应商可能调整模型代码和参数，提交前请查在线目录。
- **本地口播**　如使用 IndexTTS 2.5，将[示例配置](references/voiceover-defaults.example.json)复制到自己项目的 `config/voiceover-defaults.json`，填写本机程序目录及两份已获授权的音频路径。请在目标项目中忽略私人配置和音频文件。
- **自定义偏好**　将需要修改的字段写到项目的 `config/rhtv-model-defaults.json`。当次明确要求优先，其次是项目锁定、项目偏好和本仓库的默认值。

完整的选择规则和验收步骤见 [SKILL.md](SKILL.md)。使用外部服务时，费用、素材权利和输出许可遵循对应服务条款。

## License

[MIT](LICENSE) © 2026 FengLairh
