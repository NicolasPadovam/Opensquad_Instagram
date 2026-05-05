---
task: "Pesquisar Conteúdo"
order: 1
input: |
  - tipo_de_post: "listagem" ou "engajamento" (de research-focus.md)
  - url_ou_tema: URL do apartamento na Prime Santos OU tema para pesquisa de engajamento
output: |
  - research_output: Briefing estruturado em squads/imoveis-instagram/output/research-output.md
---

# Pesquisar Conteúdo

Coleta os dados necessários para o post. Para posts de listagem, busca dados e fotos do apartamento no site da Prime Santos Imóveis. Para posts de engajamento, pesquisa insights de mercado imobiliário com foco em proprietários que desejam vender.

## Process

1. Ler `squads/imoveis-instagram/output/research-focus.md` para identificar o tipo de post (listagem ou engajamento) e a URL ou tema correspondente.

2. **SE tipo = listagem:**
   a. Usar `WebFetch` na URL da Prime Santos para carregar a página do apartamento.
   b. Extrair: nome do empreendimento, bairro/localização, área em m², número de quartos, número de banheiros, vagas de garagem, andar, valor de venda (se disponível), valor do condomínio (se disponível), descrição, diferenciais do imóvel e lazer do condomínio.
   c. Usar `image-fetcher` (modo screenshot ou extração de URLs) para capturar as fotos do apartamento disponíveis na listagem. Listar cada foto com descrição do ambiente que ela mostra.
   d. Se a página não carregar ou retornar erro, reportar: qual URL foi tentada, qual erro ocorreu, e sugerir que o usuário verifique o link.

3. **SE tipo = engajamento:**
   a. Executar 2-3 queries no WebSearch focadas no tema informado (ex: se o tema é "valorizar apartamento antes de vender", buscar "como valorizar imóvel antes de vender Santos 2026" e "pequenas reformas alto ROI imóvel venda").
   b. Extrair de cada resultado: 1-2 estatísticas com fontes verificáveis, insights acionáveis para proprietários, vocabulário do nicho imobiliário relevante.
   c. Selecionar os 3-5 melhores insights (não duplicados) com suas fontes.

4. Estruturar e salvar o briefing em `squads/imoveis-instagram/output/research-output.md` seguindo o Output Format abaixo.

5. Confirmar que o arquivo foi salvo com todos os campos necessários.

## Output Format

```yaml
TIPO: listagem | engajamento

# === PARA LISTAGEM ===
EMPREENDIMENTO: nome do edifício/empreendimento
LOCALIZAÇÃO: bairro, cidade, estado
ÁREA: X m²
QUARTOS: N (especificar suítes se houver)
BANHEIROS: N
VAGAS: N (coberta/descoberta)
ANDAR: N° andar
VALOR: R$ X.XXX.XXX (ou "não informado")
CONDOMÍNIO: R$ X.XXX/mês (ou "não informado")
DIFERENCIAIS: lista de diferenciais (varanda, vista, lazer, etc.)
DESCRIÇÃO_ORIGINAL: texto original da listagem (máx 300 chars)
FOTOS:
  - arquivo: nome_arquivo.jpg | ambiente: descrição do ambiente
  - arquivo: nome_arquivo.jpg | ambiente: descrição do ambiente
LINK_ORIGINAL: URL completa da listagem

# === PARA ENGAJAMENTO ===
TEMA: tema pesquisado
INSIGHTS:
  - dado: descrição do insight
    fonte: nome da fonte
  - dado: descrição do insight
    fonte: nome da fonte
VOCABULÁRIO: termos profissionais relevantes para o tema
FONTES_COMPLETAS:
  - url: URL da fonte
    titulo: título do artigo/pesquisa
```

## Output Example

```yaml
TIPO: listagem

EMPREENDIMENTO: Residencial Horizonte
LOCALIZAÇÃO: Gonzaga, Santos - SP
ÁREA: 92 m²
QUARTOS: 3 (sendo 1 suíte master)
BANHEIROS: 2
VAGAS: 1 (coberta)
ANDAR: 11° andar
VALOR: R$ 680.000
CONDOMÍNIO: R$ 1.100/mês
DIFERENCIAIS:
  - Vista lateral para o mar
  - Varanda gourmet com churrasqueira
  - Armários planejados nos quartos
  - Condomínio com piscina, academia e salão de festas
  - Portaria 24h
  - Reformado em 2024
DESCRIÇÃO_ORIGINAL: Excelente apartamento no coração do Gonzaga, 3 quartos sendo 1 suíte, varanda gourmet. Condomínio completo com lazer para toda a família. Pronto para morar.
FOTOS:
  - arquivo: foto_fachada.jpg | ambiente: fachada do edifício
  - arquivo: foto_sala.jpg | ambiente: sala de estar com sofá e janelas amplas
  - arquivo: foto_quarto_suite.jpg | ambiente: suíte master com armários embutidos
  - arquivo: foto_varanda.jpg | ambiente: varanda gourmet com churrasqueira
  - arquivo: foto_piscina.jpg | ambiente: área de lazer com piscina
LINK_ORIGINAL: https://primesantosimoveis.com.br/imovel/residencial-horizonte-gonzaga
```

## Quality Criteria

- [ ] Para listagem: mínimo 5 campos preenchidos (localização, área, quartos, ao menos 1 diferencial, ao menos 1 foto)
- [ ] Para engajamento: mínimo 3 insights com fontes verificáveis
- [ ] Nenhum dado inventado ou estimado — todos extraídos de fontes verificáveis
- [ ] Output salvo em squads/imoveis-instagram/output/research-output.md
- [ ] Para listagem: URL original registrada no briefing

## Veto Conditions

Reject and redo if ANY are true:
1. Qualquer dado numérico (área, preço, quartos) foi estimado e não extraído diretamente da listagem
2. O briefing de engajamento contém estatísticas sem fonte verificável
