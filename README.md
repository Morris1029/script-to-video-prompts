# 短剧剧本转AI视频提示词生成器

将短剧剧本文档智能拆解为可直接用于AI视频生成的完整提示词体系，支持自动化批量处理、多格式导出、一致性校验。

## 核心功能

- 📝 **多格式剧本解析**：支持 Word/PDF/TXT/Markdown/Final Draft .fdx 等多种剧本格式
- 👤 **智能角色提取**：自动识别角色外貌、服装、性格特征，支持跨场次造型追踪
- 🏞️ **场景深度分析**：自动解析场景类型、空间结构、光线设计、色彩基调
- 🎬 **专业分镜生成**：按照电影工业标准生成景别、构图、运镜、情绪关键词完整提示词
- ✅ **一致性校验**：跨镜头角色/场景/风格一致性自动检查，避免AI生成偏差
- 📤 **多格式导出**：支持 Markdown/JSON/CSV/Excel 导出，可生成可视化分镜脚本

## 目录结构

```
.
├── assets/              # 模板资源
│   ├── storyboard_template.xlsx  # 分镜脚本Excel模板
│   └── export_template.html      # 可视化导出HTML模板
├── references/          # 规范文档
│   ├── screenplay_format_spec.md # 剧本格式规范
│   ├── character_template.md     # 角色设定模板
│   ├── scene_template.md         # 场景设定模板
│   ├── shot_terminology.md       # 景别/运镜术语词典
│   ├── mood_keywords_library.md  # 情绪氛围关键词库
│   ├── video_style_guide.md      # AI视频风格指南
│   ├── consistency_control.md    # 一致性控制指南
│   └── prompt_patterns.md        # 高效提示词模式库
├── scripts/             # 核心脚本
│   ├── parse_script.py          # 剧本解析器
│   ├── character_extractor.py   # 角色信息提取
│   ├── scene_analyzer.py        # 场景分析
│   ├── storyboard_generator.py  # 分镜生成
│   ├── consistency_checker.py   # 一致性校验
│   ├── export_utils.py          # 多格式导出
│   └── prompt_optimizer.py      # 提示词优化
├── SKILL.md             # 技能定义文档
└── README.md            # 项目说明文档
```

## 快速开始

### 环境要求

```bash
Python 3.9+
# 安装依赖
pip install -r requirements.txt
```

### 基本使用

1. **解析剧本**
```bash
python scripts/parse_script.py path/to/your/script.docx
```

2. **提取角色设定**
```bash
python scripts/character_extractor.py output/parsed_script.json
```

3. **分析场景**
```bash
python scripts/scene_analyzer.py output/parsed_script.json
```

4. **生成分镜提示词**
```bash
python scripts/storyboard_generator.py output/parsed_script.json
```

5. **一致性校验**
```bash
python scripts/consistency_checker.py output/storyboard.json
```

6. **导出结果**
```bash
python scripts/export_utils.py output/storyboard.json --format markdown
```

## 完整工作流程

```
用户上传剧本 → 智能解析 → 角色提取 → 场景分析 → 分镜生成 → 一致性校验 → 多格式导出
```

### 1. 剧本智能解析
- 自动识别剧本格式（标准编剧格式/自由格式）
- 提取场次、场景描述、角色对白、动作指示
- NLP分析情绪曲线、节奏变化、画面密度
- 自动生成场次时长估算

### 2. 角色设定提取
- 基础外貌（年龄、性别、体型、五官特征）
- 发型发色、肤色
- 服装造型（支持多场次服装变化追踪）
- 角色气质/性格的视觉化表达
- 标志性道具/配饰

### 3. 场景设定分析
- 场景类型（INT./EXT.、具体地点）
- 空间结构、关键道具布置
- 光线设计（光源类型、方向、强度、色温）
- 色彩基调、视觉氛围
- 天气/时间/季节

### 4. 分镜提示词生成
- 镜头编号（场次-镜号）
- 景别（ECU/CU/MCU/MS/MLS/LS/ELS）
- 画面构图（三分法位置、视线引导）
- 角色动作、表情、站位
- 运镜方式
- 情绪氛围关键词
- 建议时长（秒）
- 转场方式

### 5. 一致性校验
- 角色跨镜头一致性控制
- 场景连续性检查
- 光影风格统一性校验

## 输出结构

```
一、项目元数据
   - 片名、集数、总时长、场次数

二、风格总设定
   - 画面风格、色彩体系、光影风格

三、角色设定库
   - JSON结构化数据 + 自然语言描述

四、场景设定库
   - JSON结构化数据 + 自然语言描述

五、完整分镜提示词
   - 按场次顺序排列

六、一致性参考表
   - 角色/场景一致性种子词
```

## 触发方式

当用户说以下关键词时自动触发本技能：
- "剧本转视频提示词"
- "拆解剧本生成分镜"
- "短剧转AI视频"
- "批量生成分镜提示词"
- "剧本可视化"

## 参考文档

- [角色设定模板](references/character_template.md)
- [场景设定模板](references/scene_template.md)
- [景别/运镜术语词典](references/shot_terminology.md)
- [情绪氛围关键词库](references/mood_keywords_library.md)
- [一致性控制指南](references/consistency_control.md)

## 许可证

MIT License
