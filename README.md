# Pietro's Claude Code Skills

A collection of custom skills for [Claude Code](https://claude.ai/claude-code) - Anthropic's CLI for Claude.

## Skills Overview

### Content Creation
| Skill | Description |
|-------|-------------|
| `script-optimizer` | Optimize short-form video scripts for maximum retention and virality |
| `youtube-transcript` | Extract transcripts from YouTube videos |

### Academic Writing & Research
| Skill | Description |
|-------|-------------|
| `academic-paper-writer` | Draft economics papers with proper structure and academic style |
| `latex-tables` | Generate publication-ready regression tables in LaTeX |
| `latex-econ-model` | Write and typeset economic models in LaTeX with proper notation |
| `beamer-presentation` | Create academic presentations in Beamer with professional themes |
| `lit-review-assistant` | Search, summarize, and synthesize economics literature |
| `research-ideation` | Generate research questions from economic phenomena |

### Data Analysis
| Skill | Description |
|-------|-------------|
| `stata-regression` | Run regression analyses in Stata with publication-ready output tables |
| `stata-data-cleaning` | Clean and transform messy data in Stata with reproducible workflows |
| `r-econometrics` | Run IV, DiD, and RDD analyses in R with proper diagnostics |
| `python-panel-data` | Panel data analysis with Python using linearmodels and pandas |
| `api-data-fetcher` | Fetch economic data from FRED, World Bank, and other APIs |

### Visualization
| Skill | Description |
|-------|-------------|
| `econ-visualization` | Create publication-quality charts and graphs for economics papers |

### Theory & Modeling
| Skill | Description |
|-------|-------------|
| `general-equilibrium-model-builder` | Build and solve Walrasian general equilibrium models |
| `latex-econ-model` | Write and typeset economic models in LaTeX |

### Engineering
| Skill | Description |
|-------|-------------|
| `sdd` | Spec-Driven Development lifecycle for structured feature development |
| `code-simplifier` | Simplify and refactor complex code |
| `commit-push-pr` | Streamlined git workflow for commits, pushes, and PRs |
| `techdebt` | Identify and manage technical debt |

## Installation

1. Clone this repository:
```bash
git clone https://github.com/PietroValetto/pietro-claude-skills.git
```

2. Symlink skills to your Claude Code skills directory:
```bash
# Link all skills
for skill in pietro-claude-skills/*/; do
  ln -s "$(pwd)/$skill" ~/.claude/skills/$(basename "$skill")
done

# Or link individual skills
ln -s /path/to/pietro-claude-skills/script-optimizer ~/.claude/skills/script-optimizer
```

## Usage

Once installed, invoke skills in Claude Code using:
```
/skill-name
```

For example:
```
/script-optimizer

Here's my draft script: "Today I want to talk about..."
```

## Skill Structure

Each skill follows the standard Claude Code skill format:
```
skill-name/
├── SKILL.md          # Skill definition and instructions
└── scripts/          # Optional: supporting scripts
    └── *.py
```

## License

MIT
