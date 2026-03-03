# Meituan Review Replier Skill

A Claude skill for automated review response system on Meituan/Dianping business platform.

## Overview

This skill helps Claude generate professional, context-appropriate responses to customer reviews on Meituan (ecom.meituan.com). It supports:

- **Warm "Sister" Style** - For positive reviews (4-5 stars)
- **Sincere Problem-Solving Style** - For negative/mixed reviews (0.5-3.5 stars)

## Features

- Automatic style selection based on review rating
- Progressive time filtering (7 days → 30 days)
- Multi-store support
- Template-based response generation
- Summary report in table format

## Installation

### Claude Code

```bash
# Add this skill to your Claude Code skills directory
cp -r SKILL.md ~/.claude/skills/meituan-review-replier/
cp -r references/ ~/.claude/skills/meituan-review-replier/
```

### Claude.ai

1. Go to Claude.ai → Settings → Skills
2. Upload this skill folder
3. Activate the skill

## Usage

When using Claude, simply mention:

> "Use the meituan-review-replier skill to respond to this review..."

Or when context is clear:

> "Reply to this Meituan review..."

## File Structure

```
meituan-review-replier/
├── SKILL.md              # Main skill file
├── README.md             # This file
├── LICENSE.txt           # Apache 2.0 License
└── references/
    ├── styles.md         # Response style guides and templates
    └── workflow.md       # Detailed workflow instructions
```

## Response Styles

### Warm Sister Style (Positive Reviews)

```
亲爱的，太开心看到你喜欢我们家的[菜品名]啦！谢谢你的认可😊~

我们家的[特色]都是坚持现炒现做的，这样才能保持最佳的口感和味道。

期待你的下次光临，记得跟店员说多加点[小菜/米饭]，姐姐偷偷给你多加一勺😉
```

### Sincere Problem-Solving Style (Negative Reviews)

```
非常扎心，但也非常感谢您的直言不讳。

看到您对菜品质量的反馈，我们心里很难受。每一道菜都应该以最好的状态呈现给客人，这次明显没有达到标准。

希望能有个机会，邀请您再次到店免费体验一次，让我们把坏事变好事！
```

## Key URLs

- [Meituan Business Login](https://ecom.meituan.com/meishi)
- [Review Management](https://ecom.meituan.com/emis/evaluation/poi)

## License

Apache License 2.0 - see [LICENSE.txt](LICENSE.txt) for details.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
