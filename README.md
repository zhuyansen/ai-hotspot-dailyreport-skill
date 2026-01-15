# 🔥 AI Hotspot Daily Report - Claude Skill

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Code](https://img.shields.io/badge/Claude-Skill-5A67D8)](https://claude.ai)
[![TDD](https://img.shields.io/badge/Methodology-TDD-green)](docs/TDD-COMPLETION-REPORT.md)

> **A production-ready Claude Code skill for automated AI hotspot collection, analysis, and professional visualization.**

This skill enables Claude to automatically collect AI news from multiple sources (Reddit, YouTube), analyze them with Claude AI, generate structured Obsidian reports, and create professional images using ModelScope API with Intelligent Prompt Generator principles.

[English](#english) | [中文](#chinese)

---

## English

### ✨ Features

- 🤖 **Automated Data Collection**: Collect 200+ AI hotspots from Reddit & YouTube via RSS feeds
- 🧠 **AI-Powered Analysis**: Claude API generates Chinese summaries, key points, sentiment analysis
- 📊 **Structured Reports**: Generate Obsidian-formatted markdown with proper categorization
- 🎨 **Professional Visuals**: Create 10 high-quality images using Intelligent Prompt Generator v2.0
- ⚡ **100% Automation**: Complete workflow runs in ~15 minutes with 2 commands
- ✅ **TDD-Tested**: Built using Test-Driven Development methodology with verified baseline

### 🎯 What This Skill Does

**For Claude agents**: Provides step-by-step workflow guidance to prevent common mistakes like:
- ❌ Writing content manually instead of collecting real data
- ❌ Creating image prompts instead of generating actual images
- ❌ Inventing AI trends instead of using community discussions
- ❌ Skipping automation scripts and doing manual work

**For users**: Enables fully automated daily AI news digest with professional visuals.

### 📦 What You Get

Running this skill produces:

```
Obsidian Vault/AI-Hotspots/Daily/
├── 2026-01-15.md                          # Complete report (~4000 lines, 241 items)
├── 2026-01-15-Top10总结.md                # Top 10 highlights with images
├── 🎉-完成报告-2026-01-15.md              # Completion report
├── 🎨-增强版图片生成报告-2026-01-15.md    # Image generation report
└── images/2026-01-15/
    ├── top01_2026-01-15_enhanced.jpg      # 10 professional images
    ├── ...
    └── top10_2026-01-15_enhanced.jpg
```

### 🚀 Quick Start

#### Prerequisites

- Claude Code CLI installed
- Python 3.8+ with virtual environment
- API Keys:
  - Anthropic API Key (for Claude AI analysis)
  - ModelScope API Key (for image generation)
- [ai-hotspot-collector](https://github.com/yourusername/ai-hotspot-collector) project cloned

#### Installation

1. **Install the skill**:
```bash
# Create skill directory
mkdir -p ~/.claude/skills/ai-hotspot-dailyreport

# Copy skill file
cp skill/SKILL.md ~/.claude/skills/ai-hotspot-dailyreport/
```

2. **Set up the collector project** (see [INSTALLATION.md](docs/INSTALLATION.md) for details):
```bash
cd /path/to/ai-hotspot-collector
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

3. **Configure API keys** in `config/.env`:
```bash
ANTHROPIC_API_KEY=your_key_here
MODELSCOPE_API_KEY=your_key_here
```

#### Usage

In Claude Code, simply ask:
```
请使用 ai-hotspot-dailyreport skill 生成今天的日报
```

Or in English:
```
Use the ai-hotspot-dailyreport skill to generate today's report
```

Claude will automatically:
1. ✅ Activate virtual environment
2. ✅ Run data collection (`python3 main.py --hours 24`)
3. ✅ Generate professional images (`python3 generate_enhanced_top10.py`)
4. ✅ Create Obsidian documents with embedded images

**Total time**: ~15 minutes

See [USAGE.md](docs/USAGE.md) for detailed usage instructions.

### 📊 Performance Metrics

| Metric | Target | Achieved |
|--------|--------|----------|
| Data Collection | >100 items | **241 items** ✅ |
| Image Generation Success | >90% | **100%** (10/10) ✅ |
| Workflow Automation | Full | **2 commands** ✅ |
| Total Time | <20 min | **~15 min** ✅ |
| Baseline Improvement | >80% | **100%** behavioral change ✅ |

### 🎨 Image Quality

All images generated using **Intelligent Prompt Generator v2.0** principles:

- ✅ **Complete Structure**: Subject + Visual Elements + Color Scheme + Lighting + Mood + Technical Specs
- ✅ **Semantic Consistency**: Unified style across all elements
- ✅ **Visual Clarity**: Specific descriptions (not abstract concepts)
- ✅ **Bilingual Prompts**: Chinese theme + English detailed description

**Example**:
```
中文主题：NVIDIA端到端测试时训练技术，实时更新模型权重...

English Description: AI neural network visualization, interconnected nodes,
glowing connections, deep blue to purple gradient, cyan highlights,
soft glow from nodes, futuristic atmosphere, 16:9 composition,
8k quality, professional render
```

### 📖 Documentation

- [INSTALLATION.md](docs/INSTALLATION.md) - Detailed setup instructions
- [USAGE.md](docs/USAGE.md) - Usage guide and workflow
- [TDD-COMPLETION-REPORT.md](docs/TDD-COMPLETION-REPORT.md) - TDD methodology and testing results
- [BASELINE-ANALYSIS.md](docs/BASELINE-ANALYSIS.md) - RED phase baseline test
- [GREEN-PHASE-RESULTS.md](docs/GREEN-PHASE-RESULTS.md) - GREEN phase verification

### 🧪 TDD Methodology

This skill was built using strict Test-Driven Development:

**RED Phase** ❌: Agent WITHOUT skill made critical mistakes
- Invented content instead of collecting real data
- Created 6 wrong documents
- Only wrote image prompts (no actual images)

**GREEN Phase** ✅: Agent WITH skill performed correctly
- Used real collected data (241 items)
- Generated 10 actual JPG images (100% success)
- Followed correct document structure

**REFACTOR Phase** 🔧: Closed loopholes
- Added "When to Skip Steps" guidance
- Strengthened red flags section
- Documented all baseline failures

See [TDD-COMPLETION-REPORT.md](docs/TDD-COMPLETION-REPORT.md) for full details.

### 🤝 Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Follow the existing skill structure
4. Add tests if applicable
5. Submit a pull request

### 📄 License

MIT License - see [LICENSE](LICENSE) file for details.

### 🙏 Acknowledgments

- Built with [Claude Code](https://claude.ai/claude-code)
- Tested using `superpowers:writing-skills` TDD methodology
- Image generation powered by [ModelScope](https://modelscope.cn)
- AI analysis powered by [Anthropic Claude](https://anthropic.com)

### 📞 Support

- 📖 [Documentation](docs/)
- 🐛 [Issues](https://github.com/yourusername/ai-hotspot-dailyreport-skill/issues)
- 💬 [Discussions](https://github.com/yourusername/ai-hotspot-dailyreport-skill/discussions)

---

## Chinese

<a name="chinese"></a>

### ✨ 功能特性

- 🤖 **自动数据收集**: 从 Reddit 和 YouTube 通过 RSS 收集 200+ AI 热点
- 🧠 **AI 智能分析**: Claude API 生成中文摘要、关键点、情感分析
- 📊 **结构化报告**: 生成 Obsidian 格式的 Markdown 文档，带分类
- 🎨 **专业配图**: 使用 Intelligent Prompt Generator v2.0 生成 10 张高质量图片
- ⚡ **100% 自动化**: 完整工作流 2 条命令，~15 分钟完成
- ✅ **TDD 测试**: 使用测试驱动开发方法构建，经过基线验证

### 🎯 这个 Skill 做什么

**对 Claude 代理**: 提供分步工作流指导，防止常见错误：
- ❌ 手动编写内容而不是收集真实数据
- ❌ 创建图片提示词而不是生成实际图片
- ❌ 编造 AI 趋势而不是使用社区讨论
- ❌ 跳过自动化脚本，进行手动工作

**对用户**: 实现完全自动化的每日 AI 新闻摘要，配备专业配图。

### 📦 生成内容

运行此 skill 会生成：

```
Obsidian Vault/AI-Hotspots/Daily/
├── 2026-01-15.md                          # 完整报告（~4000行，241条）
├── 2026-01-15-Top10总结.md                # Top 10 亮点（含图片）
├── 🎉-完成报告-2026-01-15.md              # 完成报告
├── 🎨-增强版图片生成报告-2026-01-15.md    # 图片生成报告
└── images/2026-01-15/
    ├── top01_2026-01-15_enhanced.jpg      # 10张专业图片
    ├── ...
    └── top10_2026-01-15_enhanced.jpg
```

### 🚀 快速开始

#### 前置条件

- 已安装 Claude Code CLI
- Python 3.8+ 和虚拟环境
- API 密钥：
  - Anthropic API Key（用于 Claude AI 分析）
  - ModelScope API Key（用于图片生成）
- 克隆 [ai-hotspot-collector](https://github.com/yourusername/ai-hotspot-collector) 项目

#### 安装

1. **安装 skill**:
```bash
# 创建 skill 目录
mkdir -p ~/.claude/skills/ai-hotspot-dailyreport

# 复制 skill 文件
cp skill/SKILL.md ~/.claude/skills/ai-hotspot-dailyreport/
```

2. **设置收集器项目**（详见 [INSTALLATION.md](docs/INSTALLATION.md)）:
```bash
cd /path/to/ai-hotspot-collector
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

3. **配置 API 密钥** 在 `config/.env` 中：
```bash
ANTHROPIC_API_KEY=your_key_here
MODELSCOPE_API_KEY=your_key_here
```

#### 使用方法

在 Claude Code 中，简单地询问：
```
请使用 ai-hotspot-dailyreport skill 生成今天的日报
```

Claude 会自动：
1. ✅ 激活虚拟环境
2. ✅ 运行数据收集（`python3 main.py --hours 24`）
3. ✅ 生成专业配图（`python3 generate_enhanced_top10.py`）
4. ✅ 创建嵌入图片的 Obsidian 文档

**总耗时**: ~15 分钟

详见 [USAGE.md](docs/USAGE.md) 获取详细使用说明。

### 📊 性能指标

| 指标 | 目标 | 实现 |
|------|------|------|
| 数据收集 | >100条 | **241条** ✅ |
| 图片生成成功率 | >90% | **100%** (10/10) ✅ |
| 工作流自动化 | 完全 | **2条命令** ✅ |
| 总耗时 | <20分钟 | **~15分钟** ✅ |
| 基线改进 | >80% | **100%** 行为改变 ✅ |

### 🎨 图片质量

所有图片使用 **Intelligent Prompt Generator v2.0** 原则生成：

- ✅ **结构完整**: 主体 + 视觉元素 + 配色方案 + 光影 + 氛围 + 技术规格
- ✅ **语义一致**: 所有元素风格统一
- ✅ **视觉清晰**: 具体描述（非抽象概念）
- ✅ **双语提示词**: 中文主题 + 英文详细描述

**示例**:
```
中文主题：NVIDIA端到端测试时训练技术，实时更新模型权重...

English Description: AI neural network visualization, interconnected nodes,
glowing connections, deep blue to purple gradient, cyan highlights,
soft glow from nodes, futuristic atmosphere, 16:9 composition,
8k quality, professional render
```

### 📖 文档

- [INSTALLATION.md](docs/INSTALLATION.md) - 详细安装说明
- [USAGE.md](docs/USAGE.md) - 使用指南和工作流
- [TDD-COMPLETION-REPORT.md](docs/TDD-COMPLETION-REPORT.md) - TDD 方法论和测试结果
- [BASELINE-ANALYSIS.md](docs/BASELINE-ANALYSIS.md) - RED 阶段基线测试
- [GREEN-PHASE-RESULTS.md](docs/GREEN-PHASE-RESULTS.md) - GREEN 阶段验证

### 🧪 TDD 方法论

此 skill 使用严格的测试驱动开发构建：

**RED 阶段** ❌: 没有 skill 的代理犯了严重错误
- 编造内容而不是收集真实数据
- 创建了 6 个错误的文档
- 只写了图片提示词（没有实际图片）

**GREEN 阶段** ✅: 有 skill 的代理正确执行
- 使用真实收集的数据（241条）
- 生成了 10 张实际的 JPG 图片（100% 成功）
- 遵循正确的文档结构

**REFACTOR 阶段** 🔧: 堵住漏洞
- 添加了"何时跳过步骤"指导
- 加强了红色警告部分
- 记录了所有基线失败

详见 [TDD-COMPLETION-REPORT.md](docs/TDD-COMPLETION-REPORT.md)。

### 🤝 贡献

欢迎贡献！请：

1. Fork 仓库
2. 创建功能分支
3. 遵循现有的 skill 结构
4. 如适用，添加测试
5. 提交 pull request

### 📄 许可证

MIT License - 详见 [LICENSE](LICENSE) 文件。

### 🙏 致谢

- 使用 [Claude Code](https://claude.ai/claude-code) 构建
- 使用 `superpowers:writing-skills` TDD 方法论测试
- 图片生成由 [ModelScope](https://modelscope.cn) 提供支持
- AI 分析由 [Anthropic Claude](https://anthropic.com) 提供支持

### 📞 支持

- 📖 [文档](docs/)
- 🐛 [问题](https://github.com/yourusername/ai-hotspot-dailyreport-skill/issues)
- 💬 [讨论](https://github.com/yourusername/ai-hotspot-dailyreport-skill/discussions)

---

**Star ⭐ this repo if you find it helpful!**
