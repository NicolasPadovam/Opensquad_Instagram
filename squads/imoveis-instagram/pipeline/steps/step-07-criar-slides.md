---
execution: subagent
agent: daniela-desenho
inputFile: squads/imoveis-instagram/output/content-draft.md
outputFile: squads/imoveis-instagram/output/images/
model_tier: powerful
---

# Step 07: Criar Slides Visuais

A Daniela Desenho transforma o conteúdo aprovado em slides HTML/CSS (1080x1440px), renderiza cada um via Playwright e salva como JPEG. Mantém o design system do Alexandre Padovam: navy + dourado + Montserrat.

## Context Loading

Load these files before executing:
- `squads/imoveis-instagram/output/content-draft.md` — conteúdo dos slides aprovado pelo usuário
- `_opensquad/_memory/company.md` — perfil visual e posicionamento do Alexandre Padovam
- `squads/imoveis-instagram/pipeline/data/domain-framework.md` — seção Design System Alexandre Padovam
- `squads/imoveis-instagram/pipeline/data/anti-patterns.md` — erros de design a evitar

## Instructions

### Process

1. Ler `squads/imoveis-instagram/output/content-draft.md` para extrair todos os slides (texto de cada slide, fotos indicadas, backgrounds).

2. Documentar o Design System em `squads/imoveis-instagram/pipeline/data/visual-identity.md` antes de criar qualquer HTML:
   - Paleta: Primary #1B2A4A, Accent #C9A84C, Text #FFFFFF, Muted #8A9BB8, Light BG #F5F6FA
   - Tipografia: Montserrat, Hero 67px/700, Heading 48px/700, Body 34px/500, Caption 24px/500
   - Branding: @alexandre_padovam em #C9A84C em todos os slides, CRECI 80543-F no slide CTA

3. Gerar HTML auto-contido para o Slide 1 (cover):
   - body: width 1080px, height 1440px, overflow hidden
   - @import Montserrat do Google Fonts
   - CSS inline apenas, sem CDN, sem JS, sem imagens externas
   - Sem numeração de slide

4. Renderizar Slide 1: navegar para o arquivo, resize viewport 1080x1440, screenshot. Verificar visualmente: texto legível, cores corretas, @alexandre_padovam visível.

5. **Apenas se Slide 1 passou**: gerar HTML para todos os slides restantes, alternando fundos dark (#1B2A4A) e light (#F5F6FA) para ritmo visual.

6. Renderizar todos os slides restantes. Salvar como slide-01.jpg, slide-02.jpg... em `squads/imoveis-instagram/output/images/`.

7. Listar todos os arquivos gerados com confirmação de salvamento.

## Output Format

```
DESIGN SYSTEM — Alexandre Padovam
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[Documentação do design system]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SLIDE 1 VERIFICADO: [sim/não — descrição do que foi verificado]

SLIDES GERADOS:
  squads/imoveis-instagram/output/images/slide-01.jpg — [ambiente/tema]
  squads/imoveis-instagram/output/images/slide-02.jpg — [ambiente/tema]
  [...todos os slides...]

TOTAL: N slides JPEG salvos
```

## Output Example

```
DESIGN SYSTEM — Alexandre Padovam
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Platform: Instagram Carousel
Viewport: 1080 x 1440
Slides: 8

Colors:
  Primary: #1B2A4A (navy)
  Accent:  #C9A84C (dourado)
  Text:    #FFFFFF
  Muted:   #8A9BB8
  Light:   #F5F6FA

Typography:
  Montserrat, Hero 67px/700, Heading 48px/700, Body 34px/500
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SLIDE 1 VERIFICADO: sim — texto em branco 67px legível, navy #1B2A4A como
fundo, @alexandre_padovam em dourado visível no topo, hierarquia clara.

SLIDES GERADOS:
  squads/imoveis-instagram/output/images/slide-01.jpg — cover (navy, hook)
  squads/imoveis-instagram/output/images/slide-02.jpg — contexto (dark)
  squads/imoveis-instagram/output/images/slide-03.jpg — insight 1 (light)
  squads/imoveis-instagram/output/images/slide-04.jpg — insight 2 (dark)
  squads/imoveis-instagram/output/images/slide-05.jpg — insight 3 (light)
  squads/imoveis-instagram/output/images/slide-06.jpg — insight 4 (dark)
  squads/imoveis-instagram/output/images/slide-07.jpg — síntese (light)
  squads/imoveis-instagram/output/images/slide-08.jpg — CTA (dark, dourado)

TOTAL: 8 slides JPEG salvos
```

## Veto Conditions

Reject and redo if ANY are true:
1. Qualquer texto legível usa fonte abaixo de 20px
2. @alexandre_padovam ausente em algum slide

## Quality Criteria

- [ ] Design system documentado antes do primeiro slide
- [ ] Slide 1 verificado visualmente antes do batch
- [ ] Todos os slides: Body >= 34px, Caption >= 24px, Heading >= 48px
- [ ] @alexandre_padovam em accent color em todos os slides
- [ ] CRECI 80543-F no slide CTA
- [ ] Slides salvos como JPEG com nomes padronizados (slide-01.jpg...)
- [ ] Sem dependências externas além de Google Fonts @import
