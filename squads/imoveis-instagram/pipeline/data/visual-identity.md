# Design System — Alexandre Padovam
## Prime Santos Imóveis | Instagram Posts

---

## 1. Identidade de Marca

**Corretor:** Alexandre Padovam  
**CRECI:** 80543-F  
**Instagram:** @alexandre_padovam  
**Empresa:** Prime Santos Imóveis  
**Localização:** Santos-SP  
**Tom:** Profissional, consultivo, sofisticado

---

## 2. Viewport e Grid

| Propriedade     | Valor            |
|-----------------|------------------|
| Largura         | 1080px           |
| Altura          | 1440px           |
| Proporção       | 3:4 (portrait)   |
| Overflow        | hidden           |

### Espaçamento Base

| Elemento          | Valor  |
|-------------------|--------|
| Padding lateral   | 72px   |
| Padding topo/base | 64px   |
| Separador linha   | 4px    |
| Gap interno       | 24px   |

---

## 3. Paleta de Cores

| Nome        | Hex       | Uso                                      |
|-------------|-----------|------------------------------------------|
| Primary BG  | `#1B2A4A` | Fundo principal (slides dark)            |
| Accent      | `#C9A84C` | Dourado: destaques, handle, separadores  |
| Text        | `#FFFFFF` | Texto em fundo dark                      |
| Muted       | `#8A9BB8` | Texto secundário/apoio em slides dark    |
| Light BG    | `#F5F6FA` | Fundo de slides claros                   |
| Dark Text   | `#1B2A4A` | Texto em slides claros                   |

### Regras de Contraste
- Texto claro (#FFFFFF) apenas sobre fundos dark (#1B2A4A)
- Texto dark (#1B2A4A) apenas sobre fundos claros (#F5F6FA)
- Accent (#C9A84C) usado para highlights, nunca como fundo de texto longo
- Sempre garantir contraste mínimo WCAG AA

---

## 4. Tipografia

**Família:** `'Montserrat', sans-serif`  
**Import:** `@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;700&display=swap');`

| Nível   | Tamanho | Peso | Uso                            |
|---------|---------|------|--------------------------------|
| Hero    | 67px    | 700  | Título do cover (Slide 1)      |
| Heading | 48px    | 700  | Headlines de slides internos   |
| Body    | 34px    | 500  | Texto de apoio/descrição       |
| Caption | 24px    | 500  | Informações secundárias        |
| Handle  | 28px    | 700  | @alexandre_padovam (accent)    |

**Tamanhos mínimos absolutos (nunca abaixo de):**
- Texto legível principal: 24px
- Texto de apoio/metadados: 20px

---

## 5. Componentes de Branding

### Header (todos os slides)
- `@alexandre_padovam` em `#C9A84C`, `28px`, `700`
- Posição: topo direito, dentro do padding de 64px
- Presente em **TODOS os 9 slides**, sem exceção

### Separador de Headline
- Linha horizontal, `4px` de altura
- Cor: `#C9A84C`
- Largura: 80px (decorativo) ou 100% do container de texto
- Posição: logo abaixo da headline

### Footer CTA (Slide 9 apenas)
- `@alexandre_padovam` em `#C9A84C`
- `CRECI 80543-F` em `#8A9BB8` ou `#FFFFFF`
- Centralizado na base

---

## 6. Estrutura de Layout por Tipo de Slide

### Dark Slides (#1B2A4A)
- Slides: 1 (Cover), 2, 4, 6, 8, 9
- Background: `#1B2A4A`
- Texto principal: `#FFFFFF`
- Texto muted: `#8A9BB8`
- Accent keywords: `#C9A84C`

### Light Slides (#F5F6FA)
- Slides: 3, 5, 7
- Background: `#F5F6FA`
- Texto principal: `#1B2A4A`
- Texto muted: `#4A5B78`
- Accent keywords: `#C9A84C` (ou `#1B2A4A` bold)

---

## 7. Regras de HTML

- Arquivo auto-contido: todo CSS no `<style>` do `<head>`
- Única dependência externa: Google Fonts via `@import`
- Proibido: JavaScript, CDNs, imagens externas, iframes
- Body: `width: 1080px; height: 1440px; overflow: hidden; margin: 0; padding: 0`
- Sem numeração de slides no HTML (nunca "3/8" ou "Slide 3")

---

## 8. Checklist de Qualidade por Slide

- [ ] @alexandre_padovam visível em #C9A84C
- [ ] Nenhum texto abaixo de 20px
- [ ] Cores corretas para o tipo de slide (dark/light)
- [ ] Sem numeração de slide
- [ ] Sem dependências externas além do Google Fonts
- [ ] Padding lateral 72px respeitado
- [ ] Separador accent após headline

---

*Design System versão 1.0 — Maio 2026*
