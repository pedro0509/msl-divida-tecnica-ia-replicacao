# Pacote de replicação: práticas de ES para a dívida técnica no desenvolvimento assistido por IA generativa

Material de replicação do mapeamento sistemático da literatura feito no Programa de Pós-Graduação em Ciência da Computação da UTFPR, campus Campo Mourão. O protocolo completo está em [`protocolo/protocolo.md`](protocolo/protocolo.md).

Os PDFs e os textos completos dos estudos **não** estão aqui, porque pertencem às editoras. Cada estudo é identificado pelo DOI (ou chave) em `dados/1-registros/registros.csv` e `dados/4-selecao-final/incluidos-final.csv`, e pode ser obtido nas bases. Também foram retirados os resumos dos registros.

## Conteúdo

| Pasta | O que tem |
|---|---|
| `protocolo/` | Protocolo (objetivo, RQs, *string*, bases, critérios, etapas), ficha de extração e valores permitidos de cada campo |
| `prompts/` | *Prompts* dos dois juízes LLM: triagem (rodadas 1 e 2 e registro avulso) e leitura do texto completo |
| `dados/1-registros/` | Os 300 registros da biblioteca (id, DOI ou chave, título, ano, base) e os 117 excluídos por tipo |
| `dados/2-triagem/` | Decisão final de cada registro, divergências e saídas dos juízes por rodada, incluindo a repetição da rodada 1 (reprodutibilidade) |
| `dados/3-texto-completo/` | Decisões, divergências, textos indisponíveis e as fichas de cada juiz (com o trecho do artigo usado como evidência) |
| `dados/4-selecao-final/` | Os 50 estudos incluídos (CSV e BibTeX sem resumo) e a conferência da extração |
| `dados/5-classificacao/` | Classificação final de cada estudo nas RQs, campos extraídos e taxonomia |

## Identificadores

Os estudos usam ids `lib-NNN`, atribuídos na ordem da biblioteca, e são os mesmos em todos os arquivos.

## Números principais

- 300 registros; 117 excluídos por tipo; 121 na triagem por título e resumo; 62 para o texto completo; 3 sem texto; 50 incluídos.
- Triagem: kappa 0,69 (rodada 1) e 0,65 (rodada 2). Texto completo: concordância de 86,4%, kappa 0,17, PABAK 0,73.

## Licença

Este pacote está sob a licença [Creative Commons Atribuição 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.pt-br). Pode ser copiado, adaptado e redistribuído, desde que citada a fonte. O texto completo está em [`LICENSE`](LICENSE).
