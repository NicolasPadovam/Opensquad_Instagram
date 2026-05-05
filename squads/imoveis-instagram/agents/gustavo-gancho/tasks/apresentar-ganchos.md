---
task: "Apresentar Ganchos"
order: 1
input: |
  - research_output: Briefing de squads/imoveis-instagram/output/research-output.md
  - tone_of_voice: Opções de tom de pipeline/data/tone-of-voice.md
output: |
  - hook_options: 3 opções de gancho apresentadas ao usuário via AskUserQuestion
  - selected_hook: Gancho escolhido pelo usuário (capturado via AskUserQuestion)
---

# Apresentar Ganchos

Gera 3 opções distintas de gancho para o post, cada uma usando um driver emocional e formato estrutural diferente. Apresenta as opções ao usuário via AskUserQuestion e aguarda a seleção antes de prosseguir.

## Process

1. Ler `squads/imoveis-instagram/output/research-output.md` para absorver os dados/insights disponíveis.
2. Ler `squads/imoveis-instagram/pipeline/data/tone-of-voice.md` para apresentar as opções de tom.
3. Executar silenciosamente o Diagnóstico Pré-Escrita:
   - Nível de consciência do proprietário (geralmente: Solution Aware para vendedores — sabem que podem vender, não sabem por que agir agora com o Alexandre)
   - Identificar o dado/insight mais impactante do research-output para base dos ganchos
4. Gerar 3 ganchos com as seguintes restrições:
   - **Gancho A**: Driver emocional de medo de perda ou urgência + formato de dado/estatística
   - **Gancho B**: Driver emocional de status/conquista + formato de afirmação contrária ou provocativa
   - **Gancho C**: Driver emocional de segurança/controle + formato de pergunta aberta ou micro-história
   - Cada gancho: máximo 20 palavras para o texto do cover slide
5. Apresentar via AskUserQuestion:
   - Questão 1: "Qual tom de voz para este post?" com as 6 opções de tone-of-voice.md
   - Questão 2: "Qual gancho você prefere?" com os 3 ganchos gerados (máx 4 opções — incluir os 3 ganchos + "Nenhum desses — vou descrever outro")
6. Registrar as escolhas para uso no Passo B (criar-conteudo-completo.md).

## Output Format

```
=== GANCHOS PARA APROVAÇÃO ===

POST: [tipo] — [tema ou nome do imóvel]

GANCHO A (Driver: [driver emocional] | Formato: [tipo de estrutura]):
Texto do cover: "[texto exato, máx 20 palavras]"
Rationale: [1 frase explicando por que vai funcionar para proprietários de Santos]

GANCHO B (Driver: [driver emocional] | Formato: [tipo de estrutura]):
Texto do cover: "[texto exato, máx 20 palavras]"
Rationale: [1 frase explicando por que vai funcionar]

GANCHO C (Driver: [driver emocional] | Formato: [tipo de estrutura]):
Texto do cover: "[texto exato, máx 20 palavras]"
Rationale: [1 frase explicando por que vai funcionar]

[Apresentar via AskUserQuestion: Tom de voz + Seleção do gancho]
```

## Output Example

```
=== GANCHOS PARA APROVAÇÃO ===

POST: Engajamento — Timing para vender apartamento em Santos

GANCHO A (Driver: Medo de perda | Formato: Dado/Estatística):
Texto do cover: "A demanda por imóveis em Santos cresceu 34%. Mas esse ciclo não vai durar para sempre."
Rationale: O dado real do CRECI-SP cria credibilidade imediata; "não vai durar" aciona o medo de perder a janela sem ser alarmista.

GANCHO B (Driver: Status/Conquista | Formato: Afirmação contrária):
Texto do cover: "Todo mundo quer comprar imóvel. O dinheiro de verdade está em quem sabe quando vender."
Rationale: Inverte o senso comum do mercado imobiliário; posiciona o proprietário como alguém com vantagem estratégica.

GANCHO C (Driver: Segurança/Controle | Formato: Pergunta direta):
Texto do cover: "Você sabe qual é o momento ideal para vender seu apartamento em Santos?"
Rationale: Pergunta que nenhum proprietário consegue ignorar; cria abertura para a educação que vem nos slides seguintes.

[AskUserQuestion aparece aqui]
```

## Quality Criteria

- [ ] 3 ganchos gerados com drivers emocionais diferentes entre si
- [ ] Cada gancho tem formato estrutural diferente (dado, afirmação contrária, pergunta, etc.)
- [ ] Cada gancho acompanhado de rationale de 1 frase
- [ ] Texto de cada gancho tem máximo 20 palavras
- [ ] Tom de voz apresentado ao usuário via AskUserQuestion
- [ ] Usuário fez seleção antes de prosseguir (nunca escrever conteúdo completo antes da escolha)

## Veto Conditions

Reject and redo if ANY are true:
1. Dois ou mais ganchos usam o mesmo driver emocional
2. O conteúdo completo foi escrito antes da confirmação do gancho pelo usuário
