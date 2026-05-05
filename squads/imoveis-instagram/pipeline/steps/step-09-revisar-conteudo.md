---
execution: inline
agent: vitor-veredito
on_reject: 5
---

# Step 09: Revisar Conteúdo

O Vitor Veredito avalia o post completo — slides escritos, visuais JPEG, legenda e hashtags — contra os critérios de qualidade. Emite veredito APROVAR/REJEITAR com score por critério.

## Context Loading

Load these files before executing:
- `squads/imoveis-instagram/output/content-draft.md` — conteúdo escrito completo
- `squads/imoveis-instagram/output/images/` — slides JPEG renderizados
- `squads/imoveis-instagram/pipeline/data/quality-criteria.md` — critérios de avaliação
- `squads/imoveis-instagram/pipeline/data/anti-patterns.md` — padrões a verificar

## Instructions

### Process

1. Ler `pipeline/data/quality-criteria.md` completamente antes de qualquer análise.

2. Verificar critérios obrigatórios primeiro (falha = REJEITAR imediatamente):
   - CRECI 80543-F presente no conteúdo
   - @alexandre_padovam presente nos slides e na legenda
   - CTA no último slide
   - Hook nos primeiros 125 chars da legenda

3. Ler todos os slides escritos e analisar os JPEG renderizados.

4. Pontuar cada critério (1-10) com justificativa:
   - Gancho / Scroll-stop
   - Valor educativo
   - Tom de voz
   - CTA
   - Visual / Hierarquia
   - Legenda (125 chars)
   - Hashtags (8-12, mix estratégico)
   - Conformidade CRECI + @handle (obrigatório 10/10)

5. Calcular score geral. Emitir veredito.

6. Se APROVAR: compilar pacote final em `squads/imoveis-instagram/output/pacote-final.md`.
7. Se REJEITAR: listar "Required change:" com localização e correção. Pipeline volta ao Step 05.

8. Salvar relatório em `squads/imoveis-instagram/output/review-report.md`.

## Output Format

```
==============================
 VEREDITO: APROVAR | REJEITAR
==============================

Post: [título]
Tipo: [tipo] — [formato]
Slides: N | Revisão: N de 3

TABELA DE SCORES
| Critério               | Score | Resumo                          |
|------------------------|-------|---------------------------------|
| Gancho / Scroll-stop   | X/10  | [justificativa]                 |
| Valor educativo        | X/10  | [justificativa]                 |
| Tom de voz             | X/10  | [justificativa]                 |
| CTA                    | X/10  | [justificativa]                 |
| Visual / Hierarquia    | X/10  | [justificativa]                 |
| Legenda (125 chars)    | X/10  | [justificativa]                 |
| Hashtags               | X/10  | [justificativa]                 |
| Conformidade CRECI+@   | X/10  | [justificativa]                 |
OVERALL: X.X/10

[Strength: ...]
[Required change: ... | Suggestion: ...]

VEREDITO: APROVAR | REJEITAR
```

## Output Example

```
==============================
 VEREDITO: APROVAR
==============================

Post: "A demanda por imóveis em Santos cresceu 34%"
Tipo: Engajamento — Editorial/Tese
Slides: 8 | Revisão: 1 de 3

TABELA DE SCORES
| Critério               | Score | Resumo                                            |
|------------------------|-------|---------------------------------------------------|
| Gancho / Scroll-stop   | 9/10  | Cover pausa o scroll, dado real + urgência clara  |
| Valor educativo        | 8/10  | 4 insights com fontes verificáveis e números      |
| Tom de voz             | 9/10  | Educativo, sem pitch de venda, voz do Alexandre   |
| CTA                    | 8/10  | Específico, @alexandre_padovam presente           |
| Visual / Hierarquia    | 8/10  | Navy+dourado consistente, alternância dark/light  |
| Legenda (125 chars)    | 9/10  | 118 chars, hook autônomo, pergunta final engaja   |
| Hashtags               | 8/10  | 10 hashtags, mix adequado, sem repetição          |
| Conformidade CRECI+@   | 10/10 | CRECI 80543-F e @alexandre_padovam presentes      |
OVERALL: 8.6/10

Strength: Slide 3 usa número monetário específico ("diferença de R$ 50 mil") — torna
o insight imediatamente relevante para proprietários avaliando a decisão de vender.

Suggestion (non-blocking): Slide 6 poderia incluir o percentual exato de aceleração
do fechamento com documentação em ordem para tornar o dado mais citável.

PACOTE FINAL:
  squads/imoveis-instagram/output/images/slide-01.jpg a slide-08.jpg
  squads/imoveis-instagram/output/content-draft.md
  squads/imoveis-instagram/output/review-report.md

VEREDITO: APROVAR
```

## Veto Conditions

Reject and redo if ANY are true:
1. Veredito emitido sem verificar CRECI 80543-F e @alexandre_padovam
2. Qualquer score apresentado sem justificativa escrita

## Quality Criteria

- [ ] Todos os critérios avaliados com score e justificativa
- [ ] CRECI 80543-F verificado como presente
- [ ] @alexandre_padovam verificado como presente
- [ ] Veredito APROVAR/REJEITAR sem hedging
- [ ] Se REJEITAR: Required change com localização e correção
- [ ] Ao menos 1 Strength presente
- [ ] Se APROVAR: pacote final compilado
