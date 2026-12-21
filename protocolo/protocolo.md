# Protocolo do mapeamento

## Objetivo

Identificar e caracterizar, por meio de um mapeamento sistemático da literatura, as práticas de Engenharia de Software (ES), consagradas ou emergentes, empregadas para prevenir, identificar, monitorar e mitigar os impactos do desenvolvimento assistido por IA generativa sobre a dívida técnica e a qualidade de software, bem como as evidências apresentadas para avaliá-las.

## Questões de pesquisa

Questão principal: quais práticas de ES são empregadas para prevenir, identificar, monitorar e mitigar os impactos do desenvolvimento assistido por IA generativa sobre a dívida técnica e a qualidade de software?

| RQ | Tema | Pergunta |
|---|---|---|
| RQ1 | Origem | Em quais atividades do desenvolvimento o uso de IA generativa está associado ao surgimento de dívida técnica? |
| RQ2 | Tipos | Quais tipos de dívida técnica surgem nesse contexto, e como são identificados: explicitamente, como dívida técnica, ou por *proxies*, como *code smells*, alertas de análise estática e métricas? |
| RQ3 | Qualidade | Quais atributos de qualidade são investigados como afetados por essa dívida? |
| RQ4 | Práticas | Quais práticas, métodos ou ferramentas de ES são empregados, e em quais atividades de gestão de dívida técnica atuam? |
| RQ5 | Avaliação | Como essas práticas são avaliadas, com quais métodos empíricos e métricas? |

## Busca

Feita em 3 de novembro de 2026, na busca simples de cada base, com a mesma *string*:

```
("AI-assisted software development" OR "AI-assisted coding" OR
 "LLMs for software engineering" OR "AI code generation")
AND ("technical debt" OR "maintainability" OR "code smells")
AND ("software engineering practices" OR "code review" OR "testing"
     OR "refactoring")
```

| Base | Campos | Filtros | Registros |
|---|---|---|---|
| ACM Digital Library | todos os campos (*All*), coleção de texto completo | publicação eletrônica de 2023 a 2026 | 242 |
| Springer Link | texto completo | artigo de periódico e de conferência; 2022 a 2026 | 49 |
| Scopus | `TITLE-ABS-KEY` | artigo de periódico e de conferência; 2022 a 2026 | 9 |
| IEEE Xplore | metadados | 2022 a 2026 | 8 |
| Inclusão manual | | | 4 |
| Duplicados | | | −12 |
| **Total** | | | **300** |

Nenhum registro de 2022 foi retornado. Onze resultados da Springer com ano 2027, ainda não publicados, não foram importados.

## Critérios

Inclusão: o estudo deve atender aos dois requisitos.

- **(A)** usar IA generativa (LLM, assistente de código ou agente de código) no desenvolvimento de software;
- **(B)** ter como foco a dívida técnica ou a qualidade interna do que é produzido com IA (*code smells*, legibilidade, complexidade, duplicação, modularidade, arquitetura, documentação do código, defeitos), ou práticas de ES para controlar essa qualidade (testes, revisão de código, refatoração, análise estática, governança ou processo). Testes contam sempre, mesmo quando o código testado não foi gerado por IA.

Exclusão:

| Código | Critério |
|---|---|
| E1 | Não envolve IA generativa no desenvolvimento de software. |
| E2 | IA generativa fora do desenvolvimento de software, ou o objeto de estudo é o próprio sistema de IA (teste de modelos, MLOps), e não o software produzido com ela. |
| E3 | Não apresenta um estudo: volume de anais, editorial, *keynote*, tutorial, pôster, resumo estendido, proposta de tese sem resultados ou artigo de opinião sem método e resultados. |
| E4 | Idioma diferente de inglês e português. |
| E5 | Desenvolvimento com IA sem relação com qualidade ou dívida técnica (só produtividade, adoção, experiência ou ensino). |
| E6 | Estudo secundário: revisão sistemática, mapeamento, revisão multivocal ou de literatura cinzenta. |
| E7 | O único aspecto de qualidade tratado é segurança, eficiência energética, desempenho ou acessibilidade, sem relação com manutenibilidade, dívida, testes, revisão ou refatoração. |
| TI | Texto completo indisponível. |

Na triagem por título e resumo havia também "talvez": T1 (qualidade ou dívida só como aspecto secundário) e T2 (resumo insuficiente para decidir).

## Seleção

Dois juízes independentes baseados em LLM, com o mesmo *prompt* (pasta `prompts/`) e a mesma entrada, sem ver a saída um do outro:

- **Juiz A:** `claude-opus-5-5` no Claude Code (versões 2.1.323 a 2.1.345).
- **Juiz B:** Gemini 3.8 Flash (High) na rodada 1 da triagem; Gemini 4 Hydrogen (Medium) na rodada 2 e no texto completo, pelo Antigravity (`agy`, versões 1.5.15 a 1.6.0).

Etapas:

1. **Exclusão por tipo, por script:** 117 volumes de anais e *tech briefs* (`dados/1-registros/excluidos-por-tipo.json`).
2. **Rodada 1 da triagem (182 registros):** concordância de 79,7%, kappa 0,69. Os 42 registros excluídos pelos dois juízes saíram. A rodada foi repetida com o mesmo *prompt* para medir a reprodutibilidade de cada juiz: Claude 87,4% (kappa 0,81) e Gemini 90,1% (kappa 0,84).
3. **Rodada 2 (140 registros, *prompt* revisado, com E6 e E7):** concordância de 77,1%, kappa 0,65. Regras:
   - concordância: vale a decisão comum;
   - "talvez" pelos dois, ou "talvez" por um e "excluir" pelo outro: excluir;
   - um juiz incluiu e o outro não: arbitragem pelo autor (17 casos: 6 incluídos e 11 excluídos).
4. **Registro avulso:** o registro acrescentado em 23 de novembro foi avaliado à parte pelos dois juízes com o *prompt* da rodada 2 e excluído pela regra (talvez/T1 dos dois).
5. **Texto completo:** 62 estudos; 3 sem texto (TI); 59 lidos pelos dois juízes, com trecho do artigo como evidência de cada decisão. Concordância de 86,4%, kappa 0,17, PABAK 0,73 (o juiz B incluiu 58 dos 59).
6. **Conferência da extração:** os 6 campos de classificação das RQs de cada ficha foram conferidos pelo autor contra uma classificação proposta. Um estudo saiu por só recomendar práticas. **Lista final: 50 estudos.**

## Extração e classificação

A ficha está em `ficha-extracao.md` e os valores permitidos em `campos-rq.json`. A classificação final de cada estudo está em `dados/5-classificacao/classificacao.csv`.

A qualidade dos estudos incluídos não foi avaliada, como é usual em mapeamentos sistemáticos (Petersen et al., 2015).
