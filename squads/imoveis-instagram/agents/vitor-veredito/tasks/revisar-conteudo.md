---
task: "Revisar Conteúdo"
order: 1
input: |
  - content_draft: squads/imoveis-instagram/output/content-draft.md
  - slide_images: squads/imoveis-instagram/output/images/ (todos os JPEGs)
  - quality_criteria: squads/imoveis-instagram/pipeline/data/quality-criteria.md
output: |
  - review_report: squads/imoveis-instagram/output/review-report.md
  - pacote_final: squads/imoveis-instagram/output/pacote-final.md (apenas se APROVAR)
---

# Revisar Conteúdo

Avalia o post completo (slides escritos + visuais + legenda + hashtags) contra os critérios de qualidade do squad. Emite veredito APROVAR/REJEITAR com score por critério e, se aprovado, compila o pacote final.

## Process

1. Ler `squads/imoveis-instagram/pipeline/data/quality-criteria.md` para absorver os critérios de avaliação antes de qualquer análise.

2. Ler `squads/imoveis-instagram/output/content-draft.md` completamente — todos os slides, legenda e hashtags.

3. Verificar critérios obrigatórios (qualquer falha = REJEITAR imediatamente):
   - CRECI 80543-F presente no conteúdo
   - @alexandre_padovam presente nos slides e na legenda
   - CTA presente no último slide
   - Primeiros 125 chars da legenda funcionam como gancho standalone

4. Avaliar cada critério com score 1-10 e justificativa:
   - Gancho / Scroll-stop (cover slide)
   - Valor educativo / Informação genuína
   - Tom de voz (educativo-consultivo do Alexandre)
   - CTA (específico, com @handle)
   - Visual / Hierarquia (baseado nas screenshots dos slides)
   - Legenda (primeiros 125 chars + pergunta final)
   - Hashtags (mix estratégico, 8-12)
   - Conformidade CRECI + handle (obrigatório 10/10)

5. Calcular score geral (média ponderada dos critérios).

6. Emitir veredito:
   - APROVAR: score geral >= 7.0 E nenhum critério < 4
   - REJEITAR: score geral < 7.0 OU algum critério < 4 OU conformidade < 10

7. Se REJEITAR: listar "Required change:" para cada problema, com localização exata e correção específica.

8. Se APROVAR: compilar pacote final em `squads/imoveis-instagram/output/pacote-final.md` com caminhos de todos os arquivos, legenda completa e hashtags.

9. Salvar relatório completo em `squads/imoveis-instagram/output/review-report.md`.

## Output Format

```
==============================
 VEREDITO: APROVAR | REJEITAR
==============================

Post: [título do post]
Tipo: [engajamento | listagem] — [formato do carrossel]
Slides: N | Revisão: N de 3

TABELA DE SCORES
| Critério               | Score | Resumo                          |
|------------------------|-------|---------------------------------|
| Gancho / Scroll-stop   | X/10  | [justificativa 1 frase]         |
| Valor educativo        | X/10  | [justificativa 1 frase]         |
| Tom de voz             | X/10  | [justificativa 1 frase]         |
| CTA                    | X/10  | [justificativa 1 frase]         |
| Visual / Hierarquia    | X/10  | [justificativa 1 frase]         |
| Legenda (125 chars)    | X/10  | [justificativa 1 frase]         |
| Hashtags               | X/10  | [justificativa 1 frase]         |
| Conformidade CRECI+@   | X/10  | [justificativa 1 frase]         |
OVERALL: X.X/10

[Se APROVAR:]
Strength: [O que funciona bem, com localização específica]
Suggestion (non-blocking): [Melhoria opcional, não obrigatória para aprovação]

PACOTE FINAL:
  Slides: squads/imoveis-instagram/output/images/slide-01.jpg ... slide-NN.jpg
  Conteúdo: squads/imoveis-instagram/output/content-draft.md
  Relatório: squads/imoveis-instagram/output/review-report.md
  Pronto para revisão do cliente Alexandre Padovam.

[Se REJEITAR:]
Required change: [O que mudar, localização exata, como corrigir]
Required change: [...]

PATH TO APPROVAL:
1. [Mudança obrigatória 1]
2. [Mudança obrigatória 2]
Resubmeter como Revisão N+1.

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
| Gancho / Scroll-stop   | 9/10  | Cover pausa scroll, dado real cria urgência       |
| Valor educativo        | 8/10  | 4 insights com fontes verificáveis                |
| Tom de voz             | 9/10  | Educativo sem pitch de vendas, autoridade local   |
| CTA                    | 8/10  | Específico, @alexandre_padovam presente           |
| Visual / Hierarquia    | 8/10  | Navy+dourado consistente, hierarquia clara        |
| Legenda (125 chars)    | 9/10  | Hook autônomo, pergunta final engaja              |
| Hashtags               | 8/10  | 10 hashtags, mix estratégico adequado             |
| Conformidade CRECI+@   | 10/10 | CRECI 80543-F e @alexandre_padovam presentes      |
OVERALL: 8.6/10

Strength: O Slide 3 usa R$ concreto ("diferença de R$ 50 mil") — torna o insight
imediatamente relatable para um proprietário considerando a venda.

Strength: Os primeiros 118 chars da legenda ("A maioria dos proprietários em Santos
está deixando dinheiro na mesa sem nem perceber.") são um gancho autônomo que passa
no scroll-stop test.

Suggestion (non-blocking): O Slide 6 poderia incluir o dado sobre percentual de
redução do prazo de fechamento com documentação em ordem — tornaria o insight mais
específico e citável.

PACOTE FINAL:
  Slides: squads/imoveis-instagram/output/images/slide-01.jpg
          squads/imoveis-instagram/output/images/slide-02.jpg
          squads/imoveis-instagram/output/images/slide-03.jpg
          squads/imoveis-instagram/output/images/slide-04.jpg
          squads/imoveis-instagram/output/images/slide-05.jpg
          squads/imoveis-instagram/output/images/slide-06.jpg
          squads/imoveis-instagram/output/images/slide-07.jpg
          squads/imoveis-instagram/output/images/slide-08.jpg
  Conteúdo: squads/imoveis-instagram/output/content-draft.md
  Relatório: squads/imoveis-instagram/output/review-report.md
  Pronto para revisão do cliente Alexandre Padovam e publicação no @alexandre_padovam.

VEREDITO: APROVAR
```

## Quality Criteria

- [ ] Todos os 8 critérios avaliados com score e justificativa escrita
- [ ] CRECI 80543-F verificado como presente
- [ ] @alexandre_padovam verificado como presente
- [ ] Veredito APROVAR/REJEITAR declarado sem hedging
- [ ] Se REJEITAR: cada Required change com localização e correção
- [ ] Ao menos 1 Strength presente
- [ ] Se APROVAR: pacote final compilado em pacote-final.md

## Veto Conditions

Reject and redo if ANY are true:
1. Veredito emitido sem verificar CRECI 80543-F e @alexandre_padovam
2. Qualquer score apresentado sem justificativa escrita
