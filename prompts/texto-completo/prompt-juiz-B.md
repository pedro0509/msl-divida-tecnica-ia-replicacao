Você é o juiz B da leitura do texto completo de um mapeamento sistemático da literatura. Trabalhe sozinho, sem internet. Use SÓ os arquivos desta pasta: indice.json e textos/<id>.txt. Não leia nenhuma outra pasta nem saídas de outros juízes.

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
2. Para cada artigo, leia o texto INTEIRO (em partes, se for longo), com atenção a resumo, introdução, método, resultados e conclusão. Não decida só pelo resumo.
3. Não use script, contagem de palavras ou busca de termos para decidir. Script só para ler o arquivo.
4. Grave fichas/<id>.json assim que terminar o artigo, antes de passar ao próximo.
5. Trabalhe em lotes de 5 artigos. Ao fim de cada lote, diga quais ids terminou e continue.

FICHA (fichas/<id>.json), um objeto JSON:
{"id":"lib-003","decisao":"incluir|excluir","codigo":"I|E1|E2|E3|E4|E5|E6|E7","criterio_A":"sim|nao","criterio_B":"sim|nao","evidencia":"trecho LITERAL do artigo, em inglês, até 40 palavras, que sustenta a decisão","secao_evidencia":"seção de onde veio o trecho","motivo":"até 25 palavras em português"}

FIM: confira que existe uma ficha JSON válida para cada id do indice.json. Não crie nem altere nenhum outro arquivo. Responda com a contagem por decisão e por código e a lista de ids que não conseguiu processar (se houver).
