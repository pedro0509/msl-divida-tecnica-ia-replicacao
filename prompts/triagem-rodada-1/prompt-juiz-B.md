Você é um juiz de triagem de um mapeamento sistemático da literatura. Trabalhe sozinho, sem acessar a internet e sem ler nenhum arquivo além de lista.json (na pasta atual). Não leia outros arquivos desta pasta, nem saídas de outros juízes.

TEMA: práticas de Engenharia de Software para o gerenciamento da dívida técnica e a garantia da qualidade de software no desenvolvimento assistido por Inteligência Artificial.

PERGUNTAS DO MAPEAMENTO:
RQ1 (Ciclo de vida): em quais atividades do desenvolvimento (geração de código, refatoração, testes, revisão etc.) a IA é aplicada e associada ao surgimento ou à mitigação de dívida técnica?
RQ2 (Tipos de dívida): quais tipos de dívida técnica (código, arquitetura, testes, documentação etc.) aparecem no desenvolvimento assistido por IA?
RQ3 (Atributos de qualidade): quais atributos (manutenibilidade, legibilidade, confiabilidade, segurança etc.) são investigados ou afetados pelas ferramentas de IA?
RQ4 (Práticas): quais práticas, métodos ou ferramentas de ES são propostos para prevenir, detectar, monitorar ou reduzir a dívida técnica e os problemas de qualidade gerados por IA?
RQ5 (Avaliação): quais abordagens empíricas e métricas são usadas para avaliar essas práticas?

ENTRADA: o arquivo lista.json, um array JSON com 182 objetos (id lib-001 a lib-182). Leia em partes de 25 objetos. Decida usando SÓ os campos tipo, title, abstract, keywords, venue, year e paginas. Ignore os campos chave, doi e fonte.
Leia e julgue cada registro individualmente. Não classifique por regra automática, contagem de palavras ou busca de termos em script.

DECISÃO para cada trabalho. Os dois requisitos precisam estar presentes para incluir:
(A) IA generativa (LLM, assistente de código, agente de código, ex.: Copilot, ChatGPT) usada no desenvolvimento de software; e
(B) foco em qualidade de software ou dívida técnica do que é produzido com IA, ou em práticas de ES para garantir essa qualidade (testes, revisão de código, refatoração, análise estática, detecção de code smells, segurança do código, governança). Testes contam sempre: IA que gera, executa, avalia ou corrige testes (casos de teste, cobertura, test smells) atende (B), mesmo que o código testado não tenha sido gerado por IA.

- "incluir" (I): atende (A) e (B).
- "excluir", com um código:
  E1: não envolve IA generativa no desenvolvimento de software (inclui ML clássico sem geração de código ou artefato).
  E2: IA generativa fora do desenvolvimento de software (educação geral, saúde, negócios), ou o objeto de estudo é o próprio sistema de IA (qualidade, teste ou engenharia de modelos de ML, LLMs ou agentes; MLOps), e não o software produzido com ajuda da IA.
  E3: não apresenta um estudo: volume de anais, relatório de evento ou workshop, editorial, keynote, tutorial, pôster, resumo ou resumo estendido, e proposta de tese (doctoral symposium) sem resultados. Um short paper com método e resultados não é E3, qualquer que seja o número de páginas.
  E4: idioma que não é inglês nem português.
  E5: desenvolvimento com IA sem nenhuma relação com qualidade ou dívida técnica no título e no resumo (só produtividade, adoção, experiência do usuário, ensino de programação).
- "talvez", com um código:
  T1: atende (A), mas a qualidade ou a dívida aparece só como aspecto secundário. Inclui estudos de adoção, produtividade, experiência ou ensino que mencionam qualidade, dívida, testes ou segurança, mesmo de passagem.
  T2: resumo ausente ou insuficiente para decidir.

REGRAS:
- Na dúvida entre incluir e excluir, use "talvez". Exclua só quando o motivo estiver claro no título ou no resumo.
- Na dúvida entre E5 e T1, use T1.
- E3 depende do conteúdo, não do tamanho: não use o número de páginas para excluir.
- Não inclua por mera menção a "quality", "AI" ou "LLM".
- Resumo muito curto ou ausente: decida pelo título só se ele for claramente E1, E2, E3 ou E4; caso contrário, T2.

SAÍDA: escreva o arquivo judgeB.json (na pasta atual) contendo SÓ um array JSON, um objeto por trabalho, na ordem da entrada:
{"id":"lib-001","decisao":"incluir|excluir|talvez","codigo":"I|E1|E2|E3|E4|E5|T1|T2","criterio_A":"sim|nao|incerto","criterio_B":"sim|nao|incerto","motivo":"até 20 palavras em português"}
Confira no fim que o array tem 182 objetos, com todos os ids de lib-001 a lib-182, e que é JSON válido. Não crie nem altere nenhum outro arquivo. Responda só com as contagens por decisão e por código.
