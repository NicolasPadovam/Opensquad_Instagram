---
type: checkpoint
---

# Step 04: Selecionar Gancho

Confirma o gancho e o tom de voz selecionados no Step 03. Garante que o usuário está satisfeito com a direção criativa antes de escrever o conteúdo completo.

## Context

Neste ponto, o Gustavo Gancho apresentou 3 opções de gancho e o usuário fez suas seleções. Este checkpoint confirma as escolhas antes de prosseguir para a criação do conteúdo completo.

## Instructions

### Process

1. Confirmar ao usuário o gancho e tom de voz selecionados no Step anterior.
2. Perguntar se está pronto para prosseguir com a criação do conteúdo completo.
3. Se o usuário quiser ajustar alguma coisa, registrar a modificação antes de continuar.

## Pergunta para o Usuário

> "Confirme a direção criativa selecionada:"
- **Gancho escolhido:** [resumo do gancho selecionado]
- **Tom de voz:** [tom selecionado]
> "Posso prosseguir com a criação do conteúdo completo?"

Opções:
- Sim, criar o conteúdo completo
- Quero ajustar o gancho ou o tom

## Output Format

```markdown
GANCHO_SELECIONADO: [texto exato do gancho]
DRIVER_EMOCIONAL: [driver do gancho escolhido]
TOM_DE_VOZ: [nome do tom selecionado]
FORMATO_CARROSSEL: [formato sugerido pelo Gustavo]
CONFIRMADO: sim
```

## Output Example

```markdown
GANCHO_SELECIONADO: "A demanda por imóveis em Santos cresceu 34%. Mas esse ciclo não vai durar para sempre."
DRIVER_EMOCIONAL: Medo de perda / Urgência
TOM_DE_VOZ: Educativo e Consultivo
FORMATO_CARROSSEL: Editorial / Tese
CONFIRMADO: sim
```

## Veto Conditions

Reject and redo if ANY are true:
1. O gancho selecionado não está explicitamente registrado
2. O usuário solicitou ajuste e o ajuste não foi incorporado antes de confirmar

## Quality Criteria

- [ ] Gancho selecionado registrado com o texto exato
- [ ] Tom de voz confirmado
- [ ] Usuário confirmou antes de prosseguir
