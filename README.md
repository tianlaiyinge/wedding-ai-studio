# Wedding AI Studio · 婚礼创作大师 V1.2

> 理解爱情，创作婚礼，沉淀作品，成就品牌。

面向中文婚礼主持人、婚礼创作者及个人品牌经营者的 AI 技能工作室。以真实爱情故事为起点，协同完成婚礼仪式创作、Suno 配乐设计、已有歌曲的授权音源制作和婚礼作品的三平台内容策划。

**[下载完整 V1.2 技能包（ZIP）](https://github.com/tianlaiyinge/wedding-ai-studio/raw/main/wedding-ai-studio-v1.2.zip)**

[历史版本 V1.1](https://github.com/tianlaiyinge/wedding-ai-studio/raw/main/wedding-ai-studio-v1.1.zip) · [历史版本 V1.0](https://github.com/tianlaiyinge/wedding-ai-studio/raw/main/wedding-ai-studio-v1.0.zip)

## 核心功能

| 模块 | 主要能力 |
| --- | --- |
| Love Story Architect · 爱情故事挖掘大师 | 深入分析新人首次问卷，输出十二维爱情故事报告、三个候选婚礼主题及分仪式环节的素材。 |
| Wedding Ceremony Master · 婚礼主持大师 | 同一主题三版中文开场白（各 400–500 汉字），为每个指定仪式环节设计三套 Suno 音乐方案及现场提示。 |
| Wedding Music Engine · 婚礼音乐制作引擎 | 授权音源获取、毫秒级精准剪辑、多段拼接、显式淡入淡出、MP3 320kbps、原始备份、异常报告及音控清单。 |
| Wedding Personal Brand · 个人品牌运营大师 | 面向抖音、小红书、微信视频号，提供差异化标题、三版发布文案、封面与剪辑建议及真实数据复盘。 |

## 创作流程

**首次问卷 → 爱情故事报告 → 主题选择 → 主持词与音乐设计 → 授权音源制作 → 真实婚礼现场 → 经授权的品牌内容**

也可以单独使用任一模块，无需每次启动完整流程。

## 下载与安装

1. 下载上方 V1.2 ZIP 文件并解压，保留原始目录结构。
2. 在支持 Codex Skills 的环境中，找到用户技能目录（常见为 `~/.codex/skills/`）。
3. 将解压后的 `wedding-ai-studio` 文件夹复制到技能目录。若已存在同名目录，先备份和对比，不直接覆盖。
4. 刷新或重启客户端，检查技能是否可见；先使用包内合成测试案例，再处理经授权的真实素材。

具体安装和技能发现方式以客户端支持为准。无需将真实问卷上传至此仓库。

## 使用示例

- 分析这份新人首次问卷，输出十二维报告与三个候选婚礼主题。
- 基于选定主题，为新人创作三版独立的婚礼开场白。
- 为新郎入场、礼成退场分别设计三套 Suno 纯音乐方案。
- 启动婚礼音乐引擎：按指定时间批量剪辑婚礼歌单，输出 MP3 320kbps 与音控清单。
- 用这段已获授权的现场视频，策划抖音、小红书和微信视频号的差异化内容。

## 技能包结构

```text
wedding-ai-studio/
├── SKILL.md                      # 统一入口
├── skills/
│   ├── love-story-architect/      # 爱情故事挖掘
│   ├── wedding-ceremony-master/   # 主持词与仪式音乐
│   ├── atelier-liu-wedding-music/      # 授权音源制作与精准剪辑
│   └── wedding-personal-brand/    # 个人品牌运营
├── references/                    # 共享创作与隐私规范
├── tests/                         # 合成测试及验收清单
├── agents/                        # 技能展示配置
├── README.md
└── CHANGELOG.md
```

## 创作原则

- 尊重事实：只采用新人首次问卷，不虚构经历、不二次采访。
- 尊重隐私：未授权的个人信息及素材不得公开。
- 尊重现场：音乐服务仪式动作，主持语音优先。
- 尊重作品：不自动发布，不虚构运营数据，不混淆 AI 生成内容与真实婚礼。

## 音频制作要求与限制

- 依赖 Python 3.9+、带 libmp3lame 的 FFmpeg；授权直链下载需 curl。
- 原始文件保留，未指定剪辑则整首保留；淡入淡出仅按明确要求执行，不擅自调整音量。
- 支持本地音源、授权直链、开放录音及 [Go Music DL](https://github.com/guohuiyuan/go-music-dl) 搜索与普通下载。Linux x86_64 可临时下载校验过的后端，Mac 需打开桌面版。下载需有相应权限，无法保证会员曲目可用。
- 可生成 Mac 批处理，需 Python 3.9+、FFmpeg 和 ffprobe。已通过合成音及部分真实歌曲测试，未在 Mac 实机验证。

## 版本记录

**V1.2 · 2026-12-14** 新增多平台搜歌、版本核对、试听过滤和 Mac 批处理。

**V1.1 · 2026-12-07**：新增婚礼音乐制作引擎与批量处理、合成音频测试脚本；原有三个创作模块保留。

**V1.0 · 2026-12-04**：首次正式封装，包含统一入口、三个核心模块、共享规范、测试与验收清单。已完成基础文件静态检查；真实现场、Suno 音频效果、平台运营及自动调用仍需实际验证。

---

维护者：[@tianlaiyinge](https://github.com/tianlaiyinge)
