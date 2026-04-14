# Oral Coach

A Claude Code skill that turns everyday Chinese into idiomatic spoken English.

把中文日常表达变成地道英文口语。三档语气（casual / neutral / formal），一句话语境说明，自动存入本地口语手册。

## Install

```bash
# In Claude Code
/install-skill wyyyyn/oral-coach-skill
```

Or manually: copy the `skills/oral-coach/` folder to `~/.claude/skills/`.

## Usage

```
/oral 我突然想起来一件事
```

Output:

```
「我突然想起来一件事」

casual    Oh, that reminds me —
neutral   Something just came to mind.
formal    I've just recalled something.

聊天中自然转换话题时用。casual 版最常见，适合朋友间。
```

You can also trigger it naturally:

- "这个英文怎么说"
- "怎么用英语表达 XXX"
- Any Chinese text you want to convert to spoken English

## Handbook

Every expression is automatically saved to a local markdown file. On first use, the skill asks where you want to store it. You can also pre-configure in your `CLAUDE.md`:

```
oral-coach handbook: ~/oral-handbook.md
```

The handbook is organized by date, making it easy to review and build your vocabulary over time.

## Features

- **Idiomatic**: Native speaker expressions, not textbook translations
- **Three registers**: casual (friends), neutral (colleagues), formal (professional)
- **Context notes**: When to use each, with whom, regional differences (British vs American)
- **Auto-save**: Every expression appended to your local handbook
- **Batch input**: Give multiple Chinese phrases, each processed separately

## License

MIT
