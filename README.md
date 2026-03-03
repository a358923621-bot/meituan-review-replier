# Meituan Review Replier Skill / 美团评价回复助手技能

A Claude skill for automated review response system on Meituan/Dianping business platform.

适用于美团/点评商家平台的 Claude 评价回复自动化技能。

---

## 概述 / Overview

This skill helps Claude generate professional, context-appropriate responses to customer reviews on Meituan (ecom.meituan.com).

本技能帮助 Claude 在美团平台生成专业、得体的顾客评价回复。

### 支持的回复风格 / Supported Response Styles

| 风格 Style | 适用场景 Use Case | 描述 Description |
|-----------|-----------------|----------------|
| **暖心姐姐风** | 好评 (4-5星) | 友好、热情、亲切 |
| **真诚解决问题风** | 差评/中评 (0.5-3.5星) | 诚恳、道歉、提供解决方案 |

---

## 功能特性 / Features

- ✅ **智能风格选择** / Automatic style selection based on review rating
- ✅ **渐进式时间筛选** / Progressive time filtering (7 days → 30 days)
- ✅ **多门店支持** / Multi-store support
- ✅ **模板化回复生成** / Template-based response generation
- ✅ **表格化总结报告** / Summary report in table format

---

## 安装 / Installation

### Claude Code

```bash
# 将此技能添加到 Claude Code 技能目录
# Add this skill to your Claude Code skills directory
cp -r SKILL.md ~/.claude/skills/meituan-review-replier/
cp -r references/ ~/.claude/skills/meituan-review-replier/
```

### Claude.ai

1. Go to Claude.ai → Settings → Skills / 进入 Claude.ai → 设置 → 技能
2. Upload this skill folder / 上传此技能文件夹
3. Activate the skill / 激活技能

---

## 使用方法 / Usage

### English

When using Claude, simply mention:

> "Use the meituan-review-replier skill to respond to this review..."

Or when context is clear:

> "Reply to this Meituan review..."

### 中文

使用 Claude 时，只需说：

> "使用 meituan-review-replier 技能回复这条评价..."

或语境明确时：

> "回复这条美团评价..."

---

## 文件结构 / File Structure

```
meituan-review-replier/
├── SKILL.md              # 主技能文件 / Main skill file
├── README.md             # 本文件 / This file
├── LICENSE.txt           # Apache 2.0 开源协议
└── references/
    ├── styles.md         # 响应风格指南和模板 / Response style guides
    └── workflow.md       # 详细工作流程说明 / Detailed workflow
```

---

## 回复示例 / Response Examples

### 暖心姐姐风 / Warm Sister Style (好评/Positive)

```
亲爱的，太开心看到你喜欢我们家的[菜品名]啦！谢谢你的认可😊~

我们家的[特色]都是坚持现炒现做的，这样才能保持最佳的口感和味道。

期待你的下次光临，记得跟店员说多加点[小菜/米饭]，姐姐偷偷给你多加一勺😉
```

### 真诚解决问题风 / Sincere Problem-Solving Style (差评/Negative)

```
非常扎心，但也非常感谢您的直言不讳。

看到您对菜品质量的反馈，我们心里很难受。每一道菜都应该以最好的状态呈现给客人，这次明显没有达到标准。

希望能有个机会，邀请您再次到店免费体验一次，让我们把坏事变好事！
```

---

## 关键链接 / Key URLs

| 用途 Purpose | 链接 URL |
|-------------|----------|
| 美团商家后台登录 / Meituan Business Login | https://ecom.meituan.com/meishi |
| 评价管理 / Review Management | https://ecom.meituan.com/emis/evaluation/poi |

---

## 工作流程 / Workflow

1. 打开评价管理页面 / Open review management page
2. 筛选未回复评价 / Filter unreplied reviews
3. 先查看"近7天" / Check "近7天" (7 days) first
4. 如无评价，询问是否查看"近30天" / If none, ask about "近30天" (30 days)
5. 检查多门店 / Check multiple stores
6. 根据评分选择回复风格 / Select style based on rating
7. 生成回复并提交 / Generate and submit response
8. 输出总结报告 / Output summary report

---

## 开源协议 / License

Apache License 2.0 - see [LICENSE.txt](LICENSE.txt) for details.

---

## 贡献 / Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

欢迎贡献！请随时提交 Pull Request。
