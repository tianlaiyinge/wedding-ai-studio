# ATELIER LIU · 婚礼创作工作室 V1.6

[下载 V1.6 完整技能包](https://github.com/tianlaiyinge/wedding-ai-studio/raw/main/wedding-ai-studio-v1.6.zip)

## 安装与使用

解压后将 atelier-liu-wedding-music 文件夹放入支持 Skills 的客户端技能目录。若已安装同名音乐助手，先备份再替换。新版沿用原调用名。使用旧版 wedding-ai-studio 时可先停用旧入口，避免重复触发。

- 在婚礼对话中单独上传新人合影，默认分别生成 B 版浪漫水彩和 D 版童趣蜡笔肖像。可指定单款。全案附合影时一并制作，无照片自动跳过。默认 A5 竖版构图，需要支持参考照片的图像编辑工具。详见包内 references/portrait.md。
- 上传新人档案即可开始人物分析、故事分级、主题与仪式设计、三版开场白和全流程主持稿。新人指定歌单优先，也提供选曲备选和 Suno 原创方案。
- 全案默认附「见字如晤」随礼信笺，也可以单独写信。以双方的生活细节撰写短笺，配专属插画、金色 ATELIER LIU 标志、署名与婚期。输出 A5 单页 PDF、600 dpi PNG 和预览。详见包内 references/letter.md。插画需要图像工具或自备 PNG，排版脚本依赖 Python 3.9+、Inkscape、Poppler、Fontconfig、fontTools、curl 和 Cormorant Garamond。首次排版会联网获取并校验 Long Cang 和 Zhi Mang Xing 字体。离线时可将 LongCang.ttf 与 ZhiMangXing.ttf 放入 LIU_FONT_DIR 指定的目录。
- 单独发送歌单即可搜歌并处理可用音源，按指定时间剪辑、拼接和导出 MP3。
- 现场导演单通过 scripts/director.py 读取音乐制作报告，核对播放位、文件名和时长，区分待补曲目和无配乐环节。
- 个人品牌模块按需启用。请勿把私人问卷、音频或账号信息提交到公开项目。

历史下载 [V1.5](https://github.com/tianlaiyinge/wedding-ai-studio/raw/main/wedding-ai-studio-wedding-ai-studio-v1.5.zip) · [V1.4](https://github.com/tianlaiyinge/wedding-ai-studio/raw/main/wedding-ai-studio-v1.4.zip) · [V1.3](https://github.com/tianlaiyinge/wedding-ai-studio/raw/main/wedding-ai-studio-v1.3.zip) · [V1.2](https://github.com/tianlaiyinge/wedding-ai-studio/raw/main/wedding-ai-studio-v1.2.zip) · [V1.1](https://github.com/tianlaiyinge/wedding-ai-studio/raw/main/wedding-ai-studio-v1.1.zip) · [V1.0](https://github.com/tianlaiyinge/wedding-ai-studio/raw/main/wedding-ai-studio-v1.0.zip)

## 音频制作要求与限制

- 依赖 Python 3.9+、带 libmp3lame 的 FFmpeg；授权直链下载需 curl。
- 原始文件保留，未指定剪辑则整首保留；淡入淡出仅按明确要求执行，不擅自调整音量。
- 支持本地音源、授权直链、开放录音及 [Go Music DL](https://github.com/guohuiyuan/go-music-dl) 搜索与普通下载。Linux x86_64 可临时下载校验过的后端，Mac 需打开桌面版。下载需有相应权限，无法保证会员曲目可用。
- 可生成 Mac 批处理，需 Python 3.9+、FFmpeg 和 ffprobe。已通过合成音及部分真实歌曲测试，未在 Mac 实机验证。

## 版本记录

**V1.6 · 2026-12-24** 新增 B、D 两款新人纪念肖像，独立于信笺插画。

**V1.5 · 2026-12-18** 「见字如晤」默认采用手写艺术版。龙藏体正文自然错落，行书祝福与署名，右上保留金色 Logo，左下配新人专属插画。

**V1.4 · 2026-12-18** 新增「见字如晤」品牌信笺与印刷导出。

**V1.3 · 2026-12-14** 统一全案与单独歌单入口，新增现场导演单与音频报告联动。

**V1.2 · 2026-12-14** 新增多平台搜歌、版本核对、试听过滤和 Mac 批处理。

**V1.1 · 2026-12-07**：新增婚礼音乐制作引擎与批量处理、合成音频测试脚本；原有三个创作模块保留。

**V1.0 · 2026-12-04**：首次正式封装，包含统一入口、三个核心模块、共享规范、测试与验收清单。已完成基础文件静态检查；真实现场、Suno 音频效果、平台运营及自动调用仍需实际验证。

---

维护者：[@tianlaiyinge](https://github.com/tianlaiyinge)
