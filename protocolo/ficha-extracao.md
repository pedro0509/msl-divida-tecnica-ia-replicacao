# Ficha de extração (passo 6, texto completo)

Uma ficha por artigo, em `juiz-A/fichas/<id>.json`. O juiz A preenche a ficha inteira; o juiz B só a decisão (bloco 1). A decisão final de inclusão segue a mesma regra da triagem: concordância entre os juízes ou arbitragem pela pessoa. A pessoa confere a extração de uma amostra (1 em cada 5 fichas) e de todos os artigos arbitrados.

## Bloco 1. Decisão (juízes A e B)

| Campo | Valores |
|---|---|
| `decisao` | `incluir` ou `excluir` (no texto completo não existe talvez) |
| `codigo` | `I`, `E1`…`E7` (mesmos critérios da triagem) |
| `criterio_A`, `criterio_B` | `sim` ou `nao`: permitem medir a concordância por critério |
| `evidencia` | trecho literal do artigo, até 40 palavras, que sustenta a decisão |
| `secao_evidencia` | seção de onde veio o trecho (ex.: "3 Method", "Abstract") |
| `motivo` | até 25 palavras em português |

**Critério (B), redação de 01/12/2026** (alinhada às RQs v2, igual nos dois prompts): foco em dívida técnica, explícita ou por proxies, num contexto de desenvolvimento com IA generativa, seja a dívida que a IA gera, seja uma prática que a mitiga. Inclui a prática sobre a dívida gerada pela IA e a prática que usa a IA como ferramenta, mesmo com código-alvo humano. Testes contam sempre, mesmo que o código testado não tenha sido gerado por IA (regra da triagem, rodada 2). Não muda o recorte da triagem: torna explícito o que a triagem já incluía.

## Bloco 2. Caracterização (juiz A)

| Campo | Valores |
|---|---|
| `objetivo` | objetivo do estudo, 1 frase |
| `tipo_estudo` | `experimento controlado`, `quase-experimento`, `estudo de caso`, `mineração de repositórios`, `survey ou entrevistas`, `benchmark ou avaliação de ferramenta`, `proposta com avaliação`, `proposta sem avaliação`, `outro` |
| `contexto` | `industrial`, `open source`, `acadêmico`, `educacional`, `misto` |
| `ferramentas_ia` | lista (ex.: GitHub Copilot, ChatGPT/GPT-4, Claude Code, Cursor, agentes de código) |
| `linguagens` | linguagens de programação estudadas |
| `tipo_ia` | `assistente de código (autocompletar)`, `assistente conversacional (chat)`, `agente de código autônomo`, `LLM em pipeline ou ferramenta própria`, `misto` |
| `tipo_pesquisa` | faceta de Wieringa (usada por Petersen): `pesquisa de avaliação`, `pesquisa de validação`, `proposta de solução`, `relato de experiência`, `artigo de opinião`, `artigo filosófico` |
| `tipo_contribuicao` | lista entre `ferramenta`, `método ou técnica`, `modelo ou framework`, `métrica`, `processo ou diretriz`, `benchmark ou dataset`, `evidência empírica` |

## Bloco 3. Perguntas de pesquisa (juiz A)

RQs da versão 2 (`questoes-de-pesquisa.md`, 01/12/2026). Questão principal (fechada em 08/12/2026): quais práticas de Engenharia de Software são empregadas para prevenir, identificar, monitorar e mitigar os impactos do desenvolvimento assistido por IA generativa sobre a dívida técnica e a qualidade de software?

| Campo | RQ | Valores |
|---|---|---|
| `rq1_atividades` | caracterização | onde a IA é **aplicada** no estudo: lista entre `geração de código`, `refatoração`, `testes`, `revisão de código`, `análise estática`, `documentação`, `manutenção e correção`, `arquitetura e design`, `requisitos`, `build e CI`, `processo e governança` |
| `rq1_papel_ia` | caracterização | `origem de dívida ou problema de qualidade`, `mitigação`, `ambos`, `avaliação de qualidade` |
| `rq1_origem_atividades` | RQ1 | atividades (mesma lista) em que o uso de IA está associado ao **surgimento** de DT. Vazio se a IA só mitiga ou só avalia |
| `rq1_motivo` | RQ1 | 1 frase com a evidência do surgimento; vazio se não há origem |
| `rq2_tipos_divida` | RQ2 | lista entre `código`, `design`, `arquitetura`, `testes`, `documentação`, `build`, `requisitos`, `defeitos`, `SATD (autodeclarada)`, `nenhum explícito` |
| `rq2_identificacao` | RQ2 | `explícita` (o estudo usa o conceito de dívida técnica), `proxy` (smells, alertas de análise estática, métricas ou defeitos usados no lugar da DT), `ambas`, `não se aplica` (o estudo não identifica dívida nem problemas de qualidade, ex.: confiança do revisor, survey de adoção) |
| `rq2_proxies` | RQ2 | proxies usados para identificar a dívida (ex.: code smells, alertas Pylint, complexidade ciclomática, test smells). Vazio se explícita ou não se aplica |
| `rq3_atributos` | RQ3 | lista entre `manutenibilidade`, `legibilidade`, `complexidade`, `modularidade`, `duplicação`, `testabilidade`, `confiabilidade e correção`, `segurança`, `desempenho`, `outro` |
| `rq4_praticas` | RQ4 | lista de práticas, métodos ou ferramentas propostos, avaliados, observados em uso ou recomendados, em frases curtas. Vazio se o estudo só caracteriza o problema sem sugerir prática |
| `rq4_status` | RQ4 | `proposta e avaliada`, `prática existente avaliada`, `prática observada em uso`, `só recomendada` (a prática aparece só na discussão). Vazio se não há prática. Só os três primeiros respondem à RQ4 |
| `rq4_atividades_gdt` | RQ4 | atividades de gestão de DT (Li et al., 2015) em que as práticas atuam: lista entre `prevenção`, `identificação`, `medição`, `priorização`, `monitoramento`, `pagamento`, `representação e documentação`, `comunicação`. Vazio se não há prática |
| `rq4_papel_ia` | RQ4 | `prática sobre a dívida gerada por IA`, `IA como ferramenta da prática`, `ambos`. Vazio se não há prática |
| `rq5_avaliacao` | RQ5 | como a **prática** foi avaliada: `experimento ou benchmark automatizado`, `experimento com participantes`, `estudo de caso`, `mineração de repositórios`, `uso em produção ou piloto industrial`, `survey ou métodos mistos`, `levantamento sem avaliação de efeito`. Vazio se a prática é só recomendada ou não há prática |
| `rq5_metodo_avaliacao` | RQ5 | como as práticas foram avaliadas, 1 frase. Se o estudo não traz prática, como os efeitos foram medidos (serve à caracterização, não à RQ5) |
| `rq5_metricas` | RQ5 | lista de métricas e ferramentas de medição (ex.: SonarQube, complexidade ciclomática, taxa de merge) |
| `rq5_dados` | RQ5 | amostra ou conjunto de dados (ex.: "1.200 PRs de 50 repositórios") |

## Bloco 3b. Ligação com as RQs e códigos para a taxonomia (juiz A)

| Campo | Valores |
|---|---|
| `rq_contribuicao` | para cada RQ1–RQ5, 1 frase com o que o artigo responde, ou vazio. Gera a matriz artigo × RQ. Regras: RQ1 só com `rq1_origem_atividades`; RQ2 só com `rq2_identificacao` diferente de `não se aplica`; RQ3 só se responde à RQ2; RQ4 só com `rq4_status` diferente de `só recomendada`; RQ5 só se responde à RQ4 (descreve a avaliação, sem julgar a efetividade) |

Os nomes e valores dos campos v2 (`rq1_origem_atividades`, `rq1_motivo`, `rq2_identificacao`, `rq4_status`, `rq4_atividades_gdt`, `rq4_papel_ia`, `rq5_avaliacao`) são os mesmos de `4-taxonomia/campos-rq-v2.json`. Assim, a ficha do juiz A pode ser comparada com a classificação proposta e alimentar `scripts/gerar_taxonomia.py`.
| `codigos_livres` | 3 a 8 termos curtos com os conceitos centrais do artigo (codificação aberta). Agrupados depois, viram as categorias novas da taxonomia |

Nas listas fechadas, quando nenhum valor serve, o juiz escreve `outro: <termo>`. Esses termos também entram na revisão da taxonomia.

## Bloco 4. Síntese (juiz A)

| Campo | Valores |
|---|---|
| `resultados_principais` | 2 a 3 frases, com números quando o artigo der |
| `limitacoes` | 1 a 2 frases (ameaças à validade declaradas) |
| `resumo` | 5 frases em português: problema, método, resultado, contribuição, relação com dívida técnica |

Regra para tudo: só o que está no artigo. Campo sem informação = lista vazia ou `"não informado"`. Nada de inferir números.
