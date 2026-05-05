---
task: "Criar Conteúdo Completo"
order: 2
input: |
  - research_output: squads/imoveis-instagram/output/research-output.md
  - selected_hook: Gancho escolhido no step anterior (checkpoint 4)
  - selected_tone: Tom de voz selecionado (de tone-of-voice.md)
  - instagram_feed_format: Injetado automaticamente pelo Pipeline Runner via format: instagram-feed
output: |
  - content_draft: Slides completos + legenda + hashtags em squads/imoveis-instagram/output/content-draft.md
---

# Criar Conteúdo Completo

Escreve o carrossel completo: slides (headline + texto de suporte), legenda e hashtags. Usa o gancho aprovado como âncora de todo o conteúdo.

## Process

1. Ler o gancho selecionado (checkpoint 4) e o tom de voz escolhido.
2. Ler `squads/imoveis-instagram/output/research-output.md` para ter todos os dados disponíveis.
3. Selecionar o formato de carrossel mais adequado para o post:
   - Listagem: usar Listicle Visual (mostrar ambientes + dados) ou Antes e Depois (se houver reforma)
   - Engajamento: usar Editorial/Tese (dados de mercado), Listicle (dicas), Mito vs Realidade, ou Problema → Solução
4. Escrever 8-10 slides seguindo o formato selecionado:
   - Slide 1 (Cover): título em negrito, máx 20 palavras, usa o gancho selecionado
   - Slides 2-N (Conteúdo): headline em negrito + texto de suporte (40-80 palavras TOTAIS por slide)
   - Último slide (CTA): chamada para ação específica com @alexandre_padovam e CRECI 80543-F
5. Escrever a legenda:
   - Primeiros 125 chars: hook que funciona standalone (antes do "leia mais" do Instagram)
   - Corpo: expansão com quebras de linha (máx 3 linhas por parágrafo)
   - Fechamento: pergunta aberta que incentiva comentários
6. Selecionar 8-12 hashtags em mix estratégico:
   - 3-4 nicho Santos/litoral: #imoveissantos #corretordesantos #apartamentosantos
   - 3-4 médio alcance: #corretordeimoveis #imoveissp #venderimovel
   - 2-3 amplitude: #mercadoimobiliario #dicasdeimoveis
7. Salvar em `squads/imoveis-instagram/output/content-draft.md` no formato padrão.

## Output Format

```
=== FORMAT ===
[Nome do formato escolhido]

=== SLIDES ===

Slide 1 (Cover):
  Title: [Título em negrito — máx 20 palavras — usa o gancho selecionado]
  Photo: [Descrição/direcionamento da foto de capa]
  Background: [foto com overlay | dark | light]

Slide 2 ([Papel do slide]):
  Headline: [Texto em negrito — claim principal]
  Photo: [Descrição da foto, se aplicável]
  Supporting text: [Texto de suporte — 40-80 palavras totais com o headline]
  Accent keywords: [Palavras para destacar em cor accent]
  Background: [dark | light | accent]

[... todos os slides completos ...]

Slide N (CTA):
  CTA: [Chamada para ação específica — ex: "Quer saber o valor? Me manda uma mensagem!"]
  Handle: @alexandre_padovam | CRECI 80543-F
  Background: dark

=== CAPTION ===
[Primeiros 125 chars — hook standalone]

[Corpo com quebras de linha — parágrafos de máx 3 linhas]

[Pergunta final para gerar comentários]

=== HASHTAGS ===
#hashtag1 #hashtag2 #hashtag3 [8-12 total]
```

## Output Example

```
=== FORMAT ===
Editorial / Tese

=== SLIDES ===

Slide 1 (Cover):
  Title: A demanda por imóveis em Santos cresceu 34%. Mas esse ciclo não vai durar para sempre.
  Photo: Vista aérea de Santos ao pôr do sol com overlay navy
  Background: foto com overlay dark

Slide 2 (Contexto):
  Headline: Santos recebeu uma onda de compradores que não para de crescer
  Supporting text: Desde 2023, a busca por imóveis no litoral paulista por
  compradores de São Paulo Capital aumentou 34%, segundo o CRECI-SP. Santos
  lidera esse movimento pela proximidade com a Capital e pela qualidade de vida
  que o litoral oferece.
  Accent keywords: 34%, CRECI-SP
  Background: dark

Slide 3 (Insight 1):
  Headline: Quem tem apartamento em Santos está numa posição privilegiada
  Supporting text: Com mais compradores do que imóveis disponíveis, o vendedor
  tem poder de negociação que raramente aparece no mercado imobiliário. Mas essa
  janela depende do timing — e o melhor momento está acontecendo agora.
  Accent keywords: poder de negociação, timing
  Background: light

Slide 4 (Insight 2):
  Headline: A temporada de verão é o pico de valorização no litoral
  Supporting text: Imóveis anunciados entre setembro e novembro — antes do início
  da temporada — são vendidos em média 23% mais rápido e com melhor preço do que
  os anunciados no inverno. A preparação começa antes da temporada, não durante.
  Accent keywords: 23% mais rápido, setembro e novembro
  Background: dark

Slide 5 (Insight 3):
  Headline: Fotos profissionais podem acelerar sua venda em 32%
  Supporting text: Uma pesquisa da Zap Imóveis 2025 mostra que imóveis com fotos
  profissionais são vendidos até 32% mais rápido. No mercado digital, a primeira
  impressão acontece online — e ela determina se o comprador vai ligar ou ignorar.
  Accent keywords: 32%
  Background: light

Slide 6 (Insight 4):
  Headline: Documentação em ordem: o detalhe que fecha negócio mais rápido
  Supporting text: Imóveis com escritura, IPTU em dia e sem pendências no
  condomínio fecham 40% mais rápido. Organizar a documentação antes de anunciar
  elimina o principal motivo de desistência dos compradores na fase final.
  Accent keywords: 40% mais rápido
  Background: dark

Slide 7 (Síntese):
  Headline: Quem se prepara agora vende melhor, mais rápido e com mais tranquilidade
  Supporting text: Demanda alta, temporada chegando, compradores qualificados no
  mercado. Você tem tudo a favor — se agir no momento certo. Cada mês de espera
  é um mês de janela que se fecha.
  Background: light

Slide 8 (CTA):
  CTA: Se você tem um apartamento em Santos e está pensando em vender, vamos conversar antes que você perca o melhor momento do ano. Me manda uma mensagem! 📲
  Handle: @alexandre_padovam | CRECI 80543-F
  Background: dark

=== CAPTION ===
A maioria dos proprietários em Santos está deixando dinheiro na mesa
sem nem perceber.

Não porque o imóvel é ruim — mas porque ninguém explicou o timing.

Deslize para entender por que os próximos meses podem ser os mais
estratégicos para vender seu apartamento no litoral. 👇

O mercado está diferente. A demanda veio, o pico de temporada está
chegando, e quem se preparar agora vai vender melhor e mais rápido.

Você está pensando em vender? Me conta nos comentários ou me manda
uma mensagem direta.

=== HASHTAGS ===
#imoveissantos #venderapartamento #corretordeimoveis #mercadoimobiliario
#santossp #imoveisspbc #corretordesantos #apartamentosantos
#proprietariodeimovel #dicasdeimoveis
```

## Quality Criteria

- [ ] Formato de carrossel explicitamente escolhido e seguido
- [ ] Cover slide usa o gancho selecionado no step anterior
- [ ] 8-10 slides totais (mínimo 8, máximo 10)
- [ ] Cada slide: headline em negrito + texto de suporte (40-80 palavras totais)
- [ ] Último slide tem CTA com @alexandre_padovam e CRECI 80543-F
- [ ] Legenda: hook nos primeiros 125 chars funciona standalone
- [ ] Legenda termina com pergunta aberta
- [ ] 8-12 hashtags com mix de nicho Santos + médio alcance + amplitude
- [ ] Output salvo em squads/imoveis-instagram/output/content-draft.md

## Veto Conditions

Reject and redo if ANY are true:
1. CRECI 80543-F ou @alexandre_padovam ausentes do conteúdo
2. Qualquer slide tem menos de 40 palavras no total (headline + texto de suporte)
