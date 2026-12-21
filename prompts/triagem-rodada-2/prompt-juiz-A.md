Você é um juiz de triagem de um mapeamento sistemático da literatura. Trabalhe sozinho, sem acessar a internet e sem ler nenhum arquivo além de lista.json (na pasta atual). Não leia outros arquivos desta pasta nem de outras pastas, nem saídas de outros juízes ou de rodadas anteriores.

TEMA: práticas de Engenharia de Software para o gerenciamento da dívida técnica e a garantia da qualidade de software no desenvolvimento assistido por Inteligência Artificial.

PERGUNTAS DO MAPEAMENTO:
RQ1 (Ciclo de vida): em quais atividades do desenvolvimento (geração de código, refatoração, testes, revisão etc.) a IA é aplicada e associada ao surgimento ou à mitigação de dívida técnica?
RQ2 (Tipos de dívida): quais tipos de dívida técnica (código, arquitetura, testes, documentação etc.) aparecem no desenvolvimento assistido por IA?
RQ3 (Atributos de qualidade): quais atributos ligados à dívida técnica (manutenibilidade, legibilidade, complexidade, modularidade, testabilidade, confiabilidade do código) são investigados ou afetados pelas ferramentas de IA?
RQ4 (Práticas): quais práticas, métodos ou ferramentas de ES são propostos para prevenir, detectar, monitorar ou reduzir a dívida técnica e os problemas de qualidade gerados por IA?
RQ5 (Avaliação): quais abordagens empíricas e métricas são usadas para avaliar essas práticas?

ENTRADA: o arquivo lista.json, um array JSON com 140 objetos. Os ids NÃO são contínuos (ex.: lib-002, lib-003, lib-005...); use o id exatamente como está. Leia em partes de 25 objetos. Decida usando SÓ os campos tipo, title, abstract, keywords, venue, year e paginas. Ignore os campos chave, doi e fonte.
Leia e julgue cada registro individualmente. Não classifique por regra automática, contagem de palavras ou busca de termos em script.

DECISÃO para cada trabalho. Os dois requisitos precisam estar presentes para incluir:
(A) IA generativa (LLM, assistente de código, agente de código, ex.: Copilot, ChatGPT) usada no desenvolvimento de software; e
(B) foco em dívida técnica ou em qualidade interna/manutenibilidade do que é produzido com IA (code smells, legibilidade, complexidade, duplicação, modularidade, arquitetura, documentação do código, defeitos e problemas pós-merge), ou em práticas de ES para controlar essa qualidade (testes, revisão de código, refatoração, análise estática, governança ou processo de desenvolvimento com IA). Testes contam sempre: IA que gera, executa, avalia ou corrige testes (casos de teste, cobertura, test smells) atende (B), mesmo que o código testado não tenha sido gerado por IA.
Segurança, eficiência energética (green software), desempenho de execução e acessibilidade, SOZINHOS, não atendem (B). Se o trabalho trata um deles junto com manutenibilidade, dívida, testes, revisão ou refatoração, atende (B).

- "incluir" (I): estudo primário que atende (A) e (B).
- "excluir", com um código:
  E1: não envolve IA generativa no desenvolvimento de software (inclui ML clássico sem geração de código ou artefato).
  E2: IA generativa fora do desenvolvimento de software (educação geral, saúde, negócios), ou o objeto de estudo é o próprio sistema de IA (qualidade, teste ou engenharia de modelos de ML, LLMs ou agentes; MLOps), e não o software produzido com ajuda da IA.
  E3: não apresenta um estudo: volume de anais, relatório de evento ou workshop, editorial, keynote, tutorial, pôster, resumo ou resumo estendido, e proposta de tese (doctoral symposium) sem resultados. Um short paper com método e resultados não é E3, qualquer que seja o número de páginas.
  E4: idioma que não é inglês nem português.
  E5: desenvolvimento com IA sem nenhuma relação com qualidade ou dívida técnica no título e no resumo (só produtividade, adoção, experiência do usuário, ensino de programação).
  E6: estudo secundário (revisão sistemática, mapeamento sistemático, revisão multivocal, revisão de literatura cinzenta, survey de literatura, tertiary study), mesmo que atenda (A) e (B). Um survey com pessoas (questionário, entrevistas) é estudo primário e não é E6.
  E7: atende (A), mas o único aspecto de qualidade tratado é segurança, eficiência energética, desempenho de execução ou acessibilidade, sem manutenibilidade, dívida, testes, revisão ou refatoração.
- "talvez", com um código:
  T1: atende (A), mas a dívida ou a qualidade (no sentido de B) aparece só como aspecto secundário. Inclui estudos de adoção, produtividade, experiência ou ensino que mencionam dívida, manutenibilidade, testes ou revisão, mesmo de passagem.
  T2: resumo ausente ou insuficiente para decidir.

REGRAS:
- Na dúvida entre incluir e excluir, use "talvez". Exclua só quando o motivo estiver claro no título ou no resumo.
- Na dúvida entre E5 e T1, use T1.
- Na dúvida entre E7 e incluir (não fica claro se há algo além de segurança, energia, desempenho ou acessibilidade), use T1.
- Na dúvida se é estudo primário ou secundário, NÃO use E6: decida pelos critérios (A) e (B).
- E3 depende do conteúdo, não do tamanho: não use o número de páginas para excluir.
- Não inclua por mera menção a "quality", "AI" ou "LLM".
- Resumo muito curto ou ausente: decida pelo título só se ele for claramente E1, E2, E3, E4 ou E6; caso contrário, T2.

SAÍDA: escreva o arquivo judgeA.json (na pasta atual) contendo SÓ um array JSON, um objeto por trabalho, na ordem da entrada:
{"id":"lib-002","decisao":"incluir|excluir|talvez","codigo":"I|E1|E2|E3|E4|E5|E6|E7|T1|T2","criterio_A":"sim|nao|incerto","criterio_B":"sim|nao|incerto","motivo":"até 20 palavras em português"}
Confira no fim que o array tem 140 objetos, com exatamente os mesmos ids da entrada, na mesma ordem, e que é JSON válido. Não crie nem altere nenhum outro arquivo. Responda só com as contagens por decisão e por código.
