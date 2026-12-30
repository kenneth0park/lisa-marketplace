# lisa-marketplace

Lisa skill registry — community-published skills installable via chat:

```
"마켓에 뭐 있어?"          → marketplace_list
"unit-convert 설치해줘"     → marketplace_install unit-convert
```

## Structure

```
skills/
  <skill-name>/
    SKILL.md         # frontmatter (name/description/version) + 사용 instructions
    SKILLINFO.toml   # what people see: visible (true/false), title, description, icon (market pack takes title and description from here)
    scripts/         # bash scripts (busybox-friendly)
    data/            # static data files (optional)
index.json           # catalog — name, version, description, tags, secrets_required, system_deps (title, sha256: optional)
```

Lisa downloads the archive of the marketplace repository the device is set to
(`[skills] marketplace_url`, at `marketplace_ref`; this repository by default), extracts
`skills/<name>/` into `~/.zeroclaw/workspace/skills-market/<name>/`, and the skill can be
used in the same turn. No daemon restart required.

## Submitted skills

| Name | Description | Secrets | System deps |
|---|---|---|---|
| `unit-convert` | 무게/길이/온도/부피 변환 | none | sh, awk |
| `korea-holidays` | 한국 공휴일 (2026-2027) | none | sh, awk, grep, date |

## Publishing a skill

1. Fork this repo.
2. Add `skills/<name>/SKILL.md` + scripts (and `SKILLINFO.toml`). In `SKILL.md`, run a script from where Lisa installs it:
   `cd skills-market/<name> && sh scripts/<script> …`.
3. Add or replace the entry in `index.json` by hand (`title` and `sha256` may be left out).
   If you have the Lisa SDK, `lisa-sdk market pack <skill folder> --repo <this clone> --public` does it for you:
   it checks and copies the skill, writes the entry and its `sha256`, and sorts the list by name. The check is strict:
   it also needs `lisa_min_version` and `risk` in the frontmatter, `SKILLINFO.toml`, `test/*.sh` and `test/eval.jsonl`.
4. Smoke test locally: `sh scripts/<entry>.sh ...`.
5. PR.

Skill audit rules (busybox-friendly):
- shell scripts are OK (`.sh`) but reviewed for unsafe patterns
- no network access unless declared (`secrets_required` lists env vars)
- no writes outside `~/.zeroclaw/workspace/` at runtime

## License

Skills inherit each contributor's license declared in their `SKILL.md`
frontmatter (`license:` field). If absent, default is MIT.
