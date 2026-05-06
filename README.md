# marfin-competitor-teardown

Teardown público estruturado de qualquer concorrente em 5 dimensões. Sem ferramentas pagas.

## O que essa Skill faz

- Lê site, /pricing, /about, blog e LinkedIn da empresa (via Web Search)
- Mapeia em 5 dimensões: posicionamento, preço, claims, segmento atacado, gaps
- Identifica 3 gaps que VOCÊ pode atacar (não genérico — atado ao seu produto)
- Devolve teardown 1-pager pronto pra colar no Notion

Usa só fontes públicas. Não usa SimilarWeb, Crunchbase ou Apollo.

## Demo

Pergunta no Claude: *"teardown da <empresa>"* + URL.

Resposta em ~2min: 1-pager estruturado. [Veja exemplo](examples/example-output-pt.md)

## Como instalar

### One-liner

```bash
curl -sSL https://raw.githubusercontent.com/marfin-lab/skills/main/install.sh | sh -s competitor-teardown
```

### Manual

```bash
git clone https://github.com/marfin-lab/skills-marfin-competitor-teardown.git ~/.claude/skills/marfin-competitor-teardown
```

## Pré-requisitos

- Nenhum obrigatório.
- **Fortemente recomendado:** Web Search built-in do Claude. Sem ele, você precisa colar a home, /pricing e 1 post manualmente.

## Quando usar

- Antes de definir seu próprio posicionamento
- Pra responder "quem é seu maior concorrente?" do investor
- Quando perde deal e quer entender por quê
- Antes de atualizar landing copy

## Quando NÃO usar

- Inteligência competitiva com tráfego/funding/headcount → precisa ferramenta paga
- Matriz de features cruzando 3+ competidores → use [marfin-feature-matrix](#)
- Slide de competitive landscape pra deck → formato diferente

## Os 3 gaps

A seção mais valiosa do teardown. Pra cada gap identificado:

- Descrição objetiva (o que ELES não fazem)
- Ângulo de ataque (como VOCÊ pode usar)
- Atado ao seu produto, não genérico

## Roadmap

- [x] V1: 5 dimensões + 3 gaps acionáveis + verdict
- [ ] V2: comparação com 2-3 concorrentes na mesma execução
- [ ] V3: integração com `marfin-feature-matrix` pra cross-tab features

## Licença

MIT.

## Outras Skills da Marfin

| Skill | O que faz |
|---|---|
| [marfin-pitch-deck-roast](https://github.com/marfin-lab/skills-marfin-pitch-deck-roast) | Crítica brutal do seu pitch deck |
| [marfin-cold-email-engine](https://github.com/marfin-lab/skills-marfin-cold-email-engine) | Cold email personalizado com 3 variações |
| [marfin-weekly-review](https://github.com/marfin-lab/skills-marfin-weekly-review) | Weekly review pra founder solo |
| [marfin-prd-writer](https://github.com/marfin-lab/skills-marfin-prd-writer) | PRD a partir de ideia bruta |

Catálogo completo: https://marfin.co/skills

---

Feito por [Marfin Co.](https://marfin.co) — venture builder de produtos com IA.
