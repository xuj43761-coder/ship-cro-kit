![ship-cro-kit Agent Skills for Landing Page CRO & Technical SEO](assets/cover.png)

# Ship CRO Lite

Audit a landing page for conversion friction, mobile usability and on-page SEO with one Agent Skill. The audit produces an 18-check evidence table and up to three patches you can apply to static HTML, Next.js or Astro pages.

## Install in 10 seconds

Download or clone this repository. From **your website project's root directory**, set `SRC` to the downloaded repository's path. On macOS or Linux, this installs the free skill in Claude Code. Replace `DEST` using the table for your agent.

```sh
SRC="/path/to/ship-cro-kit"
DEST=".claude/skills"
mkdir -p "$DEST" && cp -Rn "$SRC/skills/landing-cro-audit" "$DEST/"
```

On Windows, copy the entire `landing-cro-audit` folder in File Explorer into the destination below. Keep the checklist alongside `SKILL.md`. If you already have a skill of that name, check which edition you want before replacing it.

| Agent | Destination | Run |
| --- | --- | --- |
| Claude Code | `.claude/skills/` in the project | Start Claude Code in the project and enter `/landing-cro-audit` with the route |
| Cursor | `.cursor/skills/` in the project | Reopen the project and select the skill from Agent's slash menu or request it by name and path |
| OpenClaw | `skills/` in the active agent workspace | Start a fresh agent session and ask for the skill by name. Use a project path accessible to that agent |

Try: “Use landing-cro-audit on my homepage for studio owners who want to send quotes. Return the 18 checks and three suggested patches. Leave files as they are.” To implement the patches, ask for the changes after reviewing them.

## Before and after at 390 px

| Generic page | Revised page |
| --- | --- |
| [Open before HTML](examples/before-generic-ai-page.html) | [Open after HTML](examples/after-ship-cro-page.html) |
| ![Generic purple page with abstract headlines and unclear button](examples/before-390.png) | ![Northline page with concrete quote promise and sample quote](examples/after-390.png) |

Download the HTML files and open them locally. The fictional Northline example replaces broad promises and a broken CTA with a studio-specific workflow, a linked sample quote and descriptive metadata. The revised page has no external asset requests. Its canonical and social image are left for live deployment. These examples demonstrate implementation changes. Conversion impact would require traffic and measurement.

## Free vs Pro

| Feature | Lite · free, MIT | Pro · $29 one-time |
| --- | --- | --- |
| Landing page audit | 18 checks, up to three patches | 36 checks including accessibility and launch verification |
| Hero and pricing | Review | 8 hero layouts, design tokens, billing toggle and FAQ guidance |
| Technical SEO | Basic metadata review | Launch workflow and zero-dependency Node HTML checker |
| Launch copy | — | Product Hunt, Hacker News, X and Reddit draft workflows |
| Mobile performance | 390 px review | Responsive and Core Web Vitals workflow |
| License | MIT | Commercial single-seat |

## Upgrade to Pro

👉 [**Get the Full 6-Skill Pro Suite ($29 one-time · USDT/USDC or Card Early-Access Waitlist)**](https://xuj43761-coder.github.io/ship-cro-kit/?utm_source=github&utm_medium=readme)

[Claude Code Skills](https://code.claude.com/docs/en/skills) · [Cursor Skills announcement](https://forum.cursor.com/t/cursor-2-4-skills/149402) · [OpenClaw Skills](https://docs.openclaw.ai/tools/skills)


## One-Line Install (Claude Code / Cursor / Codex / Antigravity)

```bash
npx skills add xuj43761-coder/ship-cro-kit
```

