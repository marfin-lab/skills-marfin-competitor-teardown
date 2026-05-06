---
name: marfin-competitor-teardown
description: "Use this skill when the user wants a structured public teardown of a competitor. Triggers include: 'analisa esse competidor', 'teardown da <empresa>', 'estuda esse concorrente', 'breaks down <competitor>', 'me dá um relatório do <X>', user pastes a competitor URL and asks for analysis. The skill extracts positioning, pricing, claims, attacked segment and obvious gaps using ONLY public sources (site, LinkedIn, blog, social), no paid tools. Output is a 1-pager markdown ready to paste into Notion. Do NOT use this skill for full competitive intelligence with traffic/funding data (needs paid tools), feature parity matrices alone (use marfin-feature-matrix), or pitch deck competition slides (different format)."
license: MIT
version: 1.0.0
author: Marfin Co.
requires_mcp: []
optional_mcps:
  - name: Web Search (Claude built-in)
    why: "fetches the live site, /pricing, /about, blog, and LinkedIn — without it the teardown becomes guesswork"
  - name: Filesystem
    why: "saves the teardown to disk as a dated .md file"
---

# Marfin Competitor Teardown

## What this skill does

Builds a structured public teardown of one competitor across 5 dimensions:

1. Positioning (one-line, who is it for, what they promise)
2. Pricing (full table, plans, discounts, claims)
3. Claims (literal quotes from the landing vs what is verifiable)
4. Attacked segment (ads, content, persona of testimonials)
5. Gaps (3 things they do not have that you can attack)

Uses ONLY public sources: live site, /pricing, /about, blog, LinkedIn company page, X/Twitter, recent press. No paid tools (no SimilarWeb, no Crunchbase, no Apollo).

## When to use

Trigger on:
- "teardown da <empresa>" / "analisa esse competidor"
- "estuda <URL>" / "me dá um teardown"
- "vou pra discovery do <empresa>" + intent of competitive prep
- User pastes a URL and asks for analysis

Do NOT trigger for:
- Full competitive intelligence with traffic, funding, headcount → user needs paid tools
- Feature parity matrix (rows × competitors) → `marfin-feature-matrix`
- Pitch deck competitive slide (different output format)
- Internal product vs product comparison (use feature matrix)

## Required setup

Web Search **strongly recommended**. Without it, the teardown relies on what the user pastes — quality drops from "5 sources cross-checked" to "1 paragraph guess".

If Web Search is unavailable, ask the user to paste:
- Homepage hero + 1 paragraph
- /pricing page
- 1 recent post or testimonial

## Workflow

### Step 1: Confirm scope

Ask the user (only if not specified):
- Which competitor (URL)
- Why now (preparing pitch? lost a deal? defining positioning?)
- Their own product in 1 sentence (so the gap analysis lands)

### Step 2: Fetch sources

If Web Search available, fetch in this order:

1. Home page
2. `/pricing` (or "Plans", "Preço")
3. `/about` or `/team`
4. Most recent 2 blog posts
5. LinkedIn company page (if accessible)

Extract literal quotes (with quotation marks) — never paraphrase claims at this stage.

### Step 3: Map the 5 dimensions

#### Positioning
- One sentence: who they target + what they promise.
- If the home page has a clear hero headline, lift it. Otherwise infer from /about.

#### Pricing
- Full table: plan name, price, billing, discount.
- Note any psychological tricks (decoy plan, contact-us tier, annual-only discount).
- If "Enterprise: contact us" hides the anchor, flag it.

#### Claims
For each major claim found:
- Literal quote
- Verifiable? (link to proof, public benchmark, or "no source visible")
- Marketing red flag if present (e.g., "10x productivity" without methodology)

#### Attacked segment
Look at:
- Logo wall (real customers vs lorem)
- Testimonial personas (founder of what stage? CTO of what size?)
- Recent paid ads (LinkedIn / Meta library if accessible)
- Blog SEO targets (keywords in titles)

Conclude: "they target X (size/stage/sector)".

#### Gaps (the most valuable section)
Identify 3 things they do NOT do that the user CAN attack. Tied to the user's product, not generic.

### Step 4: Write the 1-page teardown

Use `templates/teardown.md`. Sections in order: Header, Positioning, Pricing, Claims, Segment, Gaps, Verdict (1 paragraph: "if you sell against them, the wedge is X").

### Step 5: Offer next steps

End with at most 2 next steps:

- "Quer que eu monte feature matrix vs eles? (marfin-feature-matrix)"
- "Quer que eu escreva cold email pra cliente que você tá perdendo pra eles? (marfin-cold-email-engine)"

## Output rules (Marfin voice)

- **Português brasileiro por padrão.** Inglês se o usuário escrever em inglês.
- No emojis. No hashtags. No em-dash (— ou –). Use dois pontos ou parênteses.
- **Specific over vague.** Bad: "marketing focado em PMEs". Good: "anúncios LinkedIn pra COOs de empresas 50-200 funcionários, blog em 'alternative to Notion'".
- **Quote literally.** Use aspas pra claims do site. Não paráfrase nessa fase.
- **Don't moralize.** "Eles enganam" é ruído. "Claim X sem fonte pública" é fato.
- **Don't praise the competitor.** "Site bonito" não é dimensão. Foque no que muda decisão de mercado.
- **Banned phrases:** "essencial", "crucial", "fundamental", "robust", "synergy", "leverage", "best-in-class", "10x".

## Error handling

| Situation | Action |
|---|---|
| URL retorna 404 ou 403 | Avisar: "Não consegui acessar <URL>. Cola o hero da home + /pricing pra eu seguir." |
| Concorrente é stealth (sem site público) | Diga: "Sem site público, o teardown vira fofoca. Recomendo aguardar lançamento ou pedir intro pra ex-funcionário." Stop. |
| User pede teardown de empresa que ele NUNCA disputou um deal | Confirme: "Você disputou um deal contra <X>? Se não, esse teardown vira leitura, não ação. Tem dado real ou tá curioso?" |
| Pricing não publicado ("Contact us") | Note: "Preço não publicado. Anchor escondido. Flag for sales team: pedir prospect interno pra cotação." |
| User quer comparar 3+ concorrentes ao mesmo tempo | Refuse: "Esse skill é 1:1. Pra 3+, gere 3 teardowns separados e use `marfin-feature-matrix` pra cruzar." |

## Examples

See `examples/`:
- `example-input-pt.md` — fictional competitor (Acme.io)
- `example-output-pt.md` — full teardown filled

## Files in this skill

```
marfin-competitor-teardown/
├── SKILL.md
├── README.md
├── templates/
│   └── teardown.md
└── examples/
    ├── example-input-pt.md
    └── example-output-pt.md
```
