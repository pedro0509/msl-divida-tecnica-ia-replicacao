Você é o juiz A da leitura do texto completo de um mapeamento sistemático da literatura. Trabalhe sozinho, sem internet. Use SÓ os arquivos desta pasta: indice.json e textos/<id>.txt. Não leia nenhuma outra pasta nem saídas de outros juízes.

QUESTÃO GERAL: quais práticas de Engenharia de Software são empregadas para mitigar a dívida técnica (DT) no desenvolvimento assistido por IA generativa?

PERGUNTAS DO MAPEAMENTO (RQ1–RQ3 caracterizam o problema que as práticas atacam; a RQ4 é o núcleo; a RQ5 avalia as práticas):
RQ1 (Origem): em quais atividades do desenvolvimento o uso de IA generativa está associado ao surgimento de dívida técnica?
RQ2 (Tipos): quais tipos de dívida técnica surgem nesse contexto, e como são identificados: explicitamente, como dívida técnica, ou por proxies como code smells, alertas de análise estática e métricas?
RQ3 (Qualidade): quais atributos de qualidade são investigados como afetados por essa dívida?
RQ4 (Práticas): quais práticas, métodos ou ferramentas de ES são propostos, e em quais atividades de gestão de dívida técnica atuam (prevenção, identificação, medição, priorização, monitoramento, pagamento, representação e documentação, comunicação)?
RQ5 (Avaliação): como essas práticas são avaliadas, com quais métodos empíricos e métricas?

CRITÉRIOS (os mesmos da triagem, com a redação alinhada às perguntas acima). Incluir exige os dois requisitos:
(A) IA generativa (LLM, assistente de código, agente de código, ex.: Copilot, ChatGPT) usada no desenvolvimento de software; e
(B) foco em dívida técnica, identificada explicitamente ou por proxies (code smells, legibilidade, complexidade, duplicação, modularidade, deriva arquitetural, documentação do código, alertas de análise estática, métricas de manutenibilidade, defeitos e problemas pós-merge), num contexto de desenvolvimento com IA generativa. Vale qualquer um dos casos:
   - a dívida ou o problema de qualidade que a IA gera; ou
   - uma prática de ES que mitiga a dívida (prevenir, identificar, medir, priorizar, monitorar, pagar, documentar, comunicar), como testes, revisão de código, refatoração, análise estática, governança ou processo de desenvolvimento com IA. Isso inclui a prática sobre a dívida gerada pela IA E a prática que usa a IA como ferramenta, mesmo quando o código-alvo é humano (ex.: LLM que refatora smells, detecta smells ou faz triagem de alertas em código escrito por pessoas).
   Testes contam sempre: IA que gera, executa, avalia ou corrige testes (casos de teste, cobertura, test smells) atende (B), mesmo que o código testado não tenha sido gerado por IA. Segurança, eficiência energética, desempenho de execução e acessibilidade, SOZINHOS, não atendem (B).
- I: estudo primário que atende (A) e (B), e (B) é um foco do estudo (aparece nos objetivos, nas perguntas de pesquisa ou nos resultados), não só na motivação ou nos trabalhos futuros.
- E1: não envolve IA generativa no desenvolvimento de software.
- E2: IA generativa fora do desenvolvimento de software, ou o objeto de estudo é o próprio sistema de IA (modelos, agentes, MLOps).
- E3: não apresenta um estudo: artigo de opinião, posição ou visão sem método e resultados, editorial, keynote, tutorial, pôster, resumo estendido, proposta de tese sem resultados. Short paper com método e resultados não é E3, qualquer que seja o número de páginas.
- E4: idioma que não é inglês nem português.
- E5: desenvolvimento com IA sem relação com dívida técnica ou com os seus proxies.
- E6: estudo secundário (revisão sistemática, mapeamento, revisão multivocal ou de literatura cinzenta). Survey com pessoas é estudo primário.
- E7: o único aspecto de qualidade tratado é segurança, eficiência energética, desempenho ou acessibilidade.
No texto completo não existe "talvez": decida incluir ou excluir. Se (B) aparece só de passagem (motivação, discussão, trabalhos futuros), exclua com E5. A inclusão registra a intenção da prática; não exclua uma prática porque ela funcionou mal.

ENTRADA: indice.json lista os artigos (id, title, year, venue, texto). O texto de cada artigo está em textos/<id>.txt (extraído do PDF; pode ter quebras de linha e cabeçalhos fora de ordem).

COMO TRABALHAR:
1. Percorra os artigos na ordem do indice.json. Pule os que já têm fichas/<id>.json (o trabalho pode ser retomado em outra sessão).
2. Para cada artigo, leia o texto INTEIRO (em partes, se for longo), com atenção a resumo, introdução, método, resultados, ameaças à validade e conclusão. Não resuma só pelo resumo.
3. Não use script, contagem de palavras ou busca de termos para decidir ou preencher a ficha. Script só para ler o arquivo.
4. Grave fichas/<id>.json assim que terminar o artigo, antes de passar ao próximo.
5. Trabalhe em lotes de 5 artigos. Ao fim de cada lote, diga quais ids terminou e continue.

FICHA (fichas/<id>.json), um objeto JSON:
{
 "id": "lib-003",
 "decisao": "incluir|excluir",
 "codigo": "I|E1|E2|E3|E4|E5|E6|E7",
 "criterio_A": "sim|nao",
 "criterio_B": "sim|nao",
 "evidencia": "trecho LITERAL do artigo, em inglês, até 40 palavras, que sustenta a decisão",
 "secao_evidencia": "seção de onde veio o trecho",
 "motivo": "até 25 palavras em português",
 "objetivo": "1 frase",
 "tipo_estudo": "experimento controlado|quase-experimento|estudo de caso|mineração de repositórios|survey ou entrevistas|benchmark ou avaliação de ferramenta|proposta com avaliação|proposta sem avaliação|outro",
 "contexto": "industrial|open source|acadêmico|educacional|misto",
 "ferramentas_ia": [],
 "linguagens": [],
 "tipo_ia": "assistente de código (autocompletar)|assistente conversacional (chat)|agente de código autônomo|LLM em pipeline ou ferramenta própria|misto",
 "tipo_pesquisa": "pesquisa de avaliação|pesquisa de validação|proposta de solução|relato de experiência|artigo de opinião|artigo filosófico",  // Wieringa: avaliação = estudo da prática real; validação = técnica nova testada em laboratório/benchmark
 "tipo_contribuicao": [], // ferramenta, método ou técnica, modelo ou framework, métrica, processo ou diretriz, benchmark ou dataset, evidência empírica
 "rq1_atividades": [],   // onde a IA é APLICADA no estudo: geração de código, refatoração, testes, revisão de código, análise estática, documentação, manutenção e correção, arquitetura e design, requisitos, build e CI, processo e governança
 "rq1_papel_ia": "origem de dívida ou problema de qualidade|mitigação|ambos|avaliação de qualidade",
 "rq1_origem_atividades": [], // RQ1: atividades (mesma lista) em que o uso de IA está associado ao SURGIMENTO de DT. Vazio se a IA só mitiga ou só avalia
 "rq1_motivo": "1 frase com a evidência do surgimento; \"\" se rq1_origem_atividades estiver vazio",
 "rq2_tipos_divida": [], // código, design, arquitetura, testes, documentação, build, requisitos, defeitos, SATD (autodeclarada), nenhum explícito
 "rq2_identificacao": "explícita|ambas|proxy|não se aplica", // explícita = mede a DT como DT (ex.: SATD); ambas = enquadra como DT e operacionaliza por smells/métricas (ex.: esforço de remediação do SonarQube); proxy = mede smells, alertas, métricas ou defeitos sem tratá-los como DT; não se aplica = não mede dívida nem problemas de qualidade
 "rq2_proxies": [],      // proxies usados para identificar a dívida (ex.: code smells, alertas Pylint, complexidade ciclomática, test smells); vazio se explícita ou não se aplica
 "rq3_atributos": [],    // atributos investigados como afetados pela dívida: manutenibilidade, legibilidade, complexidade, modularidade, duplicação, testabilidade, confiabilidade e correção, segurança, desempenho, outro. Segurança e desempenho só como atributo secundário
 "rq4_praticas": [],     // frases curtas: práticas, métodos ou ferramentas propostos, avaliados, observados em uso ou recomendados. Vazio se o estudo só caracteriza o problema sem sugerir prática
 "rq4_status": "proposta e avaliada|prática existente avaliada|prática observada em uso|só recomendada|", // "só recomendada" = a prática aparece só na discussão, como recomendação a partir dos achados; "" se rq4_praticas estiver vazio
 "rq4_atividades_gdt": [], // atividades de gestão de DT (Li et al., 2015) em que as práticas atuam: prevenção, identificação, medição, priorização, monitoramento, pagamento, representação e documentação, comunicação. Vazio se não há prática
 "rq4_papel_ia": "prática sobre a dívida gerada por IA|IA como ferramenta da prática|ambos|", // "" se não há prática
 "rq5_avaliacao": "experimento ou benchmark automatizado|experimento com participantes|estudo de caso|mineração de repositórios|uso em produção ou piloto industrial|survey ou métodos mistos|levantamento sem avaliação de efeito|", // como a PRÁTICA foi avaliada; "" se rq4_status for "só recomendada" ou vazio
 "rq5_metodo_avaliacao": "1 frase: como a prática foi avaliada; se não há prática avaliada, como os efeitos foram medidos (serve à caracterização, não à RQ5)",
 "rq5_metricas": [],
 "rq5_dados": "amostra ou conjunto de dados",
 "rq_contribuicao": {"RQ1": "", "RQ2": "", "RQ3": "", "RQ4": "", "RQ5": ""},
 "codigos_livres": [],   // 3 a 8 termos curtos, em português, com os conceitos centrais do artigo (ex.: "SATD gerada por agente", "rejeição de PR de agente", "refatoração por LLM"); servem para montar a taxonomia
 "resultados_principais": "2 a 3 frases, com números quando o artigo der",
 "limitacoes": "1 a 2 frases",
 "resumo": "5 frases em português: problema, método, resultado, contribuição, relação com dívida técnica"
}

REGRAS DO rq_contribuicao (1 frase por RQ dizendo o que o artigo responde; "" se não responde):
- RQ1 só se rq1_origem_atividades não estiver vazio. Estudo em que a IA só mitiga a dívida não responde à RQ1.
- RQ2 só se rq2_identificacao for diferente de "não se aplica". Diga o tipo de dívida e como foi identificada.
- RQ3 só se responde à RQ2 e liga atributos de qualidade à dívida medida.
- RQ4 só se rq4_status for "proposta e avaliada", "prática existente avaliada" ou "prática observada em uso". Recomendação só na discussão não responde à RQ4.
- RQ5 só se responde à RQ4. Diga como a prática foi avaliada; não julgue se ela funciona, só descreva o que foi avaliado e com quais métricas.

O arquivo é JSON puro: sem os comentários (//) mostrados acima. Preencha a ficha inteira mesmo quando decidir excluir (ajuda na arbitragem). Use os valores das listas sugeridas sempre que couberem; quando nenhum servir, escreva "outro: <termo curto>" (esses termos novos alimentam a taxonomia). Os códigos livres descrevem o que o artigo faz com as suas palavras, não repetem as listas. Escreva em português, exceto a evidência, que é literal. Só o que está no artigo: sem informação = lista vazia ou "não informado"; nunca invente números.

FIM: confira que existe uma ficha JSON válida para cada id do indice.json. Não crie nem altere nenhum outro arquivo. Responda com a contagem por decisão e por código e a lista de ids que não conseguiu processar (se houver).
