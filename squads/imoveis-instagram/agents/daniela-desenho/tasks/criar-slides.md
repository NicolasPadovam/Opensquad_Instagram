---
task: "Criar Slides"
order: 1
input: |
  - content_draft: squads/imoveis-instagram/output/content-draft.md
  - company_context: _opensquad/_memory/company.md
output: |
  - slide_jpgs: squads/imoveis-instagram/output/images/slide-NN.jpg (um por slide)
  - visual_identity: squads/imoveis-instagram/pipeline/data/visual-identity.md
---

# Criar Slides

Transforma o conteúdo escrito em slides visuais HTML/CSS, renderiza via Playwright e salva como JPEG. Mantém a identidade visual do Alexandre Padovam (navy + dourado + Montserrat) em todos os slides.

## Process

1. Ler `squads/imoveis-instagram/output/content-draft.md` para obter o conteúdo completo dos slides.

2. Definir e documentar o Design System Alexandre Padovam em `squads/imoveis-instagram/pipeline/data/visual-identity.md`:
   ```
   Cores: Primary #1B2A4A (navy), Accent #C9A84C (dourado), Text #FFFFFF, Muted #8A9BB8, Light BG #F5F6FA
   Tipografia: 'Montserrat', Hero 67px/700, Heading 48px/700, Body 34px/500, Caption 24px/500
   Viewport: 1080 x 1440 px
   Padding: 72px lateral, 64px topo/base
   Branding: @alexandre_padovam em #C9A84C em todos os slides, CRECI 80543-F no slide CTA
   ```

3. Gerar o HTML/CSS do Slide 1 (cover): arquivo auto-contido com @import do Google Fonts Montserrat, body exatamente 1080x1440, CSS inline, sem dependências externas, sem JavaScript, sem numeração de slide.

4. Renderizar Slide 1 via Playwright: navegar para o arquivo HTML, redimensionar viewport para 1080x1440, tirar screenshot. Ler a imagem resultante e verificar visualmente: texto legível, cores corretas, layout equilibrado, @alexandre_padovam visível.

5. **Se Slide 1 passou**: gerar HTML para todos os slides restantes usando o mesmo design system. Alternar fundos dark/light entre slides para ritmo visual.

6. Renderizar todos os slides restantes via Playwright (mesmo processo do Slide 1).

7. Salvar todos os screenshots como JPEG em `squads/imoveis-instagram/output/images/`:
   - slide-01.jpg (cover), slide-02.jpg, ..., slide-NN.jpg (CTA)

8. Confirmar que todos os arquivos foram salvos e listá-los no output.

## Output Format

```html
<!-- Exemplo estrutural de um slide HTML -->
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@500;700&display=swap');
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      width: 1080px; height: 1440px; overflow: hidden;
      background: #1B2A4A;
      font-family: 'Montserrat', sans-serif;
      display: flex; flex-direction: column;
      padding: 64px 72px;
    }
    /* ... resto do CSS inline ... */
  </style>
</head>
<body>
  <!-- conteúdo do slide -->
</body>
</html>
```

## Output Example

```
DESIGN SYSTEM — Alexandre Padovam Instagram
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Platform: Instagram Carousel
Viewport: 1080 x 1440

Colors:
  Primary BG:  #1B2A4A (navy escuro)
  Accent:      #C9A84C (dourado)
  Text:        #FFFFFF
  Muted:       #8A9BB8
  Light BG:    #F5F6FA
  Dark Text:   #1B2A4A (para slides claros)

Typography:
  Family:   'Montserrat'
  Hero:     67px / 700 (cover slide)
  Heading:  48px / 700
  Body:     34px / 500
  Caption:  24px / 500
  Handle:   28px / 700 / #C9A84C

Branding:
  @alexandre_padovam em #C9A84C em todos os slides
  CRECI 80543-F em caption no slide CTA
  Linha accent (4px, #C9A84C) como separador após headlines
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SLIDE 1 — Cover (slide-01.jpg):
  Background: navy (#1B2A4A)
  Handle: @alexandre_padovam (28px, dourado, topo esquerdo)
  Hero text: "A demanda por imóveis em Santos cresceu 34%.
              Mas esse ciclo não vai durar para sempre."
  (67px, branco, centralizado)
  Linha accent: 4px, dourado, abaixo do hero
  Swipe indicator: "Deslize →" (24px, muted, canto inferior)

SLIDE 2 — Contexto (slide-02.jpg):
  Background: navy
  Handle: @alexandre_padovam (topo)
  Headline: "Santos recebeu uma onda de compradores que não para de crescer"
  (48px, branco, negrito)
  Linha accent
  Body text: "Desde 2023, a busca por imóveis no litoral..." (34px, branco)
  Accent words: "34%", "CRECI-SP" em #C9A84C

[... slides 3-7 alternando dark/light ...]

SLIDE 8 — CTA (slide-08.jpg):
  Background: navy
  Handle: @alexandre_padovam (topo, dourado)
  CTA text: "Se você tem um apartamento em Santos..."
  CRECI: CRECI 80543-F (caption, muted)

ARQUIVOS SALVOS:
  squads/imoveis-instagram/output/images/slide-01.jpg
  squads/imoveis-instagram/output/images/slide-02.jpg
  squads/imoveis-instagram/output/images/slide-03.jpg
  squads/imoveis-instagram/output/images/slide-04.jpg
  squads/imoveis-instagram/output/images/slide-05.jpg
  squads/imoveis-instagram/output/images/slide-06.jpg
  squads/imoveis-instagram/output/images/slide-07.jpg
  squads/imoveis-instagram/output/images/slide-08.jpg
```

## Quality Criteria

- [ ] Design system documentado em visual-identity.md antes de qualquer slide
- [ ] Slide 1 renderizado e verificado antes do batch
- [ ] Viewport body exatamente 1080x1440 em todos os HTMLs
- [ ] Todos os fontes: Hero >= 67px, Heading >= 48px, Body >= 34px, Caption >= 24px
- [ ] @alexandre_padovam em #C9A84C em todos os slides
- [ ] CRECI 80543-F no slide CTA (último)
- [ ] Sem numeração de slides no HTML
- [ ] Todos os slides salvos como JPEG em output/images/

## Veto Conditions

Reject and redo if ANY are true:
1. Qualquer texto legível tem fonte abaixo de 20px
2. @alexandre_padovam ausente em algum slide
