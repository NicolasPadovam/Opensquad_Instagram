---
type: checkpoint
---

# Step 10: Aprovação Final

Entrega o pacote completo ao usuário para revisão final antes de enviar ao cliente Alexandre Padovam. O post está pronto: slides JPEG + legenda + hashtags.

## Context

O Vitor Veredito aprovou o post com score >= 7.0. O pacote final está compilado em `squads/imoveis-instagram/output/pacote-final.md`. Este é o checkpoint final antes de encerrar o pipeline.

## Instructions

### Process

1. Apresentar o resumo do pacote final ao usuário.
2. Listar todos os arquivos que serão entregues ao cliente.
3. Exibir a legenda completa e as hashtags.
4. Pedir confirmação final antes de encerrar o pipeline.

## Conteúdo do Checkpoint

> "**Pacote final pronto para envio ao cliente!** 🎉"
>
> **Post aprovado** (score: X.X/10)
>
> **Arquivos incluídos:**
> - N slides JPEG em output/images/
> - Legenda + hashtags em output/content-draft.md
> - Relatório de revisão em output/review-report.md
>
> **Legenda:**
> [Exibir legenda completa]
>
> **Hashtags:**
> [Exibir hashtags]
>
> "Envie os slides e a legenda para o Alexandre Padovam revisar e publicar no @alexandre_padovam."

Opções:
- **Pacote concluído** — Encerrar o pipeline e salvar no histórico
- **Solicitar ajuste final** — Fazer um último ajuste antes de encerrar

## Output Format

```markdown
STATUS: concluído
ARQUIVOS:
  - squads/imoveis-instagram/output/images/slide-01.jpg
  - [...todos os slides...]
  - squads/imoveis-instagram/output/content-draft.md
  - squads/imoveis-instagram/output/review-report.md
LEGENDA: [texto completo]
HASHTAGS: [hashtags completas]
INSTRUÇÃO_AO_CLIENTE: Publicar no @alexandre_padovam | CRECI 80543-F
```

## Output Example

```markdown
STATUS: concluído
ARQUIVOS:
  - squads/imoveis-instagram/output/images/slide-01.jpg
  - squads/imoveis-instagram/output/images/slide-02.jpg
  - squads/imoveis-instagram/output/images/slide-03.jpg
  - squads/imoveis-instagram/output/images/slide-04.jpg
  - squads/imoveis-instagram/output/images/slide-05.jpg
  - squads/imoveis-instagram/output/images/slide-06.jpg
  - squads/imoveis-instagram/output/images/slide-07.jpg
  - squads/imoveis-instagram/output/images/slide-08.jpg
  - squads/imoveis-instagram/output/content-draft.md
  - squads/imoveis-instagram/output/review-report.md

LEGENDA:
A maioria dos proprietários em Santos está deixando dinheiro na mesa sem nem perceber.

Não porque o imóvel é ruim. Mas porque ninguém explicou o timing.

Deslize para entender por que os próximos meses podem ser os mais estratégicos
para vender seu apartamento. 👇

Você está pensando em vender? Me conta nos comentários ou me manda uma mensagem.

HASHTAGS:
#imoveissantos #venderapartamento #corretordeimoveis #mercadoimobiliario
#santossp #imoveisspbc #corretordesantos #apartamentosantos
#proprietariodeimovel #dicasdeimoveis

INSTRUÇÃO_AO_CLIENTE: Enviar os 8 slides JPEG + legenda + hashtags para o Alexandre Padovam publicar no @alexandre_padovam
```

## Veto Conditions

Reject and redo if ANY are true:
1. Step encerrado sem apresentar a legenda completa ao usuário

## Quality Criteria

- [ ] Todos os arquivos listados com caminhos completos
- [ ] Legenda completa exibida para revisão final
- [ ] Instruções de publicação para o cliente claras
- [ ] Pipeline encerrado com confirmação do usuário
