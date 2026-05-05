---
type: checkpoint
outputFile: squads/imoveis-instagram/output/research-focus.md
---

# Step 01: Foco da Pesquisa

Coleta o tipo de post que será criado e o foco específico (URL do apartamento ou tema de engajamento). Esta informação é salva para orientar a Fátima Fonte na etapa de pesquisa.

## Contexto do Squad

**Squad:** Imóveis Instagram — Alexandre Padovam (@alexandre_padovam | CRECI 80543-F)
**Objetivo:** Criar posts de alta qualidade para o Instagram de Alexandre, misturando conteúdo educativo para vendedores com posts de listagem de apartamentos da Prime Santos Imóveis.

## Instructions

### Process

1. Apresentar ao usuário as opções de tipo de post usando AskUserQuestion.

2. Com base na escolha:
   - Se **Listagem**: pedir a URL do apartamento no site da Prime Santos Imóveis.
   - Se **Engajamento**: pedir o tema ou tópico que o usuário quer abordar.

3. Salvar a resposta no arquivo `squads/imoveis-instagram/output/research-focus.md` com o formato abaixo.

## Perguntas para o Usuário

**Pergunta 1 — Tipo de post:**
> "Que tipo de post vamos criar agora?"
- **Post de Listagem** — Mostrar um apartamento específico da Prime Santos (fotos + dados)
- **Post de Engajamento** — Conteúdo educativo para atrair proprietários que querem vender

**Pergunta 2 — Foco específico:**

Se Listagem:
> "Cole a URL do apartamento no site da Prime Santos Imóveis."
Exemplos: primesantosimoveis.com.br/imovel/nome-do-apartamento

Se Engajamento:
> "Qual tema ou ângulo você quer abordar?"
Exemplos: "timing para vender em Santos", "como valorizar seu apartamento antes de vender", "mercado imobiliário em Santos 2026"

## Output Format

```markdown
TIPO: listagem | engajamento
FOCO: [URL completa do apartamento] | [tema de engajamento descrito pelo usuário]
DATA: YYYY-MM-DD
```

## Output Example

```markdown
TIPO: listagem
FOCO: https://primesantosimoveis.com.br/imovel/edificio-bela-vista-gonzaga
DATA: 2026-05-05
```

ou

```markdown
TIPO: engajamento
FOCO: timing para vender apartamento em Santos — por que 2026 é um bom ano para vendedores
DATA: 2026-05-05
```

## Veto Conditions

Reject and redo if ANY are true:
1. Tipo não foi especificado como "listagem" ou "engajamento"
2. Para listagem: URL não foi fornecida pelo usuário

## Quality Criteria

- [ ] Tipo de post claramente definido (listagem ou engajamento)
- [ ] Foco específico registrado (URL ou tema)
- [ ] Arquivo salvo em squads/imoveis-instagram/output/research-focus.md
