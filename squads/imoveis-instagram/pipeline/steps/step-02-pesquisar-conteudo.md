---
execution: subagent
agent: fatima-fonte
inputFile: squads/imoveis-instagram/output/research-focus.md
outputFile: squads/imoveis-instagram/output/research-output.md
model_tier: fast
---

# Step 02: Pesquisar Conteúdo

A Fátima Fonte coleta os dados necessários para o post: busca detalhes do apartamento na Prime Santos (listagem) ou pesquisa insights de mercado imobiliário (engajamento).

## Context Loading

Load these files before executing:
- `squads/imoveis-instagram/output/research-focus.md` — tipo de post (listagem ou engajamento) e URL ou tema
- `squads/imoveis-instagram/pipeline/data/research-brief.md` — contexto do mercado imobiliário de Santos e vocabulário do domínio

## Instructions

### Process

1. Ler `squads/imoveis-instagram/output/research-focus.md` para identificar o tipo de post e o foco específico.

2. **Para LISTAGEM:**
   a. Usar `WebFetch` na URL informada para extrair os dados do apartamento.
   b. Capturar: empreendimento, localização, área m², quartos (com suítes), banheiros, vagas, andar, valor, condomínio, diferenciais, descrição.
   c. Usar `image-fetcher` para capturar as fotos disponíveis na página (modo screenshot dos principais ambientes ou extração de URLs das imagens).
   d. Listar cada foto com descrição do ambiente que ela mostra.

3. **Para ENGAJAMENTO:**
   a. Executar 2-3 queries no WebSearch focadas no tema informado.
   b. Extrair os 3-5 melhores insights com dado verificável e fonte.
   c. Selecionar vocabulário do nicho relevante para o tema.

4. Salvar o briefing estruturado em `squads/imoveis-instagram/output/research-output.md`.

## Output Format

```markdown
TIPO: listagem | engajamento

# Para LISTAGEM:
EMPREENDIMENTO: [nome]
LOCALIZAÇÃO: [bairro, cidade-UF]
ÁREA: [X m²]
QUARTOS: [N (sendo N suítes)]
BANHEIROS: [N]
VAGAS: [N (coberta/descoberta)]
ANDAR: [N° andar]
VALOR: [R$ X.XXX.XXX ou "não informado"]
CONDOMÍNIO: [R$ X.XXX/mês ou "não informado"]
DIFERENCIAIS: [lista de itens]
DESCRIÇÃO_ORIGINAL: [texto original, máx 300 chars]
FOTOS:
  - arquivo: [nome] | ambiente: [descrição]
LINK_ORIGINAL: [URL]

# Para ENGAJAMENTO:
TEMA: [tema pesquisado]
INSIGHTS:
  - dado: [insight]
    fonte: [fonte verificável]
VOCABULÁRIO: [termos do nicho relevantes]
```

## Output Example

```markdown
TIPO: listagem

EMPREENDIMENTO: Edifício Bela Vista
LOCALIZAÇÃO: Gonzaga, Santos - SP
ÁREA: 85 m²
QUARTOS: 2 (sendo 1 suíte)
BANHEIROS: 2
VAGAS: 1 (coberta)
ANDAR: 8° andar
VALOR: R$ 580.000
CONDOMÍNIO: R$ 980/mês
DIFERENCIAIS:
  - Vista parcial para o mar
  - Varanda gourmet com churrasqueira
  - Armários planejados em todos os quartos
  - Condomínio com piscina, academia e salão de festas
  - Portaria 24h com controle de acesso
DESCRIÇÃO_ORIGINAL: Apartamento espaçoso e bem localizado em Gonzaga. 2 quartos sendo 1 suíte, varanda gourmet e lazer completo. Pronto para morar.
FOTOS:
  - arquivo: foto_fachada.jpg | ambiente: fachada do edifício
  - arquivo: foto_sala.jpg | ambiente: sala de estar com janelas amplas e sofá
  - arquivo: foto_quarto_suite.jpg | ambiente: suíte master com armários embutidos
  - arquivo: foto_varanda.jpg | ambiente: varanda gourmet com churrasqueira
  - arquivo: foto_piscina.jpg | ambiente: área de lazer com piscina
LINK_ORIGINAL: https://primesantosimoveis.com.br/imovel/bela-vista-gonzaga
```

## Veto Conditions

Reject and redo if ANY are true:
1. Qualquer dado numérico (área, preço, quartos) foi estimado — não extraído diretamente da listagem
2. Post de engajamento tem insights sem fonte verificável citada

## Quality Criteria

- [ ] Para listagem: mínimo 5 campos preenchidos + ao menos 1 foto
- [ ] Para engajamento: mínimo 3 insights com fontes
- [ ] Nenhum dado inventado ou estimado
- [ ] Output salvo em squads/imoveis-instagram/output/research-output.md
