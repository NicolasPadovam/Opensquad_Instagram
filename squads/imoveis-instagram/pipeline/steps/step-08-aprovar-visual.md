---
type: checkpoint
---

# Step 08: Aprovar Visual

O usuário revisa os slides visuais renderizados antes de prosseguir para a revisão final. Garante que o design está aprovado antes de qualquer processamento adicional.

## Context

A Daniela Desenho criou os slides JPEG em `squads/imoveis-instagram/output/images/`. O usuário precisa ver os visuais e aprovar antes da revisão final do Vitor Veredito.

## Instructions

### Process

1. Listar todos os arquivos JPEG gerados em output/images/ com seus caminhos completos.
2. Apresentar AskUserQuestion pedindo aprovação visual.
3. Se o usuário reprovar: registrar o que precisa ser ajustado no design. Loop para Step 07 se necessário.
4. Se o usuário aprovar: prosseguir para o Step 09 (Vitor Veredito).

## Pergunta para o Usuário

> "Os slides visuais foram criados! Revise as imagens antes de prosseguir para a revisão final."
>
> **Slides criados:**
> - [lista dos arquivos com caminhos]
>
> O design usa a identidade do Alexandre Padovam (navy + dourado + Montserrat).

Opções:
- **Aprovar design e prosseguir** — Os slides estão bons, seguir para revisão final
- **Ajustar o design** — Solicitar mudanças visuais (cores, fontes, layout)

## Output Format

```markdown
VISUAL_APROVADO: sim | não
AJUSTES_VISUAIS: [descrição dos ajustes, se não aprovado]
```

## Output Example

```markdown
VISUAL_APROVADO: sim
AJUSTES_VISUAIS: nenhum
```

## Veto Conditions

Reject and redo if ANY are true:
1. Step 09 (Vitor Veredito) iniciado sem confirmação do usuário neste checkpoint

## Quality Criteria

- [ ] Lista de slides apresentada ao usuário
- [ ] Usuário confirmou antes de prosseguir para a revisão
