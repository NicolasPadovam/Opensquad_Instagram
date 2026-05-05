---
type: checkpoint
---

# Step 06: Aprovar Conteúdo

O usuário revisa o conteúdo escrito (slides + legenda + hashtags) antes de prosseguir para a criação dos slides visuais. Este checkpoint é obrigatório antes de qualquer etapa de execução.

## Context

Neste ponto, o Gustavo Gancho criou o conteúdo completo do post em `squads/imoveis-instagram/output/content-draft.md`. O usuário precisa revisar e aprovar o texto antes que a Daniela Desenho gere os visuais.

## Instructions

### Process

1. Exibir um resumo do conteúdo criado (tipo de post, número de slides, tema do cover, prévia da legenda).
2. Apresentar AskUserQuestion para aprovação.
3. Se o usuário reprovar: pedir o que precisa ser ajustado e fazer o loop de volta para o Step 05.
4. Se o usuário aprovar: prosseguir para o Step 07 (Daniela Desenho).

## Pergunta para o Usuário

> "O conteúdo do carrossel está pronto. Revise antes de criar os slides visuais."
>
> **Resumo:**
> - [Número de slides] slides criados
> - Cover: "[texto do título]"
> - Legenda (inicio): "[primeiros 80 chars da legenda]..."
> - Hashtags: [primeiras 3-4 hashtags]

Opções:
- **Aprovar e criar slides visuais** — Prosseguir para o design com a Daniela Desenho
- **Ajustar algo no conteúdo** — Fazer correções antes de criar os visuais

## Output Format

```markdown
APROVADO: sim | não
AJUSTES_SOLICITADOS: [descrição dos ajustes, se não aprovado]
```

## Output Example

```markdown
APROVADO: sim
AJUSTES_SOLICITADOS: nenhum
```

## Veto Conditions

Reject and redo if ANY are true:
1. O Step 07 (Daniela Desenho) foi acionado sem confirmação explícita do usuário neste checkpoint

## Quality Criteria

- [ ] Resumo do conteúdo apresentado ao usuário
- [ ] Usuário confirmou antes de prosseguir para o design visual
