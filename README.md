# 内容构建代理



一个用于撰写博客文章、LinkedIn 帖子和推文的内容写作代理，并可生成封面图片。

**这个示例演示了如何通过三个文件系统原语来定义一个代理：**
- **Memory** (`AGENTS.md`) – 持久上下文，如品牌语调和风格指南
- **Skills** (`skills/*/SKILL.md`) – 针对特定任务的工作流，按需加载
- **Subagents** (`subagents.yaml`) – 用于委派任务（如研究）的专用代理

`content_writer.py` 脚本展示了如何将它们组合成一个可运行的代理。

## 快速开始

```bash
# 设置 API 密钥
export ANTHROPIC_API_KEY="..."
export GOOGLE_API_KEY="..."      # 用于图像生成
export TAVILY_API_KEY="..."      # 用于网页搜索（可选）

# 运行（首次运行时 uv 会自动安装依赖）
cd content-writer-agent
uv run python content_writer.py "写一篇关于提示工程的博客文章"
```

**更多示例：**
```bash
uv run python content_writer.py "创建一篇关于 AI 代理的 LinkedIn 帖子"
uv run python content_writer.py "写一个关于编程未来的 Twitter 串文"
```

## 工作原理

该代理由磁盘上的文件进行配置，而不是通过代码配置：

```
content-writer-agent/
├── AGENTS.md                    # 品牌语调与风格指南
├── subagents.yaml               # 子代理定义
├── skills/
│   ├── blog-post/
│   │   └── SKILL.md             # 博客写作工作流
│   └── social-media/
│       └── SKILL.md             # 社交媒体工作流
└── content_writer.py            # 组合各部分（包含工具）
```

| 文件 | 用途 | 加载时机 |
|------|---------|-------------|
| `AGENTS.md` | 品牌语调、风格与写作标准 | 始终（系统提示词） |
| `subagents.yaml` | 研究及其他委派任务 | 始终（定义 `task` 工具） |
| `skills/*/SKILL.md` | 特定内容类型的工作流 | 按需 |

**技能里有什么？** 每个技能都会教代理一种特定工作流：
- **博客文章：** 结构（钩子 → 背景 → 主体内容 → CTA）、SEO 最佳实践、先研究后写作的方法
- **社交媒体：** 平台特定格式（LinkedIn 字数限制、Twitter 串文结构）、标签使用
- **图像生成：** 详细的提示词工程指南，并提供不同内容类型示例（技术帖子、公告、观点领导力）

## 架构

```python
agent = create_deep_agent(
    memory=["./AGENTS.md"],                        # ← 中间件加载到系统提示词
    skills=["./skills/"],                          # ← 中间件按需加载
    tools=[generate_cover, generate_social_image], # ← 图像生成工具
    subagents=load_subagents("./subagents.yaml"),  # ← 见下方说明
    backend=FilesystemBackend(root_dir="./"),
)
```

`memory` 和 `skills` 参数由 deepagents 中间件原生处理。工具在脚本中定义并直接传入。

**关于子代理的说明：** 与 `memory` 和 `skills` 不同，子代理必须在代码中定义。我们使用一个小型 `load_subagents()` 辅助函数将配置外置到 YAML。你也可以内联定义：

```python
subagents=[
    {
        "name": "researcher",
        "description": "在写作前研究主题……",
        "model": "anthropic:claude-haiku-4-5-20251001",
        "system_prompt": "你是一个研究助手……",
        "tools": [web_search],
    }
],
```

**流程：**
1. 代理接收任务 → 加载相关技能（blog-post 或 social-media）
2. 将研究委派给 `researcher` 子代理 → 保存到 `research/`
3. 按技能工作流撰写内容 → 保存到 `blogs/` 或 `linkedin/`
4. 使用 Gemini 生成封面图 → 与内容一并保存

## 输出

```
blogs/
└── prompt-engineering/
    ├── post.md       # 博客内容
    └── hero.png      # 生成的封面图

linkedin/
└── ai-agents/
    ├── post.md       # 帖子内容
    └── image.png     # 生成的图片

research/
└── prompt-engineering.md   # 研究笔记
```

## 自定义

**修改语调：** 编辑 `AGENTS.md` 以调整品牌语调和风格。

**新增内容类型：** 创建 `skills/<name>/SKILL.md`，并使用 YAML frontmatter：
```yaml
---
name: newsletter
description: 在撰写电子邮件简报时使用此技能
---
# 简报技能
...
```

**新增子代理：** 添加到 `subagents.yaml`：
```yaml
editor:
  description: 审阅并改进草稿内容
  model: anthropic:claude-haiku-4-5-20251001
  system_prompt: |
    你是一个编辑。请审阅内容并提出改进建议……
  tools: []
```

**新增工具：** 在 `content_writer.py` 中使用 `@tool` 装饰器定义，并加入 `tools=[]`。

## 安全说明

该代理具有文件系统访问权限，可在你的机器上读取、写入和删除文件。发布前请审查生成内容，并避免在包含敏感数据的目录中运行。

## 环境要求

- Python 3.11+
- `ANTHROPIC_API_KEY` - 用于主代理
- `GOOGLE_API_KEY` - 用于图像生成（通过 `gemini-2.5-flash-image` 使用 Gemini 的 [Imagen / "nano banana"](https://ai.google.dev/gemini-api/docs/image-generation)）
- `TAVILY_API_KEY` - 用于网页搜索（可选，无该键研究功能仍可运行）
