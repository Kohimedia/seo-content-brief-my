# SEO Content Brief (Malaysia)

Creates SEO content briefs for Malaysian BM and English searches, covering intent, clusters, outline, and schema.

## What it does

Malaysian teams often publish SEO content without a brief: someone picks a keyword, writes what feels
right, and the page answers a different question. This skill produces the **brief**, not the article:
target query and intent, keyword clusters, a SERP read, an outline, questions to answer, entities and
schema, internal links, and success measures.

## When to use

**Use when:**
- A page or article needs a plan before writing.
- A keyword needs to be turned into an outline that matches intent.
- Existing content must be refreshed around a clearer query.
- A BM or English cluster for Malaysia must be mapped.

**Do not use when:**
- The user wants the finished page. Use `landing-page-copy` or a writing skill.
- The problem is crawl, index, or metadata. Use `technical-seo-audit`.
- The task is a full site conversion review. Use `website-audit`.
- The user wants keyword volumes invented to look complete. Refuse; require a tool.

Trigger phrases: "SEO brief", "content brief for this keyword", "outline for ranking in Malaysia",
"keyword plan for BM".

## Works with

Claude Code, OpenAI Codex, OpenCode, and any Agent Skills-compatible tool.

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

| Tool | User-level install | Project-level install |
|---|---|---|
| Claude Code | `~/.claude/skills/seo-content-brief-my` | `.claude/skills/seo-content-brief-my` |
| OpenAI Codex | `~/.agents/skills/seo-content-brief-my` | `.agents/skills/seo-content-brief-my` |
| OpenCode | `~/.config/opencode/skills/seo-content-brief-my` | `.opencode/skills/seo-content-brief-my` |
| Other Agent Skills tools | your tool's skills directory | your project's skills directory |

### Claude Code

```bash
git clone https://github.com/Kohimedia/seo-content-brief-my.git ~/.claude/skills/seo-content-brief-my
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/seo-content-brief-my.git ~/.agents/skills/seo-content-brief-my
```

Older Codex builds read `~/.codex/skills/seo-content-brief-my` instead. If Codex does not
detect the skill, enable skills in `~/.codex/config.toml`:

```toml
[features]
skills = true
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/seo-content-brief-my.git ~/.config/opencode/skills/seo-content-brief-my
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

```
## Target Query & Intent
## Keyword Clusters       [cluster, query, intent, source]
## SERP Notes             [what ranks, gaps]
## Outline                [H1, H2, H3]
## Questions to Answer    [questions, FAQ]
## Entities & Schema      [terms, schema]
## Internal Links         [source page to target]
## Success Measures       [metric vs goal]
```

Worked example (fictional): **Kilat POS**, a fictional Malaysian retail software business. Primary
query (BM): "sistem POS untuk kedai". Intent: commercial, local. The brief clusters "sistem POS kedai
runcit", "app POS Malaysia", and "harga sistem POS" separately, notes volume is unverified without a
tool, and outlines H2s for what a POS does, who it suits, setup, and an FAQ. It suggests
`SoftwareApplication` schema and an internal link from pricing. No search-volume figure is printed.
This is illustrative for a fictional business.

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 9/10 cases (mean score 90.8) on 2026-12-06.

## Regional notes

Malaysia-first. Plan for Malaysian search behaviour, RM, local locations, and the BM/English mix; use
natural business BM, not textbook, and keep technical terms in English where users do. Do not invent
numbers: no search volumes, difficulty scores, or traffic estimates without a real tool and a
source. Do not present demo content as a real outcome or use a fake testimonial. Respect Google's
guidance on helpful, people-first content rather than padding for a keyword.

**Portability notes (SEA):** language mix, competitors, and local terms differ by country. Keep the
method; re-check the local SERP.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
