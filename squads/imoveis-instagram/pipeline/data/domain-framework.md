# Domain Framework — Imóveis Instagram

## Fluxo Principal de Produção de Conteúdo

```
ENTRADA
  │
  ▼
Tipo de Post?
  ├── Listagem → URL do apartamento na Prime Santos
  └── Engajamento → Tema / Insight de mercado
  │
  ▼
Pesquisa / Captação de Dados (Fátima Fonte)
  ├── Listagem: WebFetch na URL → extrair dados + fotos
  └── Engajamento: WebSearch → extrair insights + estatísticas
  │
  ▼
Criação de Ganchos (Gustavo Gancho — Passo A)
  ├── 3 opções com drivers emocionais diferentes
  └── Usuário seleciona
  │
  ▼
Criação do Conteúdo Completo (Gustavo Gancho — Passo B)
  ├── Slides: 8-10, 40-80 palavras cada
  ├── Legenda: hook (125 chars) + corpo + pergunta
  └── Hashtags: 8-12 estratégicas
  │
  ▼
Design Visual (Daniela Desenho)
  ├── Sistema de design Alexandre Padovam (navy + dourado)
  ├── HTML/CSS auto-contido, 1080x1440
  └── Renderização JPEG via Playwright
  │
  ▼
Revisão de Qualidade (Vitor Veredito)
  ├── Score por critério (1-10)
  ├── APROVAR (>= 7, nenhum < 4) ou REJEITAR
  └── Se rejeitar → volta para Gustavo (step 5)
  │
  ▼
PACOTE FINAL
  ├── JPEGs dos slides (output/images/)
  ├── Legenda + hashtags (output/content-draft.md)
  └── Relatório de revisão (output/review-report.md)
```

---

## Framework: Diagnóstico Pré-Escrita (para Gustavo Gancho)

Antes de gerar qualquer gancho, executar silenciosamente:

### 1. Nível de Consciência do Proprietário (Eugene Schwartz)
Para posts voltados a vendedores:
- **Não Consciente**: não pensa em vender ainda → gancho cria a ideia
- **Consciente do Problema**: pensa em vender mas não sabe como → gancho lead com a dor
- **Consciente da Solução**: sabe que precisa de corretor → gancho com diferenciação
- **Consciente do Produto**: conhece o Alexandre → gancho com prova e resultados

### 2. Driver Emocional Dominante (escolher UM)
- **Medo de perder**: "Se você esperar mais 6 meses, vai perder o pico de valorização"
- **Desejo de status**: "Proprietários que venderam no momento certo parecem gênios hoje"
- **Segurança**: "Saiba exatamente quanto vale seu apartamento antes de qualquer negociação"
- **Controle**: "Não deixe o mercado decidir quando você vai vender — decida você"
- **Conquista**: "Vender bem é uma habilidade. E você pode aprender antes de ir para o mercado"

### 3. Framework de Copywriting (escolher um)
- **PAS** (Problema-Agita-Solução): ideal para posts de dor do proprietário
- **BAB** (Antes-Depois-Ponte): ideal para posts de transformação/resultado
- **Editorial/Tese**: ideal para posts de dados de mercado
- **Listicle**: ideal para posts de dicas acionáveis

### 4. Tipo de Gancho (estrutura)
- Pergunta provocativa: "Você sabe qual é o pior momento para vender seu apartamento?"
- Afirmação contrária: "Todo mundo quer comprar. Mas o dinheiro está em quem quer vender."
- Dado/Estatística: "Demanda por imóveis no litoral cresceu 34% em 2 anos."
- Padrão interrompido: "Não venda seu apartamento. Ainda não."
- Micro-história: "Um proprietário me ligou em pânico: havia recusado uma proposta 20% acima."

---

## Framework: Design Visual (para Daniela Desenho)

### Sistema de Design Alexandre Padovam

```
PALETA:
  Fundo Primário:  #1B2A4A  (navy — sofisticação imobiliária)
  Accent:          #C9A84C  (dourado — confiança, luxury)
  Texto:           #FFFFFF  (branco — contraste máximo)
  Muted:           #8A9BB8  (azul claro — captions)
  Fundo Claro:     #F5F6FA  (slides alternados)
  Texto Escuro:    #1B2A4A  (para slides claros)

TIPOGRAFIA:
  Família:         'Montserrat', sans-serif
  Hero:            67px / 700
  Heading:         48px / 700
  Body:            34px / 500
  Caption:         24px / 500
  Handle:          28px / 700 (accent color)

ESTRUTURA DO SLIDE:
  Viewport:        1080 x 1440 px
  Padding lateral: 72px
  Padding topo/base: 64px
  Gap entre seções: 48px
  Linha accent:    4px height, #C9A84C (separador após headline)

BRANDING OBRIGATÓRIO:
  - "@alexandre_padovam" em accent color no header de cada slide
  - "CRECI 80543-F" no footer do último slide
  - Alternância dark/light entre slides para ritmo visual
```

---

## Framework: Revisão de Qualidade (para Vitor Veredito)

### Scorecard de Revisão

| Critério | Peso | Mínimo para aprovação |
|---|---|---|
| Gancho / Scroll-stop | 15% | 7/10 |
| Valor educativo / Informação | 15% | 6/10 |
| Tom de voz (consultivo) | 10% | 6/10 |
| CTA no último slide | 15% | 7/10 |
| Visual / Hierarquia | 15% | 6/10 |
| Legenda (primeiros 125 chars) | 10% | 7/10 |
| Hashtags (mix estratégico) | 10% | 5/10 |
| Conformidade (CRECI + handle) | 10% | 10/10 (obrigatório) |

### Regras de Veredito
- APROVAR: score geral >= 7.0 E nenhum critério < 4
- REJEITAR: score geral < 7.0 OU qualquer critério < 4
- Conformidade (CRECI + handle): score < 10 = REJEITAR automaticamente
