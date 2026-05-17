# toeic

A Claude Code skill that's a **short alias** for [`anki-toeic-add`](https://github.com/momobacon-wq/claude-skill-anki-toeic-add). Lets you type `/toeic <英文單字>` instead of `/anki-toeic-add <英文單字>` to add vocab cards to your Anki TOEIC deck.

## Why a separate alias skill?

In Claude Code, the slash command name is determined by the **skill folder name**, not the `name:` field in SKILL.md frontmatter. The full implementation lives at `~/.claude/skills/anki-toeic-add/` so its slash command is `/anki-toeic-add`. To get the shorter `/toeic`, this thin alias folder exists alongside it, instructing Claude to read and execute the full `anki-toeic-add` SKILL.md with the same arguments.

All actual logic — content generation, Ava mp3 generation via edge-tts, AnkiConnect API calls — lives in `anki-toeic-add`. This alias has no scripts of its own.

## Install

```powershell
git clone https://github.com/momobacon-wq/claude-skill-toeic.git "$env:USERPROFILE\.claude\skills\toeic"
```

You also need [`claude-skill-anki-toeic-add`](https://github.com/momobacon-wq/claude-skill-anki-toeic-add) installed at `~/.claude/skills/anki-toeic-add/` for the alias to delegate to.

## Usage

In Claude Code:

```
/toeic ubiquitous
/toeic diligent, resilient, procrastinate
/toeic 把 mitigate, advocate 加進去
/toeic <貼一段英文文章>     <-- 會幫你挑出 5-10 個 TOEIC 等級的生字
```

The skill auto-generates Chinese meaning, KK IPA, part of speech, etymology (字根字首), example sentences, optional pronunciation tips, and a high-quality English audio mp3 (Microsoft Azure Neural Voice "Ava" via edge-tts).

## License

MIT — see [LICENSE](LICENSE).
