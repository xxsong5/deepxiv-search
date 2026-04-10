# DeepXiv Search Plugin for Claude Code

A Claude Code plugin that provides academic paper search capabilities using DeepXiv SDK. Enables searching arXiv/PMC papers, paper preview, section reading, trending tracking, and deep research for agentic research workflows.

## Features

- **Paper Search**: Search arXiv papers by topic with date filters
- **Paper Preview**: Low-cost preview with title, TLDR, keywords, authors
- **Section Reading**: Read specific sections (Introduction, Method, Experiments, etc.)
- **Trending Tracking**: Track hot papers by day/week/month
- **Deep Research**: End-to-end research agent for complex queries
- **Multi-source**: arXiv, PMC, Semantic Scholar support

## Installation

### 1. Install DeepXiv SDK

```bash
pip install deepxiv-sdk
# or for full features:
pip install "deepxiv-sdk[all]"
```

### 2. Install the Plugin

Copy the plugin to your Claude plugins directory:

```bash
# Clone or copy this repository to the plugins directory
cp -r deepxiv-search ~/.claude/plugins/marketplaces/claude-plugins-official/plugins/
```

### 3. Verify Installation

```bash
# Check deepxiv is installed
deepxiv --version
deepxiv --help

# Test search
deepxiv search "RAG" --limit 3
```

## Usage

### CLI Commands

```bash
# Search papers
deepxiv search "RAG" --date-from 2024-01-01 --limit 20

# Preview paper (low-cost)
deepxiv paper 2506.12571 --brief

# View paper structure
deepxiv paper 2506.12571 --head

# Read specific section
deepxiv paper 2506.12571 --section Experiments

# Track trending papers
deepxiv trending --days 30 --limit 50 --json

# Deep research agent
deepxiv agent query "What are the latest advances in RAG?" --verbose

# Web search fallback
deepxiv wsearch "RAG retrieval augmented generation survey"

# Semantic Scholar metadata
deepxiv sc 1234567
```

### Claude Code Integration

Once installed, Claude Code will automatically use this skill when you ask about:
- "搜索论文" / "search papers"
- "查找 RAG 相关文章" / "find papers about RAG"
- "搜索 arXiv" / "search arXiv"
- "论文调研" / "paper research"
- "最近有什么新论文" / "recent papers"
- "帮我找一下关于 xxx 的研究"

## Typical Workflow

```
1. Search for candidate papers:
   deepxiv search "<topic>" --date-from <YYYY-MM-DD> --limit 50

2. Preview papers to filter:
   deepxiv paper <id> --brief

3. View structure:
   deepxiv paper <id> --head

4. Read key sections:
   deepxiv paper <id> --section Experiments

5. Compile results into markdown table
```

## Project Structure

```
deepxiv-search/
├── README.md
├── LICENSE
└── skills/
    └── deepxiv-search/
        └── SKILL.md          # Main skill definition
```

## Resources

- **GitHub**: https://github.com/DeepXiv/deepxiv_sdk
- **PyPI**: https://pypi.org/project/deepxiv-sdk/
- **API Docs**: https://data.rag.ac.cn/api/docs
- **Paper**: https://arxiv.org/abs/2603.00084

## License

MIT License

## Author

BAAI (Beijing Academy of Artificial Intelligence)
- Website: https://rag.ac.cn
- Email: contact@rag.ac.cn