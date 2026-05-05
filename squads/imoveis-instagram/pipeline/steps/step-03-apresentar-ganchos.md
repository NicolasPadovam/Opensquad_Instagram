---
execution: inline
agent: gustavo-gancho
inputFile: squads/imoveis-instagram/output/research-output.md
---

# Step 03: Apresentar Ganchos

O Gustavo Gancho gera 3 opções de gancho para o post, cada uma com driver emocional e formato estrutural diferentes. Apresenta as opções via AskUserQuestion junto com as opções de tom de voz e aguarda a seleção do usuário.

## Context Loading

Load these files before executing:
- `squads/imoveis-instagram/output/research-output.md` — dados do apartamento ou insights de engajamento
- `squads/imoveis-instagram/pipeline/data/tone-of-voice.md` — 6 opções de tom de voz
- `squads/imoveis-instagram/pipeline/data/research-brief.md` — contexto do mercado e do público-alvo
- `_opensquad/_memory/company.md` — perfil e posicionamento do Alexandre Padovam

## Instructions

### Process

1. Ler o research-output.md e identificar o dado/insight mais impactante disponível.

2. Executar silenciosamente o Diagnóstico Pré-Escrita:
   - Nível de consciência do proprietário (geralmente Solution Aware)
   - Driver emocional mais relevante para o tipo de conteúdo

3. Gerar 3 ganchos distintos:
   - **Gancho A**: Driver de medo/urgência + formato de dado ou estatística
   - **Gancho B**: Driver de status/conquista + formato de afirmação contrária ou provocativa
   - **Gancho C**: Driver de segurança/controle + formato de pergunta ou micro-história
   - Cada gancho: texto exato do cover (máx 20 palavras) + rationale de 1 frase

4. Apresentar via AskUserQuestion (2 perguntas combinadas se o limite de 4 opções permitir):
   - Pergunta 1: "Qual tom de voz para este post?" (6 opções de tone-of-voice.md — mostrar apenas as 4 primeiras se necessário, com "Outros tons" como opção)
   - Pergunta 2: "Qual gancho você prefere?" (3 ganchos + "Nenhum desses")

5. Registrar as escolhas para uso no Step 5.

## Output Format

```
=== GANCHOS — [TIPO DO POST] ===

Dados disponíveis: [resumo do insight principal do research-output]

GANCHO A (Driver: [driver] | Formato: [tipo]):
Cover: "[texto exato — máx 20 palavras]"
Rationale: [1 frase]

GANCHO B (Driver: [driver] | Formato: [tipo]):
Cover: "[texto exato — máx 20 palavras]"
Rationale: [1 frase]

GANCHO C (Driver: [driver] | Formato: [tipo]):
Cover: "[texto exato — máx 20 palavras]"
Rationale: [1 frase]

[AskUserQuestion: Tom de voz + Seleção do gancho]
```

## Output Example

```
=== GANCHOS — ENGAJAMENTO (timing para vender em Santos) ===

Dados disponíveis: Demanda por imóveis no litoral cresceu 34% (CRECI-SP);
temporada de verão começa em novembro; imóveis bem preparados vendem 23%
mais rápido.

GANCHO A (Driver: Medo de perda | Formato: Dado/Estatística):
Cover: "A demanda por imóveis em Santos cresceu 34%. Mas esse ciclo não vai durar para sempre."
Rationale: Dado real do CRECI-SP cria credibilidade; "não vai durar" aciona medo de perder janela sem ser alarmista.

GANCHO B (Driver: Status/Conquista | Formato: Afirmação contrária):
Cover: "Todo mundo quer comprar imóvel. O dinheiro de verdade está em quem sabe quando vender."
Rationale: Inverte o senso comum; posiciona o proprietário como detentor de vantagem estratégica que poucos entendem.

GANCHO C (Driver: Segurança/Controle | Formato: Pergunta direta):
Cover: "Você sabe qual é o momento ideal para vender seu apartamento em Santos?"
Rationale: Pergunta que proprietários não conseguem ignorar; abre a conversa educativa que justifica a confiança no Alexandre.

[AskUserQuestion apresentado aqui para tom de voz + seleção do gancho]
```

## Veto Conditions

Reject and redo if ANY are true:
1. Dois ou mais ganchos usam o mesmo driver emocional
2. O Step 5 (conteúdo completo) começou antes da seleção do gancho pelo usuário

## Quality Criteria

- [ ] 3 ganchos com drivers emocionais diferentes
- [ ] 3 ganchos com formatos estruturais diferentes
- [ ] Cada gancho tem rationale de 1 frase
- [ ] Tom de voz apresentado ao usuário
- [ ] Usuário selecionou gancho antes do pipeline prosseguir
