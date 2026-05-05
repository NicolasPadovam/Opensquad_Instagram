---
execution: inline
agent: gustavo-gancho
format: instagram-feed
inputFile: squads/imoveis-instagram/output/research-output.md
outputFile: squads/imoveis-instagram/output/content-draft.md
---

# Step 05: Criar Conteúdo Completo

O Gustavo Gancho escreve o carrossel completo: todos os slides (headline + texto de suporte), a legenda e as hashtags. O gancho selecionado no Step 04 âncora todo o conteúdo.

## Context Loading

Load these files before executing:
- `squads/imoveis-instagram/output/research-output.md` — dados do post (listagem ou engajamento)
- `squads/imoveis-instagram/output/research-focus.md` — tipo de post
- `squads/imoveis-instagram/pipeline/data/tone-of-voice.md` — tom de voz selecionado
- `squads/imoveis-instagram/pipeline/data/output-examples.md` — exemplos completos de qualidade
- `squads/imoveis-instagram/pipeline/data/anti-patterns.md` — erros a evitar
- Format file injetado automaticamente: `_opensquad/core/best-practices/instagram-feed.md`

## Instructions

### Process

1. Recuperar o gancho e tom de voz confirmados no Step 04 (ou confirmados via AskUserQuestion no Step 03).

2. Selecionar o formato de carrossel mais adequado:
   - **Listagem**: Listicle Visual (ambientes + dados) ou Antes e Depois (se houver reforma)
   - **Engajamento com dados de mercado**: Editorial/Tese
   - **Engajamento com dicas**: Listicle
   - **Engajamento com mitos**: Mito vs Realidade
   - **Engajamento com problema do proprietário**: Problema → Solução

3. Escrever 8-10 slides:
   - Slide 1 (Cover): título em negrito usando o gancho confirmado, máx 20 palavras
   - Slides 2-N (Conteúdo): headline em negrito + texto de suporte (40-80 palavras TOTAIS por slide)
   - Último slide (CTA): chamada para ação específica + @alexandre_padovam + CRECI 80543-F

4. Escrever a legenda:
   - Primeiros 125 chars: hook standalone (obrigatório — é o que aparece antes do "leia mais")
   - Corpo: expansão em parágrafos curtos com quebras de linha (máx 3 linhas/parágrafo)
   - Fechamento: pergunta aberta que incentiva comentários

5. Selecionar 8-12 hashtags:
   - 3-4 nicho Santos: #imoveissantos #corretordesantos #apartamentosantos #imoveisspbc
   - 3-4 médio alcance: #corretordeimoveis #imoveissp #mercadoimobiliario #venderimovel
   - 2-3 amplitude: #dicasdeimoveis #apartamentovenda #comprarapartamento

6. Salvar em `squads/imoveis-instagram/output/content-draft.md`.

## Output Format

```
=== FORMAT ===
[Formato de carrossel escolhido]

=== SLIDES ===

Slide 1 (Cover):
  Title: [Título em negrito — gancho confirmado — máx 20 palavras]
  Photo: [Descrição/direção da foto de capa]
  Background: [foto com overlay | dark | light]

Slide 2 ([Papel]):
  Headline: [Texto em negrito]
  Photo: [Descrição, se aplicável]
  Supporting text: [40-80 palavras TOTAIS com headline]
  Accent keywords: [Palavras para destacar em dourado]
  Background: [dark | light | accent]

[... todos os slides ...]

Slide N (CTA):
  CTA: [Chamada para ação específica]
  Handle: @alexandre_padovam | CRECI 80543-F
  Background: dark

=== CAPTION ===
[Primeiros 125 chars — hook standalone — contagem: XXX chars]

[Corpo com quebras de linha]

[Pergunta final]

=== HASHTAGS ===
#hashtag1 #hashtag2 ... [8-12 total]
```

## Output Example

```
=== FORMAT ===
Editorial / Tese

=== SLIDES ===

Slide 1 (Cover):
  Title: A demanda por imóveis em Santos cresceu 34%. Mas esse ciclo não vai durar para sempre.
  Photo: Vista aérea de Santos ao entardecer com overlay navy 70%
  Background: foto com overlay dark

Slide 2 (Contexto):
  Headline: Santos recebeu uma onda de compradores que não para de crescer
  Supporting text: Desde 2023, a busca por imóveis no litoral paulista por compradores
  de São Paulo Capital aumentou 34% (CRECI-SP). Santos lidera esse movimento — e quem
  tem imóvel para vender está numa posição que raramente aparece no mercado.
  Accent keywords: 34%, CRECI-SP
  Background: dark

Slide 3 (Insight 1):
  Headline: Quem tem apartamento em Santos está numa posição privilegiada agora
  Supporting text: Com mais compradores do que imóveis disponíveis, o vendedor tem
  poder de negociação real. Mas essa janela depende do timing — e o melhor momento
  está acontecendo agora, antes da temporada de verão chegar.
  Accent keywords: poder de negociação, timing
  Background: light

Slide 4 (Insight 2):
  Headline: A temporada de verão é o pico de valorização no litoral
  Supporting text: Imóveis anunciados entre setembro e novembro fecham 23% mais rápido
  e com melhor preço do que os anunciados fora de temporada. A preparação começa antes
  do verão — não durante.
  Accent keywords: 23% mais rápido, setembro e novembro
  Background: dark

Slide 5 (Insight 3):
  Headline: Fotos profissionais vendem seu apartamento 32% mais rápido
  Supporting text: Pesquisa Zap Imóveis 2025: imóveis com fotos profissionais são
  vendidos até 32% mais rápido. No mercado digital, a primeira impressão acontece
  online. Se as fotos não convencem, o comprador nunca liga.
  Accent keywords: 32% mais rápido
  Background: light

Slide 6 (Insight 4):
  Headline: Documentação em ordem: o detalhe que fecha mais rápido
  Supporting text: Escritura, IPTU em dia e condomínio sem pendências aceleram o
  fechamento em 40%. Organizar a documentação antes de anunciar elimina o principal
  motivo de desistência dos compradores na reta final da negociação.
  Accent keywords: 40%
  Background: dark

Slide 7 (Síntese):
  Headline: Quem se prepara agora vende melhor, mais rápido e com mais tranquilidade
  Supporting text: Demanda alta, temporada chegando, compradores qualificados no
  mercado. Você tem tudo a favor — se agir no momento certo. Cada mês de espera
  é um mês de janela que se fecha.
  Background: light

Slide 8 (CTA):
  CTA: Tem um apartamento em Santos e está pensando em vender? Vamos conversar antes que você perca o melhor momento do ano. Me manda uma mensagem! 📲
  Handle: @alexandre_padovam | CRECI 80543-F
  Background: dark

=== CAPTION ===
A maioria dos proprietários em Santos está deixando dinheiro na mesa sem nem perceber.
[118 chars — dentro do limite de 125]

Não porque o imóvel é ruim. Mas porque ninguém explicou o timing.

Deslize para entender por que os próximos meses podem ser os mais estratégicos
para vender seu apartamento. 👇

O mercado está diferente. A demanda veio, a temporada está chegando, e quem se
preparar agora vai vender melhor, mais rápido e com mais tranquilidade.

Você está pensando em vender? Me conta nos comentários ou me manda uma mensagem.

=== HASHTAGS ===
#imoveissantos #venderapartamento #corretordeimoveis #mercadoimobiliario
#santossp #imoveisspbc #corretordesantos #apartamentosantos
#proprietariodeimovel #dicasdeimoveis
```

## Veto Conditions

Reject and redo if ANY are true:
1. CRECI 80543-F ou @alexandre_padovam ausentes do conteúdo
2. Qualquer slide tem menos de 40 palavras no total (headline + texto de suporte)

## Quality Criteria

- [ ] Formato de carrossel explicitamente escolhido
- [ ] Cover slide usa o gancho confirmado no Step 04
- [ ] 8-10 slides totais
- [ ] Cada slide: 40-80 palavras (headline + supporting text)
- [ ] Último slide: CTA com @alexandre_padovam e CRECI 80543-F
- [ ] Legenda: hook nos primeiros 125 chars
- [ ] Legenda termina com pergunta aberta
- [ ] 8-12 hashtags mix estratégico
- [ ] Output salvo em squads/imoveis-instagram/output/content-draft.md
