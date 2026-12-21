# Taxonomia e agrupamento dos estudos incluídos (RQs versão 2)

Passo 8 do `pipeline-triagem-v2.md`, reavaliado em 01/12/2026 com as questões de `questoes-de-pesquisa.md`. Base: **50 estudos**, a lista final (56 incluídos na etapa 1 − 3 TI − 7 excluídos no texto completo − 1 excluído na conferência do passo 7; `4-final/incluidos-final.csv`). Classificação a partir do texto completo (`4-taxonomia/extracao/`) e dos campos v2 das fichas do juiz A conferidas no passo 7. Dimensões dedutivas vindas das RQs e categorias indutivas vindas dos códigos livres (Usman et al., 2017); atividades de gestão de DT de Li et al. (2015). Grupos, categorias de prática e conexões são proposta para revisão da pessoa.

> **Questão geral:** Quais práticas de Engenharia de Software são empregadas para prevenir, identificar, monitorar e mitigar os impactos do desenvolvimento assistido por IA generativa sobre a dívida técnica e a qualidade de software?

> Passo 6 concluído em 01/12/2026: juízes concordaram em 46 de 53 (86,8%; kappa 0,20; PABAK 0,74); 7 divergências arbitradas pela pessoa (lib-033 incluído; lib-007, lib-008, lib-015, lib-039, lib-133 e lib-144 excluídos; lib-039 revisto no passo 7 por não responder a nenhuma RQ), mais lib-118 excluído pelos dois (E3). Na conferência do passo 7 (16/12/2026), lib-152 foi excluído (E5): a prática ficou só recomendada e o estudo não responde a nenhuma RQ (`4-final/exclusoes-passo7.csv`).

> Arbitragem das 17 divergências da triagem por título e resumo (17/12/2026): 6 incluídos e lidos no texto completo pelos dois juízes; lib-030, lib-038, lib-070, lib-101 e lib-163 entraram, e lib-136 foi excluído (E5) na arbitragem do texto completo. Concordância do passo 6 nos 59 textos: 86,4% (kappa 0,17; PABAK 0,73).

> Conferência do passo 7 completa: os 50 estudos usam os campos v2 da ficha do juiz A, com toda divergência em relação à proposta resolvida pela pessoa (conferida: 8; conferida (corrigida): 33; conferida (sem divergência): 9; `4-final/conferencia-passo7.csv` e `4-final/conferencia-sem-divergencia.csv`).

## 1. O que mudou com as RQs v2

| RQ | Antes (v1) | Agora (v2) | Regra de resposta | Estudos v1 (base 53) → v2 (base final) |
|---|---|---|---|---|
| RQ1 | atividades ligadas ao surgimento **ou à mitigação** | em quais atividades do desenvolvimento o uso de IA generativa está associado ao surgimento de dívida técnica? | Responde quem mostra a IA como origem de dívida em alguma atividade (`rq1_origem_atividades`). Estudos em que a IA só mitiga dívida não entram. | 53 → **30** |
| RQ2 | tipos de DT | quais tipos de dívida técnica surgem nesse contexto, e como são identificados (explicitamente ou por proxies)? | Responde quem mede dívida, explicitamente ou por proxy (`rq2_identificacao` diferente de "não se aplica"). Inclui a dívida tratada com IA em código humano (interpretação ampla da origem). | 34 → **46** |
| RQ3 | atributos investigados ou afetados | quais atributos de qualidade são investigados como afetados por essa dívida? | Responde quem responde à RQ2 e liga atributos de qualidade à dívida medida. | 50 → **46** |
| RQ4 | práticas para prevenir, detectar, monitorar ou reduzir | quais práticas, métodos ou ferramentas de ES são propostos, e em quais atividades de gestão de DT atuam? | Responde quem propõe, avalia ou observa em uso uma prática (`rq4_status`). Os que só recomendam práticas na discussão ficam listados à parte. | 36 → **36** |
| RQ5 | abordagens empíricas e métricas (qualquer estudo) | como essas práticas são avaliadas, com quais métodos empíricos e métricas? | Responde quem responde à RQ4: como a prática foi avaliada (`rq5_avaliacao`), com o método e as métricas. | 53 → **36** |

Efeitos principais: a RQ1 perde os estudos em que a IA só mitiga (refatoração, detecção, testes com LLM); a RQ2 ganha os estudos que medem dívida por proxy sem nomear o tipo; a RQ5 passa a valer só para quem tem prática avaliada; os estudos que só recomendam práticas saem da RQ4. Os grupos temáticos foram mantidos e agora se reúnem por papel em relação às RQs: caracterizam a dívida (G1–G3), práticas com a IA como ferramenta (G4–G6) e práticas de processo e governança (G7–G8). Na revisão da pessoa (16/12/2026), o grupo de revisão automatizada foi fundido ao de detecção (G5), a supervisão humana dos PRs agênticos (G7) passou para a família de processo, e os grupos foram renumerados na ordem das famílias.

## 2. Estrutura da taxonomia

```
Taxonomia: práticas de ES para mitigar a dívida técnica no desenvolvimento assistido por IA generativa
├── Família (papel em relação às RQs)
│   ├── Práticas que usam a IA como ferramenta: G4, G5, G6 (18)
│   ├── Caracterizam a dívida (RQ1–RQ3): G1, G2, G3 (17)
│   └── Práticas de processo e governança: G7, G8 (15)
├── Agrupamento temático (G)
│   ├── G8 Governança, processo e arquitetura para desenvolvimento com IA (11)
│   ├── G4 Refatoração e remediação de dívida com LLM (9)
│   ├── G3 Qualidade intrínseca do código gerado por LLM (7)
│   ├── G5 Detecção e revisão de qualidade com LLM (7)
│   ├── G1 Qualidade e dívida no código dos PRs agênticos (5)
│   ├── G2 Acúmulo e manifestação da dívida gerada por IA (5)
│   ├── G7 PRs agênticos: revisão e supervisão humana (4)
│   └── G6 Testes com IA (2)
├── Tipo de IA (transversal)
│   ├── agente de código autônomo (17)
│   ├── LLM em pipeline ou ferramenta própria (14)
│   ├── misto (12)
│   ├── assistente conversacional (chat) (5)
│   └── assistente de código (autocompletar) (2)
├── RQ1 Origem: atividade em que a IA gera dívida [30 estudos]
│   ├── geração de código (26)
│   ├── manutenção e correção (6)
│   ├── testes (5)
│   ├── arquitetura e design (4)
│   ├── documentação (3)
│   ├── build e CI (1)
│   └── refatoração (1)
├── RQ2 Tipo de dívida [46 estudos]
│   ├── código (28)
│   ├── testes (11)
│   ├── nenhum explícito (10)
│   ├── documentação (8)
│   ├── design (7)
│   ├── arquitetura (4)
│   ├── build (3)
│   └── requisitos (2)
├── RQ2 Forma de identificação
│   ├── proxy (40)
│   ├── ambas (4)
│   └── explícita (2)
├── RQ3 Atributo de qualidade [46 estudos]
│   ├── manutenibilidade (40)
│   ├── confiabilidade e correção (30)
│   ├── complexidade (19)
│   ├── segurança (14)
│   ├── legibilidade (13)
│   ├── duplicação (9)
│   ├── testabilidade (8)
│   ├── modularidade (7)
│   ├── desempenho (6)
│   └── usabilidade (1)
├── RQ4 Categoria de prática [36 estudos]
│   ├── P2 Contexto, especificação e arquitetura para guiar a IA (9)
│   ├── P3 Refatoração/remediação assistida por LLM com validação (9)
│   ├── P5 Supervisão humana, proveniência e transparência do uso de IA (8)
│   ├── P1 Quality gates e análise estática no pipeline (7)
│   ├── P6 Detecção de problemas com LLM ou modelos preditivos (5)
│   ├── P9 Engenharia de prompt como mitigação (5)
│   ├── P7 Testes gerados ou orientados por IA (4)
│   ├── P8 Governança, maturidade e gestão contínua da dívida (4)
│   └── P4 Revisão de código automatizada ou assistida por LLM (2)
├── RQ4 Atividade de gestão de DT (Li et al., 2015)
│   ├── prevenção (21)
│   ├── identificação (18)
│   ├── medição (3)
│   ├── priorização (4)
│   ├── monitoramento (5)
│   ├── pagamento (16)
│   ├── representação e documentação (7)
│   └── comunicação (3)
├── RQ4 Papel da IA na prática
│   ├── IA como ferramenta da prática (13)
│   ├── prática sobre a dívida gerada por IA (13)
│   └── ambos (10)
├── RQ4 Status da prática
│   ├── proposta e avaliada (16)
│   ├── prática existente avaliada (12)
│   ├── prática observada em uso (8)
│   └── só recomendada (7)
└── RQ5 Forma de avaliação [36 estudos]
    ├── experimento ou benchmark automatizado (19)
    ├── mineração de repositórios (7)
    ├── estudo de caso (3)
    ├── uso em produção ou piloto industrial (2)
    ├── survey ou métodos mistos (2)
    ├── experimento com participantes (2)
    └── levantamento sem avaliação de efeito (1)
```

Contagens multivaloradas em atividades, tipos, atributos, categorias e atividades de GDT. Os ramos de cada RQ contam só os estudos que a respondem, exceto "Status da prática", que inclui os 13 que só recomendam.

## 3. Tabela de agrupamento

| Família | Grupo | Tema | O que une os estudos | Estudos | Nº |
|---|---|---|---|---|---|
| Caracterizam a dívida (RQ1–RQ3) | G1 | Qualidade e dívida no código dos PRs agênticos | Medem, por análise estática ou inspeção, a dívida (smells, build, testes, código redundante) que o código dos PRs de agentes introduz, e como isso pesa na aceitação. | lib-013, lib-027, lib-032, lib-035, lib-058 | 5 |
| Caracterizam a dívida (RQ1–RQ3) | G2 | Acúmulo e manifestação da dívida gerada por IA | Dívida técnica explícita (SATD) ou efeitos de médio/longo prazo da adoção de IA sobre complexidade e manutenibilidade. | lib-003, lib-044, lib-101, lib-125, lib-132 | 5 |
| Caracterizam a dívida (RQ1–RQ3) | G3 | Qualidade intrínseca do código gerado por LLM | Avaliam o código produzido por LLMs/assistentes quanto a smells, legibilidade, defeitos e segurança, em geral contra código humano ou entre ferramentas. | lib-012, lib-024, lib-025, lib-085, lib-108, lib-112, lib-119 | 7 |
| Práticas que usam a IA como ferramenta | G4 | Refatoração e remediação de dívida com LLM | Usam LLMs/agentes para refatorar e remover smells (código, testes), com validação por testes ou métricas, inclusive refatorações feitas por agentes em PRs reais. | lib-021, lib-022, lib-031, lib-037, lib-043, lib-102, lib-126, lib-135, lib-181 | 9 |
| Práticas que usam a IA como ferramenta | G5 | Detecção e revisão de qualidade com LLM | LLMs e modelos preditivos como detectores (code smells, alertas de análise estática, código desnecessário) e como revisores automatizados de mudanças, em escala ou em benchmark. | lib-005, lib-009, lib-061, lib-075, lib-113, lib-121, lib-142 | 7 |
| Práticas que usam a IA como ferramenta | G6 | Testes com IA | Geração de testes e uso de LLMs em verificação e validação. | lib-148, lib-180 | 2 |
| Práticas de processo e governança | G7 | PRs agênticos: revisão e supervisão humana | Como mantenedores revisam, supervisionam e regulam (diretrizes, divulgação do uso de IA) os PRs abertos por agentes de código. | lib-033, lib-036, lib-038, lib-063 | 4 |
| Práticas de processo e governança | G8 | Governança, processo e arquitetura para desenvolvimento com IA | Métodos, fluxos e guardrails (arquitetura, especificação, configuração, quality gates, maturidade) para prevenir dívida no desenvolvimento com IA. | lib-011, lib-029, lib-030, lib-040, lib-070, lib-072, lib-086, lib-120, lib-127, lib-130, lib-163 | 11 |

**Como os grupos se ligam:** G1–G3 caracterizam o problema (RQ1–RQ3): a dívida que a IA gera nos PRs de agentes (G1), seu acúmulo ao longo do tempo (G2) e a qualidade do código gerado (G3). G4–G6 são práticas em que a IA é a ferramenta da mitigação (refatorar, detectar e revisar, testar) e respondem sobretudo a pagamento e identificação. G7–G8 reúnem as práticas de processo: a revisão e supervisão humana dos PRs de agentes (G7) e as práticas preventivas de governança e arquitetura (G8). Pontes mais fortes: G1↔G7 (mesmos PRs do AIDev, pelo código e pela revisão humana); G2↔G8 (acúmulo de dívida × configuração que o reduz, lib-044 × lib-011); G3↔G4 (smells no código gerado × refatoração com LLM, lib-012 × lib-181); G5↔G7 (revisão de mudanças geradas por IA, automatizada × humana).

## 4. Taxonomia: uma linha por artigo

Legenda: Identificação **E** explícita · **A** ambas · **P** proxy · **—** não se aplica. Status **PA** proposta e avaliada · **EA** existente avaliada · **OU** observada em uso · **R** só recomendada.

| ID | Estudo | Grupo | Origem (RQ1) | Dívida (RQ2) | Ident. | Atributos (RQ3) | Práticas (RQ4) | GDT (RQ4) | Status | Avaliação (RQ5) | RQs | Conecta-se com (por quê) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| lib-003 | SATD gerada por agentes de código | G2 | geração de código, manutenção e correção | requisitos, design, código, testes, documentação, build | E | manutenibilidade, legibilidade, segurança, desempenho | — | — | — | — | 1 2 3 | lib-125 (ambos caracterizam SATD ligada à IA (agentes × comentários sobre LLMs)); lib-032, lib-043 (mesmo dataset AIDev, dívida introduzida por agentes); lib-044 (acúmulo de dívida após adoção de agentes) |
| lib-005 | RADAR: revisão automatizada de baixo risco na Meta | G5 | — | nenhum explícito | P | confiabilidade e correção | P4 | identificação, monitoramento, prevenção, priorização | PA | uso em produção ou piloto industrial | 2 3 4 5 | lib-009 (revisão de código automatizada por LLM); lib-130 (portões de aprovação por risco); lib-061 (priorização da carga de revisão) |
| lib-009 | SWR-Bench: benchmark de revisão automatizada com LLM | G5 | — | nenhum explícito | P | manutenibilidade, confiabilidade e correção | P4 | identificação | PA | experimento ou benchmark automatizado | 2 3 4 5 | lib-005 (revisão de código por LLM); lib-040 (revisão cruzada multimodelo) |
| lib-011 | Configuração de IA versionada e custo de qualidade | G8 | geração de código | código | P | manutenibilidade, complexidade, duplicação | P2, P8 | prevenção | EA | mineração de repositórios | 1 2 3 4 5 | lib-044 (mesmo desenho pós-adoção de agentes; 011 mostra a configuração como mitigação); lib-063, lib-072 (arquivos de instrução para agentes (CLAUDE.md, .cursorrules)); lib-120 (modelos de maturidade de uso de IA) |
| lib-012 | Code smells em código humano vs. IA | G3 | geração de código | código, design, documentação, build | P | manutenibilidade, complexidade, modularidade, duplicação | P1 | identificação, pagamento, prevenção | R | — | 1 2 3 | lib-024, lib-085, lib-181 (code smells em código gerado); lib-040, lib-120 (quality gates em CI); lib-112 (análise estática de código gerado) |
| lib-013 | Qualidade de código de build gerado por agentes | G1 | build e CI | build | P | manutenibilidade, segurança, confiabilidade e correção, complexidade, duplicação | P1 | pagamento | EA | mineração de repositórios | 1 2 3 4 5 | lib-032, lib-043 (análise estática de PRs do AIDev); lib-003 (dívida de build/infraestrutura também aparece como SATD) |
| lib-021 | Refatoração de classes Python com GPT-4o | G4 | — | código | P | manutenibilidade, legibilidade, complexidade, confiabilidade e correção | P3 | pagamento | EA | experimento ou benchmark automatizado | 2 3 4 5 | lib-135 (refatoração com LLM pelo catálogo de Fowler); lib-126, lib-031 (refatoração validada por métricas); lib-085 (legibilidade) |
| lib-022 | Refatoração agêntica: estudo empírico de agentes | G4 | — | código, design | P | manutenibilidade, legibilidade, complexidade, modularidade | P3 | identificação, pagamento | EA | mineração de repositórios | 2 3 4 5 | lib-043 (refatoração feita por agentes em PRs); lib-036 (refatoração humana após o agente); lib-126 (remoção de smells de design) |
| lib-024 | Qualidade multidimensional de código de cinco ferramentas LLM | G3 | geração de código | código | P | confiabilidade e correção, manutenibilidade, complexidade | — | — | — | — | 1 2 3 | lib-012, lib-025 (comparação multidimensional da qualidade do código gerado); lib-119 (avaliação com várias ferramentas) |
| lib-025 | COMPASS: benchmark multidimensional de geração de código | G3 | geração de código | código | P | manutenibilidade, complexidade, confiabilidade e correção, desempenho | — | — | — | — | 1 2 3 | lib-024, lib-119 (avaliação multidimensional); lib-031, lib-126, lib-132 (mesma métrica CodeHealth) |
| lib-027 | PRs silenciosos gerados por IA | G1 | geração de código | código | P | complexidade, manutenibilidade, legibilidade, duplicação, segurança | P1 | identificação, monitoramento | R | — | 1 2 3 | lib-032, lib-043 (análise estática antes/depois de PRs AIDev); lib-033 (PRs integrados sem revisão); lib-061 (duplicação/código redundante) |
| lib-029 | Documentos arquiteturais e planos na geração de código | G8 | arquitetura e design, geração de código | arquitetura | P | modularidade, manutenibilidade, confiabilidade e correção | P2 | prevenção | PA | estudo de caso | 1 2 3 4 5 | lib-127 (conformidade arquitetural guiada por design); lib-072 (especificação antes da implementação); lib-086 (decomposição top-down antes de gerar) |
| lib-030 | Falhas e mitigações do uso de IA em sistemas (Reddit e GitHub) | G8 | arquitetura e design, geração de código, manutenção e correção | código, design, documentação, testes | P | confiabilidade e correção, manutenibilidade, complexidade, testabilidade, desempenho, segurança | P1, P5 | identificação, prevenção | OU | levantamento sem avaliação de efeito | 1 2 3 4 5 | lib-120 (práticas observadas: revisão humana e checagens de CI para código de IA); lib-063, lib-036 (revisão e testes como portão da saída da IA); lib-044 (manutenibilidade e complexidade como efeito do uso de IA) |
| lib-031 | Código amigável para IA e CodeHealth | G4 | — | código | P | manutenibilidade, confiabilidade e correção, complexidade | P3 | medição, pagamento, prevenção, priorização | EA | experimento ou benchmark automatizado | 2 3 4 5 | lib-126, lib-025, lib-132 (CodeHealth como medida de dívida); lib-021 (refatoração com LLM e taxa de quebra) |
| lib-032 | Problemas de qualidade pós-merge em PRs de agentes | G1 | manutenção e correção | código | A | manutenibilidade, confiabilidade e correção, segurança, complexidade, duplicação | — | — | — | — | 1 2 3 | lib-043, lib-027, lib-013 (SonarQube/lint em PRs do AIDev); lib-044 (dívida introduzida por agentes) |
| lib-033 | Revisão e governança de PRs assistidos por IA | G7 | — | nenhum explícito | — | — | P5 | prevenção, comunicação | OU | mineração de repositórios | 4 5 | lib-063, lib-036 (revisão humana de PRs agênticos); lib-027 (PRs integrados sem revisão) |
| lib-035 | Rejeição de PRs gerados por IA | G1 | geração de código, testes, documentação | código, testes, documentação | P | confiabilidade e correção, manutenibilidade, segurança, desempenho, testabilidade | P7 | prevenção | R | — | 1 2 3 | lib-063 (aceitação de PRs de agentes); lib-058 (testes inadequados em PRs de IA) |
| lib-036 | Uso de agentes por desenvolvedores core e periféricos | G7 | geração de código, manutenção e correção | nenhum explícito | P | manutenibilidade, confiabilidade e correção | P5 | identificação, pagamento, prevenção | OU | mineração de repositórios | 1 2 3 4 5 | lib-033 (supervisão humana por perfil de desenvolvedor); lib-063 (uso de agentes em PRs); lib-022 (refatoração após o agente) |
| lib-037 | Refatoração de test smells com LLMs agênticos | G4 | — | testes | P | manutenibilidade, legibilidade, testabilidade | P3 | identificação, pagamento | EA | experimento ou benchmark automatizado | 2 3 4 5 | lib-058, lib-148 (test smells); lib-040 (revisão crítica multiagente) |
| lib-038 | Autodeclaração de código gerado por IA | G7 | geração de código | código, documentação, testes | P | legibilidade, manutenibilidade, confiabilidade e correção, desempenho | P5 | comunicação, representação e documentação | OU | survey ou métodos mistos | 1 2 3 4 5 | lib-033 (divulgação e diretrizes de uso de IA); lib-125, lib-003 (comentários que registram a qualidade do código de IA); lib-163 (rastreabilidade do código gerado) |
| lib-040 | Command coding: metodologia para agentes de código | G8 | geração de código, testes | código, arquitetura, testes | P | manutenibilidade, complexidade, testabilidade, segurança, confiabilidade e correção | P1, P2, P8 | prevenção, identificação, monitoramento, pagamento | PA | estudo de caso | 1 2 3 4 5 | lib-127 (quality gates e humano como arquiteto); lib-012, lib-120 (gates de CI); lib-009 (revisão por LLM) |
| lib-043 | Qualidade e segurança em PRs agênticos de refatoração | G4 | refatoração | código | P | manutenibilidade, legibilidade, modularidade, confiabilidade e correção, segurança, usabilidade | P3 | pagamento, prevenção | OU | mineração de repositórios | 1 2 3 4 5 | lib-022 (refatoração agêntica); lib-032 (issues de qualidade em PRs de agentes); lib-013 (PRs AIDev com análise estática) |
| lib-044 | Cursor: velocidade curta, complexidade longa | G2 | geração de código | código | A | manutenibilidade, complexidade, duplicação | P8 | prevenção, monitoramento, pagamento | R | — | 1 2 3 | lib-011 (mesmo desenho difference-in-differences pós-adoção); lib-132 (efeito de longo prazo na manutenibilidade); lib-003 (acúmulo de dívida) |
| lib-058 | Testes em PRs humano-agente vs. humanos | G1 | testes | testes | P | manutenibilidade, testabilidade | — | — | — | — | 1 2 3 | lib-037, lib-148 (test smells); lib-035 (testes inadequados em PRs de IA) |
| lib-061 | Prevendo métodos desnecessários gerados por agentes | G5 | geração de código | código | P | duplicação, complexidade, manutenibilidade | P6 | identificação, priorização | PA | experimento ou benchmark automatizado | 1 2 3 4 5 | lib-063 (tamanho de PR e esforço de revisão); lib-027 (duplicação/código redundante); lib-132 (inchaço de código) |
| lib-063 | Uso de codificação agêntica em PRs do GitHub | G7 | documentação, geração de código, testes | código, documentação, testes | P | manutenibilidade, confiabilidade e correção, legibilidade | P2, P5 | comunicação, identificação, pagamento, prevenção, representação e documentação | OU | mineração de repositórios | 1 2 3 4 5 | lib-035 (aceitação de PRs agênticos); lib-011, lib-072 (arquivo de diretrizes do projeto para o agente); lib-061 (PRs grandes e carga de revisão) |
| lib-070 | Especificações na geração de código: de vibe a spec | G8 | geração de código | código, design | P | confiabilidade e correção, legibilidade, manutenibilidade, modularidade, duplicação | P2 | prevenção | PA | experimento ou benchmark automatizado | 1 2 3 4 5 | lib-072, lib-119 (desenvolvimento guiado por especificação); lib-029 (documento e plano antes da geração); lib-086 (especificação e testes antes da implementação) |
| lib-072 | Fluxo spec-driven para DDD assistido por IA | G8 | arquitetura e design, geração de código | arquitetura, documentação | P | manutenibilidade, modularidade | P2 | prevenção, representação e documentação | PA | estudo de caso | 1 2 3 4 5 | lib-011, lib-063 (CLAUDE.md/AGENTS.md como contrato); lib-029, lib-127 (deriva arquitetural) |
| lib-075 | Sistema de avaliação de qualidade com Copilot | G5 | — | nenhum explícito | P | manutenibilidade, complexidade, confiabilidade e correção, segurança, desempenho | P6 | identificação, medição | PA | experimento ou benchmark automatizado | 2 3 4 5 | lib-113, lib-142 (LLM combinado à análise estática); lib-119 (avaliação multidimensional) |
| lib-085 | Legibilidade de snippets do ChatGPT vs. Stack Overflow | G3 | geração de código | código | P | legibilidade, manutenibilidade | P1 | identificação | R | — | 1 2 3 | lib-112 (snippets do ChatGPT com análise estática); lib-012 (smells em código gerado); lib-021 (legibilidade) |
| lib-086 | ARC: compilação agêntica de requisitos orientada a testes | G8 | — | nenhum explícito | — | confiabilidade e correção, manutenibilidade, modularidade | P2, P7 | prevenção, representação e documentação | PA | experimento ou benchmark automatizado | 4 5 | lib-029 (planejamento antes da implementação); lib-180, lib-148 (testes como guia/garantia); lib-040 (itens atômicos e testáveis) |
| lib-101 | Participação de agentes em issues e bugs novos | G2 | — | nenhum explícito | P | confiabilidade e correção | — | — | — | — | 2 3 | lib-044, lib-132 (efeitos da adoção de IA sobre a qualidade ao longo do tempo); lib-063, lib-036 (agentes em projetos abertos (AIDev)) |
| lib-102 | PyCraft: LLMs e transformação por exemplo | G4 | — | nenhum explícito | — | desempenho, manutenibilidade, confiabilidade e correção | P3, P7 | pagamento | PA | experimento ou benchmark automatizado | 4 5 | lib-130 (manutenção automatizada com LLM); lib-180 (geração de testes para validar); lib-126 (transformação validada) |
| lib-108 | Código comentado defeituoso aumenta defeitos gerados | G3 | geração de código | nenhum explícito | P | segurança, confiabilidade e correção | P9 | identificação, prevenção | EA | experimento ou benchmark automatizado | 1 2 3 4 5 | lib-112, lib-119 (defeitos/CWE no código gerado); lib-135, lib-181 (engenharia de prompt como mitigação) |
| lib-112 | Qualidade e segurança do Python do ChatGPT | G3 | geração de código, manutenção e correção | código | P | manutenibilidade, confiabilidade e correção, segurança | P1 | identificação | R | — | 1 2 3 | lib-085 (snippets do ChatGPT); lib-108 (vulnerabilidades CWE); lib-027 (Pylint/análise estática) |
| lib-113 | Llm4sa: inspeção de alertas estáticos com LLM | G5 | — | nenhum explícito | P | confiabilidade e correção, segurança | P6 | identificação, priorização | PA | experimento ou benchmark automatizado | 2 3 4 5 | lib-075 (LLM + análise estática); lib-012 (defeitos detectados estaticamente) |
| lib-119 | Qualidade de código gerado por estratégia de prompting | G3 | geração de código | código | P | manutenibilidade, duplicação, confiabilidade e correção, segurança | P1, P2, P9 | prevenção | EA | experimento ou benchmark automatizado | 1 2 3 4 5 | lib-029, lib-072, lib-086 (especificação/contexto para guiar a geração); lib-040, lib-120 (SAST/DAST em CI); lib-024 (avaliação multidimensional) |
| lib-120 | Geração de código por IA em fluxos ágeis | G8 | geração de código | código | P | manutenibilidade, legibilidade, segurança, confiabilidade e correção | P1, P8 | identificação, monitoramento, prevenção, representação e documentação | OU | survey ou métodos mistos | 1 2 3 4 5 | lib-012, lib-040 (gates de CI/CD); lib-011 (modelo de maturidade) |
| lib-121 | Detecção de code smells com IA no ensino | G5 | — | código | P | manutenibilidade | P5, P6 | identificação, pagamento | EA | experimento com participantes | 2 3 4 5 | lib-142 (detecção de smells com LLM); lib-148 (contexto educacional) |
| lib-125 | SATD induzida por IA generativa (GIST) | G2 | geração de código, testes, documentação | design, requisitos, testes, documentação | E | confiabilidade e correção, manutenibilidade | P5 | identificação, prevenção, representação e documentação | R | — | 1 2 3 | lib-003 (SATD ligada à IA); lib-132 (déficit de conhecimento / dívida cognitiva) |
| lib-126 | ACE: remediação de dívida técnica com refatorações validadas | G4 | — | código | A | manutenibilidade, legibilidade, complexidade, confiabilidade e correção | P3 | identificação, medição, monitoramento, pagamento | PA | uso em produção ou piloto industrial | 2 3 4 5 | lib-031 (CodeHealth); lib-021, lib-135 (refatoração com LLM); lib-142 (detecção de smells antes da remediação) |
| lib-127 | Governança design-first para agentes de IA | G8 | arquitetura e design, geração de código, manutenção e correção | arquitetura, código | P | manutenibilidade, complexidade, modularidade | P1, P2 | prevenção, identificação | PA | experimento ou benchmark automatizado | 1 2 3 4 5 | lib-029, lib-072 (conformidade/deriva arquitetural); lib-040 (guardrails executáveis em CI) |
| lib-130 | ATeam: manutenção governada assistida por LLM | G8 | — | nenhum explícito | — | confiabilidade e correção, manutenibilidade, segurança | P5, P8 | prevenção, pagamento, representação e documentação | PA | experimento ou benchmark automatizado | 4 5 | lib-005 (portões por risco); lib-102 (manutenção automatizada) |
| lib-132 | Efeitos de assistentes de IA na manutenibilidade | G2 | — | nenhum explícito | A | manutenibilidade, testabilidade | — | — | — | — | 2 3 | lib-044 (efeito downstream da IA); lib-031, lib-025 (CodeHealth); lib-125 (déficit de conhecimento) |
| lib-135 | Refatoração com LLMs guiada por Fowler | G4 | — | nenhum explícito | P | manutenibilidade, complexidade, confiabilidade e correção | P3, P9 | pagamento | EA | experimento ou benchmark automatizado | 2 3 4 5 | lib-021 (Fowler); lib-181 (estratégias de prompt para refatorar); lib-126 (refatoração validada) |
| lib-142 | ICL vs. fine-tuning para detectar code smells | G5 | — | código, design | P | manutenibilidade | P6 | identificação | EA | experimento ou benchmark automatizado | 2 3 4 5 | lib-121 (detecção de smells com LLM); lib-126 (remediação de smells); lib-181 (smells em código Python) |
| lib-148 | Estudantes usando IA generativa para testes unitários | G6 | — | testes | P | testabilidade, manutenibilidade, confiabilidade e correção | P7 | prevenção | OU | experimento com participantes | 2 3 4 5 | lib-058, lib-037 (test smells); lib-121 (contexto educacional); lib-180 (geração de testes) |
| lib-163 | Caret: AI-IDE rastreável com laços de validação | G8 | geração de código | nenhum explícito | P | confiabilidade e correção | P1, P5 | identificação, monitoramento, prevenção, representação e documentação | PA | experimento ou benchmark automatizado | 1 2 3 4 5 | lib-038 (rastreabilidade do código gerado por IA); lib-180 (validação por testes com correção pelo LLM); lib-126 (transformação validada por testes) |
| lib-180 | Geração de testes com LLM para cobertura | G6 | — | testes | P | confiabilidade e correção, testabilidade | P7, P9 | prevenção, pagamento | PA | experimento ou benchmark automatizado | 2 3 4 5 | lib-086 (testes orientando a geração); lib-102 (testes para validar mudanças); lib-148 (geração de testes) |
| lib-181 | Copilot Chat corrigindo smells em código do Copilot | G4 | geração de código | código | P | legibilidade, manutenibilidade, complexidade | P3, P9 | pagamento | EA | experimento ou benchmark automatizado | 1 2 3 4 5 | lib-012 (smells em código gerado); lib-135 (prompt nomeando o smell); lib-126 (remediação de smells) |

## 5. Matriz grupo × RQ (nº de estudos que respondem)

| Grupo | RQ1 Origem | RQ2 Tipos | RQ3 Qualidade | RQ4 Práticas | RQ5 Avaliação |
|---|---|---|---|---|---|
| G1 Qualidade e dívida no código dos PRs agênticos | 5/5 | 5/5 | 5/5 | 1/5 | 1/5 |
| G2 Acúmulo e manifestação da dívida gerada por IA | 3/5 | 5/5 | 5/5 | 0/5 | 0/5 |
| G3 Qualidade intrínseca do código gerado por LLM | 7/7 | 7/7 | 7/7 | 2/7 | 2/7 |
| G4 Refatoração e remediação de dívida com LLM | 2/9 | 8/9 | 8/9 | 9/9 | 9/9 |
| G5 Detecção e revisão de qualidade com LLM | 1/7 | 7/7 | 7/7 | 7/7 | 7/7 |
| G6 Testes com IA | 0/2 | 2/2 | 2/2 | 2/2 | 2/2 |
| G7 PRs agênticos: revisão e supervisão humana | 3/4 | 3/4 | 3/4 | 4/4 | 4/4 |
| G8 Governança, processo e arquitetura para desenvolvimento com IA | 9/11 | 9/11 | 9/11 | 11/11 | 11/11 |
| **Total** | **30** | **46** | **46** | **36** | **36** |

Matriz categoria de prática × atividade de gestão de DT (estudos que respondem à RQ4):

| Categoria | prevenção | identificação | medição | priorização | monitoramento | pagamento | representação e documentação | comunicação |
|---|---|---|---|---|---|---|---|---|
| P1 Quality gates e análise estática no pipeline | 6 | 5 |  |  | 3 | 2 | 2 |  |
| P2 Contexto, especificação e arquitetura para guiar a IA | 9 | 3 |  |  | 1 | 2 | 3 | 1 |
| P3 Refatoração/remediação assistida por LLM com validação | 2 | 3 | 2 | 1 | 1 | 9 |  |  |
| P4 Revisão de código automatizada ou assistida por LLM | 1 | 2 |  | 1 | 1 |  |  |  |
| P5 Supervisão humana, proveniência e transparência do uso de IA | 6 | 5 |  |  | 1 | 4 | 4 | 3 |
| P6 Detecção de problemas com LLM ou modelos preditivos |  | 5 | 1 | 2 |  | 1 |  |  |
| P7 Testes gerados ou orientados por IA | 3 |  |  |  |  | 2 | 1 |  |
| P8 Governança, maturidade e gestão contínua da dívida | 4 | 2 |  |  | 2 | 2 | 2 |  |
| P9 Engenharia de prompt como mitigação | 3 | 1 |  |  |  | 3 |  |  |

## 6. Artigos por questão de pesquisa e motivo

Dentro de cada RQ, os estudos aparecem pelo grupo temático. O motivo diz o que o artigo traz para aquela pergunta.

### RQ1. Origem: em quais atividades do desenvolvimento o uso de IA generativa está associado ao surgimento de dívida técnica?

**30 estudos.** Responde quem mostra a IA como origem de dívida em alguma atividade (`rq1_origem_atividades`). Estudos em que a IA só mitiga dívida não entram.

Por atividade de origem: geração de código (26); manutenção e correção (6); testes (5); arquitetura e design (4); documentação (3); build e CI (1); refatoração (1).

**G1 Qualidade e dívida no código dos PRs agênticos**

- **lib-013** — Qualidade de código de build gerado por agentes: Mudanças de agentes em 66 arquivos de build introduziram 364 smells (uso de curingas, falta de tratamento de erro, dependências obsoletas).
- **lib-027** — PRs silenciosos gerados por IA: 36,88% dos PRs silenciosos de agentes aumentam a complexidade ciclomática e 30,60% aumentam os problemas Pylint, contra 3,23% e 9,70% que reduzem.
- **lib-032** — Problemas de qualidade pós-merge em PRs de agentes: PRs de correção de bugs de agentes, já mergeados, introduzem code smells críticos/maiores, bugs bloqueantes e horas de dívida técnica estimada pelo SonarQube.
- **lib-035** — Rejeição de PRs gerados por IA: PRs de IA são rejeitados (20,07% vs. 17,26%) sobretudo por implementação incompleta, testes inadequados, documentação insuficiente e problemas de qualidade de código.
- **lib-058** — Testes em PRs humano-agente vs. humanos: PRs humano-agente introduzem test smells (ex.: Assertion Roulette, Magic Number com deltas médios positivos) e tendem a adicionar testes em vez de manter os existentes, com risco de inchaço da suíte.

**G2 Acúmulo e manifestação da dívida gerada por IA**

- **lib-003** — SATD gerada por agentes de código: Agentes introduzem comentários SATD em commits (≈2,6% dos commits), sobretudo dívida de requisitos, código e design durante a geração de código.
- **lib-044** — Cursor: velocidade curta, complexidade longa: Após adotar o Cursor, os projetos têm aumento persistente de 30,3% em alertas de análise estática e 41,6% em complexidade cognitiva.
- **lib-125** — SATD induzida por IA generativa (GIST): Desenvolvedores registram SATD ao integrar código gerado por IA: dívida de design (33/81), requisitos (17/81) e testes (17/81), com IA como fonte (27,2%) ou catalisadora (42,0%) da dívida.

**G3 Qualidade intrínseca do código gerado por LLM**

- **lib-012** — Code smells em código humano vs. IA: Código gerado por LLM apresenta mais Multi-Nested Container, Long Parameter List, maior complexidade ciclomática (5,8 vs. 4,2) e 15% mais linhas.
- **lib-024** — Qualidade multidimensional de código de cinco ferramentas LLM: Sugestões geradas pelos assistentes contêm bugs e code smells em média 1,27–1,46 smells por sugestão, quase onipresentes em C, C++ e Java.
- **lib-025** — COMPASS: benchmark multidimensional de geração de código: Código gerado pelos LLMs apresenta com frequência smells como bumpy road (65–75%), métodos complexos (65–74%) e aninhamento profundo (26–43%).
- **lib-085** — Legibilidade de snippets do ChatGPT vs. Stack Overflow: Trechos gerados pelo ChatGPT apresentam problemas de legibilidade do SonarQube, sobretudo atributos não usados, exceções e falta de recursos recentes da API Java (try-with-resources, lambdas).
- **lib-108** — Código comentado defeituoso aumenta defeitos gerados: Com código comentado defeituoso no contexto, Copilot e Cursor reintroduzem defeitos no código gerado, com aumento relativo de até 58,17%.
- **lib-112** — Qualidade e segurança do Python do ChatGPT: 76,46% dos trechos gerados e 84,51% dos modificados pelo ChatGPT têm problemas Pylint, e as modificações do ChatGPT parecem introduzir problemas no código do desenvolvedor.
- **lib-119** — Qualidade de código gerado por estratégia de prompting: Todas as estratégias produziram código funcional, mas com problemas de confiabilidade, manutenibilidade, duplicação e alertas de segurança variáveis conforme a forma de interação.

**G4 Refatoração e remediação de dívida com LLM**

- **lib-043** — Qualidade e segurança em PRs agênticos de refatoração: Mesmo em PRs de refatoração, 24,17% dos arquivos alterados por agentes introduziram novos alertas Pylint e 4,7% novos achados Bandit.
- **lib-181** — Copilot Chat corrigindo smells em código do Copilot: Código gerado pelo Copilot contém smells de Python (sobretudo Multiply-Nested Container e Long Parameter List), atribuídos a sugestões otimizadas para aceitação e não para legibilidade.

**G5 Detecção e revisão de qualidade com LLM**

- **lib-061** — Prevendo métodos desnecessários gerados por agentes: Agentes geram código excessivo: 9,9% dos métodos em PRs revisados são removidos antes do merge, com nomes longos e mais linhas, sugerindo redundância.

**G7 PRs agênticos: revisão e supervisão humana**

- **lib-036** — Uso de agentes por desenvolvedores core e periféricos: Revisores apontam majoritariamente problemas de evolutibilidade (52,8–59,3%) no código dos agentes, e desenvolvedores o refatoram e corrigem antes do merge.
- **lib-038** — Autodeclaração de código gerado por IA: Comentários de autodeclaração registram que o código gerado pela IA precisa de refinamento, testes adicionais ou limpeza, com problemas de legibilidade, manutenibilidade, eficiência e tratamento de erros.
- **lib-063** — Uso de codificação agêntica em PRs do GitHub: 45,1% dos PRs do agente mergeados precisaram de revisões: correção de bugs (47,7%), documentação dessincronizada (29,0%), refatoração para remover duplicação e melhorar modularidade (27,1%) e estilo/lint (23,4%).

**G8 Governança, processo e arquitetura para desenvolvimento com IA**

- **lib-011** — Configuração de IA versionada e custo de qualidade: A adoção de agentes de código aumenta complexidade cognitiva, alertas de análise estática e duplicação nos repositórios (até +52,7% de complexidade sem configuração).
- **lib-029** — Documentos arquiteturais e planos na geração de código: Geração direta a partir de requisitos (vibe coding) produziu código incompleto, sem a arquitetura limpa e mais acoplado (Propagation Cost 14,39%).
- **lib-030** — Falhas e mitigações do uso de IA em sistemas (Reddit e GitHub): Discussões relatam código plausível mas errado, problemas de manutenibilidade e complexidade, lacunas de documentação e cobertura de testes e designs sugeridos pela IA que acrescentam dívida técnica, com depuração sendo a única tarefa com mais falhas que sucessos.
- **lib-040** — Command coding: metodologia para agentes de código: Agentes replicaram inconsistências iniciais (deriva de nomes de opções), geraram testes tautológicos e correções em cascata; o 'contágio de qualidade contextual' propaga dívida inicial.
- **lib-070** — Especificações na geração de código: de vibe a spec: Código gerado a partir de especificações vagas ou muito fragmentadas exige mais modificações lógicas, sintáticas e remoção de redundância (ex.: 432 linhas modificadas com linguagem natural vs. 54 com pseudocódigo fino; duplicação severa no nível de linha).
- **lib-072** — Fluxo spec-driven para DDD assistido por IA: Sem especificações e contratos, o desenvolvimento com IA leva a deriva arquitetural e refatoração tardia custosa.
- **lib-120** — Geração de código por IA em fluxos ágeis: Repositórios com código de IA têm maior densidade de problemas (19,48–32,45/KLOC vs. ~11,72), majoritariamente code smells, e menor legibilidade (aninhamento 4,2 vs. 2,7).
- **lib-127** — Governança design-first para agentes de IA: Sem governança, agentes geraram código com violações de camadas, deriva de especificação, código redundante (até +834 linhas) e aumento da complexidade máxima de 4 para 13 ao estender o sistema.
- **lib-163** — Caret: AI-IDE rastreável com laços de validação: Sem contexto e sem ciclos de validação, as sugestões de completar classes por LLM frequentemente não compilam ou falham nos testes JUnit (taxa de aprovação de base bem abaixo da configuração completa).

_Não respondem à RQ1:_ lib-005, lib-009, lib-021, lib-022, lib-031, lib-033, lib-037, lib-075, lib-086, lib-101, lib-102, lib-113, lib-121, lib-126, lib-130, lib-132, lib-135, lib-142, lib-148, lib-180

### RQ2. Tipos: quais tipos de dívida técnica surgem nesse contexto, e como são identificados (explicitamente ou por proxies)?

**46 estudos.** Responde quem mede dívida, explicitamente ou por proxy (`rq2_identificacao` diferente de "não se aplica"). Inclui a dívida tratada com IA em código humano (interpretação ampla da origem).

Por tipo de dívida: código (28); testes (11); documentação (8); design (7); arquitetura (4); build (3); requisitos (2).

Por forma de identificação: proxy (40); ambas (4); explícita (2). Dívida gerada pela IA: 30; dívida tratada com IA (inclui código humano): 16.

**G1 Qualidade e dívida no código dos PRs agênticos**

- **lib-013** — Qualidade de código de build gerado por agentes: Identificação proxy; dívida gerada pela IA (build). Caracteriza dívida de build (dependências obsoletas, wildcards, falta de tratamento de erro, URLs/credenciais fixas).
- **lib-027** — PRs silenciosos gerados por IA: Identificação proxy; dívida gerada pela IA (código). Evidencia dívida de código (complexidade, duplicação, convenções).
- **lib-032** — Problemas de qualidade pós-merge em PRs de agentes: Identificação ambas; dívida gerada pela IA (código). Discute explicitamente 'dívida de manutenibilidade' (code smells) e dívida técnica estimada pelo SonarQube introduzida por agentes, além de bugs.
- **lib-035** — Rejeição de PRs gerados por IA: Identificação proxy; dívida gerada pela IA (código, testes, documentação). Identifica explicitamente problemas de testes inadequados, documentação e qualidade de código como causas de rejeição de PRs de IA.
- **lib-058** — Testes em PRs humano-agente vs. humanos: Identificação proxy; dívida gerada pela IA (testes). Avalia dívida de testes via test smells e alerta para inchaço da suíte por adição sem manutenção.

**G2 Acúmulo e manifestação da dívida gerada por IA**

- **lib-003** — SATD gerada por agentes de código: Identificação explícita; dívida gerada pela IA (requisitos, design, código, testes, documentação, build). Fornece taxonomia de SATD gerada por agentes, com predomínio de dívida de requisitos, código e design e novas categorias (infraestrutura/pipeline, dependências, compatibilidade).
- **lib-044** — Cursor: velocidade curta, complexidade longa: Identificação ambas; dívida gerada pela IA (código). Discute explicitamente acúmulo de dívida técnica e 'dívida de complexidade' no código.
- **lib-101** — Participação de agentes em issues e bugs novos: Identificação proxy; dívida tratada com IA (sem tipo nomeado). Identifica dívida na forma de defeitos por proxy (bugs novos por projeto-mês), relacionando-os à complexidade da colaboração com agentes.
- **lib-125** — SATD induzida por IA generativa (GIST): Identificação explícita; dívida gerada pela IA (design, requisitos, testes, documentação). Caracteriza SATD ligada à IA: design, requisitos, testes e documentação.
- **lib-132** — Efeitos de assistentes de IA na manutenibilidade: Identificação ambas; dívida tratada com IA (sem tipo nomeado). Mede por tempo de conclusão, CodeHealth, cobertura de testes, produtividade percebida (SPACE).

**G3 Qualidade intrínseca do código gerado por LLM**

- **lib-012** — Code smells em código humano vs. IA: Identificação proxy; dívida gerada pela IA (código, design, documentação, build). Discute explicitamente dívida de código/design, dívida latente por falta de documentação de intenção e 'dívida de configuração' por dependências obsoletas.
- **lib-024** — Qualidade multidimensional de código de cinco ferramentas LLM: Identificação proxy; dívida gerada pela IA (código). Discute explicitamente code smells (dívida de código) e bugs no código gerado.
- **lib-025** — COMPASS: benchmark multidimensional de geração de código: Identificação proxy; dívida gerada pela IA (código). Aponta code smells em código gerado como fonte de custo de manutenção (dívida de código).
- **lib-085** — Legibilidade de snippets do ChatGPT vs. Stack Overflow: Identificação proxy; dívida gerada pela IA (código). Analisa code smells de legibilidade detectados pelo SonarQube no código gerado.
- **lib-108** — Código comentado defeituoso aumenta defeitos gerados: Identificação proxy; dívida gerada pela IA (sem tipo nomeado). Trata explicitamente de defeitos (CWEs) introduzidos no código gerado.
- **lib-112** — Qualidade e segurança do Python do ChatGPT: Identificação proxy; dívida gerada pela IA (código). Identifica explicitamente problemas de código (convenções, refatoração, avisos) e defeitos/vulnerabilidades.
- **lib-119** — Qualidade de código gerado por estratégia de prompting: Identificação proxy; dívida gerada pela IA (código). Mede por testes funcionais aprovados, issues de confiabilidade/manutenibilidade/segurança (SonarQube), duplicação, alertas CodeQL.

**G4 Refatoração e remediação de dívida com LLM**

- **lib-021** — Refatoração de classes Python com GPT-4o: Identificação proxy; dívida tratada com IA (código). Mede por taxa de aprovação nos testes, pass@k, avisos Pylint/Flake8, issues SonarCloud.
- **lib-022** — Refatoração agêntica: estudo empírico de agentes: Identificação proxy; dívida tratada com IA (código, design). Analisa explicitamente smells de design e implementação, constatando que agentes não os reduzem de forma consistente.
- **lib-031** — Código amigável para IA e CodeHealth: Identificação proxy; dívida tratada com IA (código). Relaciona dívida de código (smells capturados pelo CodeHealth) a maior risco de falha da IA.
- **lib-037** — Refatoração de test smells com LLMs agênticos: Identificação proxy; dívida tratada com IA (testes). Trata explicitamente test smells (dívida de testes).
- **lib-043** — Qualidade e segurança em PRs agênticos de refatoração: Identificação proxy; dívida gerada pela IA (código). Discute issues de lint/qualidade de código introduzidas ou removidas como dívida técnica rastreada.
- **lib-126** — ACE: remediação de dívida técnica com refatorações validadas: Identificação ambas; dívida tratada com IA (código). Trata explicitamente dívida técnica de código (code smells em nível de função) e sua remediação.
- **lib-135** — Refatoração com LLMs guiada por Fowler: Identificação proxy; dívida tratada com IA (sem tipo nomeado). Mede por taxa de sucesso, compilação, novas falhas/erros de teste, CodeBLEU.
- **lib-181** — Copilot Chat corrigindo smells em código do Copilot: Identificação proxy; dívida gerada pela IA (código). Trata explicitamente code smells (dívida de código) em código gerado.

**G5 Detecção e revisão de qualidade com LLM**

- **lib-005** — RADAR: revisão automatizada de baixo risco na Meta: Identificação proxy; dívida tratada com IA (sem tipo nomeado). Mede por taxa de aprovação automática, taxa de reversão (revert), taxa de incidentes de produção, tempo mediano até fechamento.
- **lib-009** — SWR-Bench: benchmark de revisão automatizada com LLM: Identificação proxy; dívida tratada com IA (sem tipo nomeado). Mede por precisão, recall, F1, média de falsos positivos por PR.
- **lib-061** — Prevendo métodos desnecessários gerados por agentes: Identificação proxy; dívida gerada pela IA (código). Aborda código redundante/desnecessário gerado por agentes como problema de qualidade do código, sem usar o termo dívida.
- **lib-075** — Sistema de avaliação de qualidade com Copilot: Identificação proxy; dívida tratada com IA (sem tipo nomeado). Mede por acurácia, recall, F1, tempo de processamento.
- **lib-113** — Llm4sa: inspeção de alertas estáticos com LLM: Identificação proxy; dívida tratada com IA (sem tipo nomeado). Trata de defeitos (bugs de memória e ponteiro) reportados por analisadores estáticos.
- **lib-121** — Detecção de code smells com IA no ensino: Identificação proxy; dívida tratada com IA (código). Trata code smells como indícios de falhas de design que afetam manutenção.
- **lib-142** — ICL vs. fine-tuning para detectar code smells: Identificação proxy; dívida tratada com IA (código, design). Trata code smells como dívida de código/design associada à dívida técnica.

**G6 Testes com IA**

- **lib-148** — Estudantes usando IA generativa para testes unitários: Identificação proxy; dívida tratada com IA (testes). Mede test smells em suítes produzidas com apoio de IA, sem diferenças entre estratégias.
- **lib-180** — Geração de testes com LLM para cobertura: Identificação proxy; dívida tratada com IA (testes). Mitiga indiretamente a dívida de testes ao ampliar a cobertura.

**G7 PRs agênticos: revisão e supervisão humana**

- **lib-036** — Uso de agentes por desenvolvedores core e periféricos: Identificação proxy; dívida gerada pela IA (sem tipo nomeado). Mede por distribuição de tipos de tarefa, intensidade de revisão (comentários), tipos de issues de revisão, taxa de PRs modificados.
- **lib-038** — Autodeclaração de código gerado por IA: Identificação proxy; dívida gerada pela IA (código, documentação, testes). Identifica por proxy, nos comentários de autodeclaração, dívida de código e de testes e defeitos assinalados pelos próprios desenvolvedores (10% dos comentários alertam para possíveis erros).
- **lib-063** — Uso de codificação agêntica em PRs do GitHub: Identificação proxy; dívida gerada pela IA (código, documentação, testes). Indica problemas de documentação, testes, defeitos e estilo/refatoração que exigem retrabalho.

**G8 Governança, processo e arquitetura para desenvolvimento com IA**

- **lib-011** — Configuração de IA versionada e custo de qualidade: Identificação proxy; dívida gerada pela IA (código). Evidencia dívida de código expressa em complexidade, avisos estáticos e duplicação após adoção de agentes.
- **lib-029** — Documentos arquiteturais e planos na geração de código: Identificação proxy; dívida gerada pela IA (arquitetura). Trata de deriva/não conformidade arquitetural e acoplamento em código gerado sem guia de design, sem usar o termo dívida.
- **lib-030** — Falhas e mitigações do uso de IA em sistemas (Reddit e GitHub): Identificação proxy; dívida gerada pela IA (código, design, documentação, testes). Identifica por proxy (classes de falha extraídas de discussões) defeitos, problemas de manutenibilidade e complexidade e lacunas de documentação e cobertura de testes, com menção explícita a dívida técnica.
- **lib-040** — Command coding: metodologia para agentes de código: Identificação proxy; dívida gerada pela IA (código, arquitetura, testes). Discute dívida técnica e deriva arquitetural no vibe coding e dívida de testes (testes tautológicos) e de código (deriva de opções) observadas.
- **lib-070** — Especificações na geração de código: de vibe a spec: Identificação proxy; dívida gerada pela IA (código, design). Identifica por proxies problemas de código e design no código gerado: linhas que precisam de correção lógica, sintática ou remoção de redundância e notas de estrutura, estilo e concisão.
- **lib-072** — Fluxo spec-driven para DDD assistido por IA: Identificação proxy; dívida gerada pela IA (arquitetura, documentação). Discute degradação/deriva arquitetural induzida por IA e dívida técnica acumulada em legados.
- **lib-120** — Geração de código por IA em fluxos ágeis: Identificação proxy; dívida gerada pela IA (código). Discute code smells, bugs e vulnerabilidades latentes no código gerado.
- **lib-127** — Governança design-first para agentes de IA: Identificação proxy; dívida gerada pela IA (arquitetura, código). Discute explicitamente acúmulo de dívida técnica e erosão/deriva arquitetural causadas por agentes.
- **lib-163** — Caret: AI-IDE rastreável com laços de validação: Identificação proxy; dívida gerada pela IA (sem tipo nomeado). Identifica por proxy defeitos no código gerado (falhas de compilação e de testes JUnit).

_Não respondem à RQ2:_ lib-033, lib-086, lib-102, lib-130

### RQ3. Qualidade: quais atributos de qualidade são investigados como afetados por essa dívida?

**46 estudos.** Responde quem responde à RQ2 e liga atributos de qualidade à dívida medida.

Por atributo: manutenibilidade (40); confiabilidade e correção (30); complexidade (19); segurança (14); legibilidade (13); duplicação (9); testabilidade (8); modularidade (7); desempenho (6); usabilidade (1).

**G1 Qualidade e dívida no código dos PRs agênticos**

- **lib-013** — Qualidade de código de build gerado por agentes: Aborda manutenibilidade e segurança de scripts de build.
- **lib-027** — PRs silenciosos gerados por IA: Mede complexidade, problemas de qualidade Pylint e segurança.
- **lib-032** — Problemas de qualidade pós-merge em PRs de agentes: Avalia manutenibilidade, confiabilidade, segurança (hotspots), complexidade cognitiva e duplicação.
- **lib-035** — Rejeição de PRs gerados por IA: Relaciona rejeições a correção (implementação incompleta), segurança, desempenho e qualidade de código.
- **lib-058** — Testes em PRs humano-agente vs. humanos: Compara qualidade/manutenibilidade de testes por test smells, sem diferença prática.

**G2 Acúmulo e manifestação da dívida gerada por IA**

- **lib-003** — SATD gerada por agentes de código: Avalia legibilidade e acionabilidade dos comentários de dívida e discute impacto na manutenção.
- **lib-044** — Cursor: velocidade curta, complexidade longa: Mostra aumento persistente de complexidade e avisos estáticos, com efeito inconclusivo em duplicação.
- **lib-101** — Participação de agentes em issues e bugs novos: Liga a participação de agentes à confiabilidade (menos bugs novos, coeficiente −4,211) e à eficiência de correção, com efeitos dependentes do contexto do projeto.
- **lib-125** — SATD induzida por IA generativa (GIST): Aborda incerteza sobre correção e manutenibilidade de código gerado.
- **lib-132** — Efeitos de assistentes de IA na manutenibilidade: Mede manutenibilidade (CodeHealth, eficiência de evolução) e cobertura de testes.

**G3 Qualidade intrínseca do código gerado por LLM**

- **lib-012** — Code smells em código humano vs. IA: Mostra maior complexidade, menor coesão e menos duplicação no código de IA.
- **lib-024** — Qualidade multidimensional de código de cinco ferramentas LLM: Mede correção funcional, confiabilidade, manutenibilidade e complexidade comparando ferramentas e linguagens.
- **lib-025** — COMPASS: benchmark multidimensional de geração de código: Mede manutenibilidade, complexidade, corretude e desempenho.
- **lib-085** — Legibilidade de snippets do ChatGPT vs. Stack Overflow: Foca na legibilidade, comparando IA e humanos em limpeza, convenções e clareza de intenção.
- **lib-108** — Código comentado defeituoso aumenta defeitos gerados: Aborda segurança e correção do código gerado.
- **lib-112** — Qualidade e segurança do Python do ChatGPT: Mede issues de qualidade e vulnerabilidades de segurança.
- **lib-119** — Qualidade de código gerado por estratégia de prompting: Compara manutenibilidade, duplicação, confiabilidade e segurança do código gerado por estratégia.

**G4 Refatoração e remediação de dívida com LLM**

- **lib-021** — Refatoração de classes Python com GPT-4o: Mostra ganhos modestos em complexidade e estilo à custa de legibilidade.
- **lib-022** — Refatoração agêntica: estudo empírico de agentes: Mede efeitos em tamanho de classe, complexidade (WMC) e motivações de manutenibilidade e legibilidade.
- **lib-031** — Código amigável para IA e CodeHealth: Aborda manutenibilidade e preservação de comportamento (correção).
- **lib-037** — Refatoração de test smells com LLMs agênticos: Aborda legibilidade e manutenibilidade de testes e preservação de comportamento.
- **lib-043** — Qualidade e segurança em PRs agênticos de refatoração: Mede compreensibilidade, confiabilidade, manutenibilidade, modularidade, usabilidade e segurança.
- **lib-126** — ACE: remediação de dívida técnica com refatorações validadas: Foca em manutenibilidade/compreensibilidade medidas por CodeHealth e preservação de correção.
- **lib-135** — Refatoração com LLMs guiada por Fowler: Mede complexidade, tamanho e acoplamento após refatoração e a preservação de comportamento.
- **lib-181** — Copilot Chat corrigindo smells em código do Copilot: Associa os smells a perda de legibilidade, manutenibilidade e aumento de complexidade.

**G5 Detecção e revisão de qualidade com LLM**

- **lib-005** — RADAR: revisão automatizada de baixo risco na Meta: Mede confiabilidade/segurança de produção (reverts e incidentes) de mudanças revisadas automaticamente.
- **lib-009** — SWR-Bench: benchmark de revisão automatizada com LLM: Distingue mudanças evolutivas (manutenibilidade) e funcionais (correção), mostrando melhor detecção das funcionais.
- **lib-061** — Prevendo métodos desnecessários gerados por agentes: Associa redundância, tamanho e complexidade dos métodos à sua remoção.
- **lib-075** — Sistema de avaliação de qualidade com Copilot: Avalia manutenibilidade, complexidade, confiabilidade, segurança e desempenho.
- **lib-113** — Llm4sa: inspeção de alertas estáticos com LLM: Contribui para confiabilidade e segurança ao confirmar bugs reais e reduzir falsos positivos.
- **lib-121** — Detecção de code smells com IA no ensino: Relaciona detecção de smells à manutenibilidade.
- **lib-142** — ICL vs. fine-tuning para detectar code smells: Relaciona smells à manutenibilidade.

**G6 Testes com IA**

- **lib-148** — Estudantes usando IA generativa para testes unitários: Avalia eficácia (mutation score, cobertura) e qualidade de código de teste.
- **lib-180** — Geração de testes com LLM para cobertura: Busca confiabilidade por meio de cobertura de testes.

**G7 PRs agênticos: revisão e supervisão humana**

- **lib-036** — Uso de agentes por desenvolvedores core e periféricos: Indica que preocupações de revisão sobre código de agentes concentram-se em evolvabilidade/manutenibilidade e que parte dos PRs é integrada sem verificação.
- **lib-038** — Autodeclaração de código gerado por IA: Liga a insatisfação com o código de IA a legibilidade, manutenibilidade, eficiência e tratamento de erros.
- **lib-063** — Uso de codificação agêntica em PRs do GitHub: Aborda correção, manutenibilidade e aderência a padrões do projeto.

**G8 Governança, processo e arquitetura para desenvolvimento com IA**

- **lib-011** — Configuração de IA versionada e custo de qualidade: Mede manutenibilidade via complexidade cognitiva, avisos estáticos e duplicação.
- **lib-029** — Documentos arquiteturais e planos na geração de código: Mede modularidade/manutenibilidade (M-Score, PC) e correção funcional.
- **lib-030** — Falhas e mitigações do uso de IA em sistemas (Reddit e GitHub): Liga essas falhas a correção, desempenho, manutenibilidade/complexidade, documentação e testabilidade, com 49% dos registros levantando alguma preocupação de qualidade.
- **lib-040** — Command coding: metodologia para agentes de código: Reporta manutenibilidade, complexidade, cobertura de testes e segurança do código produzido.
- **lib-070** — Especificações na geração de código: de vibe a spec: Liga esses problemas a correção, legibilidade, manutenibilidade, modularidade e duplicação, com o nível de módulo obtendo maior solidez estrutural e concisão.
- **lib-072** — Fluxo spec-driven para DDD assistido por IA: Aborda preservação de camadas e contextos delimitados (modularidade) e memória do projeto.
- **lib-120** — Geração de código por IA em fluxos ágeis: Compara manutenibilidade, legibilidade e segurança de código de IA vs humano.
- **lib-127** — Governança design-first para agentes de IA: Mede manutenibilidade, complexidade e conformidade de camadas.
- **lib-163** — Caret: AI-IDE rastreável com laços de validação: Liga esses defeitos à correção funcional e à confiança no código gerado, com a rastreabilidade como atributo complementar.

_Não respondem à RQ3:_ lib-033, lib-086, lib-102, lib-130

### RQ4. Práticas (núcleo): quais práticas, métodos ou ferramentas de ES são propostos, e em quais atividades de gestão de DT atuam?

**36 estudos.** Responde quem propõe, avalia ou observa em uso uma prática (`rq4_status`). Os que só recomendam práticas na discussão ficam listados à parte.


| Categoria de prática | Respondem à RQ4 | Só recomendam |
|---|---|---|
| P1 Quality gates e análise estática no pipeline | lib-013, lib-030, lib-040, lib-119, lib-120, lib-127, lib-163 | lib-012, lib-027, lib-085, lib-112 |
| P2 Contexto, especificação e arquitetura para guiar a IA | lib-011, lib-029, lib-040, lib-063, lib-070, lib-072, lib-086, lib-119, lib-127 | — |
| P3 Refatoração/remediação assistida por LLM com validação | lib-021, lib-022, lib-031, lib-037, lib-043, lib-102, lib-126, lib-135, lib-181 | — |
| P4 Revisão de código automatizada ou assistida por LLM | lib-005, lib-009 | — |
| P5 Supervisão humana, proveniência e transparência do uso de IA | lib-030, lib-033, lib-036, lib-038, lib-063, lib-121, lib-130, lib-163 | lib-125 |
| P6 Detecção de problemas com LLM ou modelos preditivos | lib-061, lib-075, lib-113, lib-121, lib-142 | — |
| P7 Testes gerados ou orientados por IA | lib-086, lib-102, lib-148, lib-180 | lib-035 |
| P8 Governança, maturidade e gestão contínua da dívida | lib-011, lib-040, lib-120, lib-130 | lib-044 |
| P9 Engenharia de prompt como mitigação | lib-108, lib-119, lib-135, lib-180, lib-181 | — |

Por atividade de gestão de DT: prevenção (21); identificação (18); medição (3); priorização (4); monitoramento (5); pagamento (16); representação e documentação (7); comunicação (3).

**G1 Qualidade e dívida no código dos PRs agênticos**

- **lib-013** — Qualidade de código de build gerado por agentes: Indica analisador estático de build e refatorações específicas como formas de detectar e reduzir smells. Status: prática existente avaliada. Atua em: pagamento. Papel da IA: ambos. _[P1]_

**G3 Qualidade intrínseca do código gerado por LLM**

- **lib-108** — Código comentado defeituoso aumenta defeitos gerados: Avalia engenharia de prompt como mitigação, com eficácia limitada (≤21,84%). Status: prática existente avaliada. Atua em: identificação, prevenção. Papel da IA: prática sobre a dívida gerada por IA. _[P9]_
- **lib-119** — Qualidade de código gerado por estratégia de prompting: Avalia Context Engineering e Specification-Driven Development como práticas de interação e recomenda acoplar avaliação automatizada de qualidade. Status: prática existente avaliada. Atua em: prevenção. Papel da IA: prática sobre a dívida gerada por IA. _[P1, P2, P9]_

**G4 Refatoração e remediação de dívida com LLM**

- **lib-021** — Refatoração de classes Python com GPT-4o: Avalia a refatoração automatizada com GPT-4o como prática de melhoria de qualidade, com validação por testes. Status: prática existente avaliada. Atua em: pagamento. Papel da IA: IA como ferramenta da prática. _[P3]_
- **lib-022** — Refatoração agêntica: estudo empírico de agentes: Avalia a refatoração agêntica como prática de mitigação de problemas de qualidade, com eficácia limitada para smells de alto nível. Status: prática existente avaliada. Atua em: identificação, pagamento. Papel da IA: IA como ferramenta da prática. _[P3]_
- **lib-031** — Código amigável para IA e CodeHealth: Propõe CodeHealth como guia para intervenções de IA e guardrails em código não saudável. Status: prática existente avaliada. Atua em: medição, pagamento, prevenção, priorização. Papel da IA: ambos. _[P3]_
- **lib-037** — Refatoração de test smells com LLMs agênticos: Avalia fluxos agênticos de um/dois/quatro agentes para detectar e remover test smells. Status: prática existente avaliada. Atua em: identificação, pagamento. Papel da IA: IA como ferramenta da prática. _[P3]_
- **lib-043** — Qualidade e segurança em PRs agênticos de refatoração: refatoração realizada por agentes de código; guardrails com ferramenta no loop (lint e segurança) antes da submissão do PR Status: prática observada em uso. Atua em: pagamento, prevenção. Papel da IA: ambos. _[P3]_
- **lib-102** — PyCraft: LLMs e transformação por exemplo: Propõe validar a saída do LLM com testes gerados e análise estática e dinâmica para mitigar alucinações. Status: proposta e avaliada. Atua em: pagamento. Papel da IA: IA como ferramenta da prática. _[P3, P7]_
- **lib-126** — ACE: remediação de dívida técnica com refatorações validadas: Propõe ferramenta de refatoração com LLM e camada de validação para remediar dívida técnica. Status: proposta e avaliada. Atua em: identificação, medição, monitoramento, pagamento. Papel da IA: IA como ferramenta da prática. _[P3]_
- **lib-135** — Refatoração com LLMs guiada por Fowler: Avalia estratégias de engenharia de prompt baseadas em boas práticas para refatoração por LLM. Status: prática existente avaliada. Atua em: pagamento. Papel da IA: IA como ferramenta da prática. _[P3, P9]_
- **lib-181** — Copilot Chat corrigindo smells em código do Copilot: Avalia o uso do Copilot Chat com prompts de diferentes níveis de detalhe para corrigir smells. Status: prática existente avaliada. Atua em: pagamento. Papel da IA: ambos. _[P3, P9]_

**G5 Detecção e revisão de qualidade com LLM**

- **lib-005** — RADAR: revisão automatizada de baixo risco na Meta: Propõe e avalia um funil em camadas (elegibilidade, heurísticas, score de risco, revisão por LLM, validação determinística) para revisar mudanças geradas por IA com segurança. Status: proposta e avaliada. Atua em: identificação, monitoramento, prevenção, priorização. Papel da IA: ambos. _[P4]_
- **lib-009** — SWR-Bench: benchmark de revisão automatizada com LLM: Propõe o benchmark SWR-Bench e a estratégia de agregação de múltiplas revisões para melhorar a revisão automatizada. Status: proposta e avaliada. Atua em: identificação. Papel da IA: IA como ferramenta da prática. _[P4]_
- **lib-061** — Prevendo métodos desnecessários gerados por agentes: Propõe e avalia um modelo preditivo para priorizar a revisão de métodos provavelmente desnecessários. Status: proposta e avaliada. Atua em: identificação, priorização. Papel da IA: prática sobre a dívida gerada por IA. _[P6]_
- **lib-075** — Sistema de avaliação de qualidade com Copilot: Propõe ferramenta baseada em Copilot integrada à análise estática para detectar defeitos e sugerir otimizações. Status: proposta e avaliada. Atua em: identificação, medição. Papel da IA: IA como ferramenta da prática. _[P6]_
- **lib-113** — Llm4sa: inspeção de alertas estáticos com LLM: Propõe e avalia a ferramenta Llm4sa para filtrar falsos positivos de analisadores estáticos. Status: proposta e avaliada. Atua em: identificação, priorização. Papel da IA: IA como ferramenta da prática. _[P6]_
- **lib-121** — Detecção de code smells com IA no ensino: Avalia, por percepção, o uso de IA como apoio à detecção de code smells com supervisão humana. Status: prática existente avaliada. Atua em: identificação, pagamento. Papel da IA: IA como ferramenta da prática. _[P5, P6]_
- **lib-142** — ICL vs. fine-tuning para detectar code smells: Avalia ICL e fine-tuning de LLMs como técnicas de detecção de code smells. Status: prática existente avaliada. Atua em: identificação. Papel da IA: IA como ferramenta da prática. _[P6]_

**G6 Testes com IA**

- **lib-148** — Estudantes usando IA generativa para testes unitários: geração de testes unitários assistida por ChatGPT; prompting iterativo para preservar controle sobre os testes; estratégias de divisão entre ideia e implementação do teste (humano vs. IA) Status: prática observada em uso. Atua em: prevenção. Papel da IA: IA como ferramenta da prática. _[P7]_
- **lib-180** — Geração de testes com LLM para cobertura: Propõe framework de geração de testes com LLM e feedback de cobertura. Status: proposta e avaliada. Atua em: prevenção, pagamento. Papel da IA: IA como ferramenta da prática. _[P7, P9]_

**G7 PRs agênticos: revisão e supervisão humana**

- **lib-033** — Revisão e governança de PRs assistidos por IA: Levanta e categoriza diretrizes de governança existentes (divulgação, instruções de uso, limites de envolvimento da IA). Status: prática observada em uso. Atua em: prevenção, comunicação. Papel da IA: prática sobre a dívida gerada por IA. _[P5]_
- **lib-036** — Uso de agentes por desenvolvedores core e periféricos: revisão de código humana dos PRs de agentes; refatoração humana do código do agente antes do merge; exigir que todos os checks de CI passem antes de aceitar; rubricas e checklists padronizados de revisão; auditorias e quality gates liderados por desenvolvedores core Status: prática observada em uso. Atua em: identificação, pagamento, prevenção. Papel da IA: prática sobre a dívida gerada por IA. _[P5]_
- **lib-038** — Autodeclaração de código gerado por IA: Observa em uso a autodeclaração de código de IA (simples, com explicação, contexto ou indicação de qualidade, em nível de trecho ou arquivo) como forma de rastrear o código para revisão e depuração, e propõe diretrizes. Status: prática observada em uso. Atua em: comunicação, representação e documentação. Papel da IA: prática sobre a dívida gerada por IA. _[P5]_
- **lib-063** — Uso de codificação agêntica em PRs do GitHub: Recomenda PRs pequenos, arquivos de diretrizes do agente, confidence cards e checagens de convenções. Status: prática observada em uso. Atua em: comunicação, identificação, pagamento, prevenção, representação e documentação. Papel da IA: prática sobre a dívida gerada por IA. _[P2, P5]_

**G8 Governança, processo e arquitetura para desenvolvimento com IA**

- **lib-011** — Configuração de IA versionada e custo de qualidade: Propõe o modelo RAMP e indica arquivos de regras/padrões versionados como guardrails associados a menor degradação. Status: prática existente avaliada. Atua em: prevenção. Papel da IA: prática sobre a dívida gerada por IA. _[P2, P8]_
- **lib-029** — Documentos arquiteturais e planos na geração de código: Propõe e avalia um fluxo com documento arquitetural e plano de implementação para melhorar a qualidade do código gerado. Status: proposta e avaliada. Atua em: prevenção. Papel da IA: prática sobre a dívida gerada por IA. _[P2]_
- **lib-030** — Falhas e mitigações do uso de IA em sistemas (Reddit e GitHub): Observa em uso testes e CI (22,1%), revisão humana (18,2%), rejeição/reversão/correção (8,5%), implementação manual (4,3%) e refinamento de prompt (4,0%) como mitigações. Status: prática observada em uso. Atua em: identificação, prevenção. Papel da IA: ambos. _[P1, P5]_
- **lib-040** — Command coding: metodologia para agentes de código: Propõe metodologia com cinco pilares, incluindo revisão multimodelo e quality gates automatizados, e a hipótese de contágio contextual de qualidade. Status: proposta e avaliada. Atua em: prevenção, identificação, monitoramento, pagamento. Papel da IA: ambos. _[P1, P2, P8]_
- **lib-070** — Especificações na geração de código: de vibe a spec: Propõe e avalia o desenvolvimento guiado por especificação com pseudocódigo estruturado fino em granularidade de módulo como forma de prevenir a dívida do vibe coding. Status: proposta e avaliada. Atua em: prevenção. Papel da IA: prática sobre a dívida gerada por IA. _[P2]_
- **lib-072** — Fluxo spec-driven para DDD assistido por IA: Propõe fluxo spec-driven com contratos arquiteturais em markdown e registro de decisões. Status: proposta e avaliada. Atua em: prevenção, representação e documentação. Papel da IA: prática sobre a dívida gerada por IA. _[P2]_
- **lib-086** — ARC: compilação agêntica de requisitos orientada a testes: Propõe um laço agêntico test-driven com rastreabilidade para reduzir alucinação e omissão de requisitos. Status: proposta e avaliada. Atua em: prevenção, representação e documentação. Papel da IA: ambos. _[P2, P7]_
- **lib-120** — Geração de código por IA em fluxos ágeis: Propõe modelo de maturidade AI-MM e escala AICTS e relata práticas como revisão por pares e gates de CI/CD específicos para IA. Status: prática observada em uso. Atua em: identificação, monitoramento, prevenção, representação e documentação. Papel da IA: prática sobre a dívida gerada por IA. _[P1, P8]_
- **lib-127** — Governança design-first para agentes de IA: Propõe e avalia governança design-first com contratos e guardrails executáveis. Status: proposta e avaliada. Atua em: prevenção, identificação. Papel da IA: prática sobre a dívida gerada por IA. _[P1, P2]_
- **lib-130** — ATeam: manutenção governada assistida por LLM: Propõe framework de governança com templates, análise de dependências e portões de aprovação para evitar dívida e deriva arquitetural. Status: proposta e avaliada. Atua em: prevenção, pagamento, representação e documentação. Papel da IA: ambos. _[P5, P8]_
- **lib-163** — Caret: AI-IDE rastreável com laços de validação: Propõe e avalia ciclos de validação com compilação e testes, correção por LLM, contexto automático e rastreabilidade das contribuições da IA no IDE. Status: proposta e avaliada. Atua em: identificação, monitoramento, prevenção, representação e documentação. Papel da IA: ambos. _[P1, P5]_

_Só recomendam práticas (fora da RQ4):_ lib-012, lib-027, lib-035, lib-044, lib-085, lib-112, lib-125

_Não respondem à RQ4:_ lib-003, lib-024, lib-025, lib-032, lib-058, lib-101, lib-132

### RQ5. Avaliação: como essas práticas são avaliadas, com quais métodos empíricos e métricas?

**36 estudos.** Responde quem responde à RQ4: como a prática foi avaliada (`rq5_avaliacao`), com o método e as métricas.

Por forma de avaliação: experimento ou benchmark automatizado (19); mineração de repositórios (7); estudo de caso (3); uso em produção ou piloto industrial (2); survey ou métodos mistos (2); experimento com participantes (2); levantamento sem avaliação de efeito (1).

**G1 Qualidade e dívida no código dos PRs agênticos**

- **lib-013** — Qualidade de código de build gerado por agentes: Mineração de repositórios. Análise estática com Sniffer de arquivos de build antes/depois de PRs agênticos do AIDev, inspeção manual de amostras e análise da aceitação dos PRs. Métricas: número e severidade de build smells introduzidos/removidos, taxa de merge de PRs, tipos de refatoração.

**G3 Qualidade intrínseca do código gerado por LLM**

- **lib-108** — Código comentado defeituoso aumenta defeitos gerados: Experimento ou benchmark automatizado. Experimentos com dataset construído a partir de repositórios Python, inserindo CO code defeituoso, truncado ou marcado no contexto e escaneando o código gerado com CodeQL. Métricas: taxa de defeitos no código gerado, redução de defeitos com prompt, tipos de CWE.
- **lib-119** — Qualidade de código gerado por estratégia de prompting: Experimento ou benchmark automatizado. Geração de nove versões de módulos de uma aplicação de e-commerce com três estratégias, avaliadas por testes funcionais, SonarQube, CodeQL e ZAP. Métricas: testes funcionais aprovados, issues de confiabilidade/manutenibilidade/segurança (SonarQube), duplicação, alertas CodeQL, alertas ZAP, LOC.

**G4 Refatoração e remediação de dívida com LLM**

- **lib-021** — Refatoração de classes Python com GPT-4o: Experimento ou benchmark automatizado. Estudo empírico aplicando GPT-4o em 10 iterações sobre soluções canônicas do ClassEval, com execução de testes, análise estática e medição de legibilidade antes/depois. Métricas: taxa de aprovação nos testes, pass@k, avisos Pylint/Flake8, issues SonarCloud, complexidade ciclomática e cognitiva (Lizard), escore de legibilidade de Scalabrino.
- **lib-022** — Refatoração agêntica: estudo empírico de agentes: Mineração de repositórios. Mineração de PRs e commits de agentes do dataset AIDev, detecção de refatorações, classificação de propósitos e comparação de métricas de qualidade antes/depois com testes estatísticos. Métricas: tipos e níveis de refatoração, LOC de classe, WMC, contagem de smells de design e implementação, teste de Wilcoxon, delta de Cliff.
- **lib-031** — Código amigável para IA e CodeHealth: Experimento ou benchmark automatizado. Refatoração por LLMs de arquivos Python com testes como oráculo; compara taxas de quebra entre código saudável e não saudável (qui-quadrado, risco relativo) e o poder preditivo de CodeHealth, perplexidade e SLOC. Métricas: CodeHealth, taxa de quebra de testes, perplexidade, SLOC, risco relativo/diferença de risco, percentual de refatorações bem-sucedidas.
- **lib-037** — Refatoração de test smells com LLMs agênticos: Experimento ou benchmark automatizado. Avaliação pass@1 com validação manual por dois pesquisadores, análise de falhas e survey com desenvolvedores comparando código original e refatorado. Métricas: pass@1 de detecção, pass@1 de refatoração, tipos de falha, custo e tempo de execução, preferência dos desenvolvedores.
- **lib-043** — Qualidade e segurança em PRs agênticos de refatoração: Mineração de repositórios. Análise antes-depois por commit com PyQu (classificador ML de atributos de qualidade), Pylint e Bandit, testes estatísticos e inspeção manual para taxonomia de operações. Métricas: taxa de melhoria por atributo (PyQu), issues Pylint introduzidas/removidas, issues Bandit introduzidas/removidas, taxa de merge, delta de métricas de código (Cliff's delta).
- **lib-102** — PyCraft: LLMs e transformação por exemplo: Experimento ou benchmark automatizado. Avaliação da geração de variantes e testes por LLMs, ajuste de parâmetros, comparação com PyEvolve e submissão de patches a projetos open source. Métricas: F-measure na identificação de variantes corretas, precisão/recall, mutation score, número de transformações vs baseline, taxa de aceitação de patches.
- **lib-126** — ACE: remediação de dívida técnica com refatorações validadas: Uso em produção ou piloto industrial. Descrição de ferramenta com métricas de precisão/recall de trabalho anterior e feedback inicial de dogfooding e piloto alfa com usuários externos. Métricas: precisão de refatorações, recall, CodeHealth, feedback qualitativo de usuários.
- **lib-135** — Refatoração com LLMs guiada por Fowler: Experimento ou benchmark automatizado. Avaliação em cenários de benchmark (catálogo de Fowler, validação manual) e cenários reais Java (compilação e execução de testes), com cinco execuções e Mann-Whitney U. Métricas: taxa de sucesso, compilação, novas falhas/erros de teste, CodeBLEU, LOC, complexidade ciclomática.
- **lib-181** — Copilot Chat corrigindo smells em código do Copilot: Experimento ou benchmark automatizado. Mineração de arquivos Python gerados pelo Copilot no GitHub, detecção com Pysmell e verificação manual, seguida de correção com três prompts e reavaliação com Pysmell. Métricas: ocorrência e tipos de code smells, taxa de correção (fixing rate) por prompt e por smell.

**G5 Detecção e revisão de qualidade com LLM**

- **lib-005** — RADAR: revisão automatizada de baixo risco na Meta: Uso em produção ou piloto industrial. Telemetria de produção, comparações observacionais antes-depois de mudanças de política e análise de diferenças-em-diferenças. Métricas: taxa de aprovação automática, taxa de reversão (revert), taxa de incidentes de produção, tempo mediano até fechamento, tempo de revisão (wall time), vazão de diffs/dia.
- **lib-009** — SWR-Bench: benchmark de revisão automatizada com LLM: Experimento ou benchmark automatizado. Construção de benchmark com PRs verificados manualmente e avaliação sistemática de técnicas de revisão automatizada combinadas a vários LLMs, com juiz LLM validado contra humanos. Métricas: precisão, recall, F1, média de falsos positivos por PR, kappa de Cohen (concordância juiz-humano), BLEU.
- **lib-061** — Prevendo métodos desnecessários gerados por agentes: Experimento ou benchmark automatizado. Mineração de PRs Python do AIDev rastreando métodos (AST + detecção de refatorações com ActRef), comparação de 23 métricas e classificação com Random Forest em validação cruzada de 10 partições. Métricas: proporção de métodos removidos, 23 métricas de tamanho/tipo/conteúdo (complexidade ciclomática, Halstead), Mann-Whitney U, Cliff's delta, AUC, acurácia, precisão.
- **lib-075** — Sistema de avaliação de qualidade com Copilot: Experimento ou benchmark automatizado. Avaliação do sistema proposto em conjunto de projetos open source, com comparação a baseline e testes de desempenho. Métricas: acurácia, recall, F1, tempo de processamento, taxa de adoção de sugestões, taxa de problemas confirmados.
- **lib-113** — Llm4sa: inspeção de alertas estáticos com LLM: Experimento ou benchmark automatizado. Avaliação em benchmark Juliet e 11 projetos C/C++ reais com alertas de Cppcheck, CSA e Infer, comparando com o estado da arte e analisando custo. Métricas: precisão, recall, acurácia, taxa de falsos positivos, tempo por alerta, custo por alerta.
- **lib-121** — Detecção de code smells com IA no ensino: Experimento com participantes. Sessão prática com exercícios de detecção manual e assistida por IA, com questionários pré e pós-experimento e discussão. Métricas: percepção de eficácia da IA, confiança na detecção manual, confiança na IA, frequência de inconsistências percebidas.
- **lib-142** — ICL vs. fine-tuning para detectar code smells: Experimento ou benchmark automatizado. Experimentos com 0/1/3/5-shot e fine-tuning com ajuste de hiperparâmetros, testes de hipótese e validação cruzada entre datasets. Métricas: F1, tempo de treinamento, número de amostras de treino, generalização entre datasets.

**G6 Testes com IA**

- **lib-148** — Estudantes usando IA generativa para testes unitários: Experimento com participantes. Estudo observacional com gravação de tarefas, think-aloud e entrevistas pós-tarefa, complementado por métricas de testes e testes de Mann-Whitney. Métricas: cobertura de linhas, mutation score (PIT), test smells (TSDetect), tempo para escrever asserções, estratégias e estilos de prompt (qualitativo).
- **lib-180** — Geração de testes com LLM para cobertura: Experimento ou benchmark automatizado. Comparação de LLMs e técnicas de prompting na geração de testes e avaliação iterativa do framework com medição de cobertura via GCOV. Métricas: cobertura de linhas, número de casos de teste gerados, testes sintaticamente corretos/incorretos.

**G7 PRs agênticos: revisão e supervisão humana**

- **lib-033** — Revisão e governança de PRs assistidos por IA: Mineração de repositórios. Mineração do AIDev ampliado com PRs humanos e posse de código (git blame), filtragem por palavras-chave e anotação manual de artefatos de governança e comparação de métricas de revisão. Métricas: taxa de merge, nº de comentários e revisões, feedback automatizado, tempo até fechamento, PRs sem revisão, Cohen's kappa.
- **lib-036** — Uso de agentes por desenvolvedores core e periféricos: Mineração de repositórios. Análise quantitativa e qualitativa (codificação temática com amostras estratificadas e Kappa) de PRs agênticos, comentários de revisão, commits de modificação e resultados de CI. Métricas: distribuição de tipos de tarefa, intensidade de revisão (comentários), tipos de issues de revisão, taxa de PRs modificados, tipos de modificação, sucesso/falha/ausência de checks de CI.
- **lib-038** — Autodeclaração de código gerado por IA: Survey ou métodos mistos. A prática foi caracterizada por mineração de 613 comentários de autodeclaração no GitHub (análise temática) e por survey com 111 praticantes sobre frequência e motivos; não se mede o efeito da prática sobre a qualidade. Métricas: percentual de cada tipo de comentário de autodeclaração, escopo (trecho vs. arquivo) e LOC dos arquivos, distribuição por repositório e tendência temporal, sentimento positivo/negativo, frequência de autodeclaração relatada, percentual de cada motivo para declarar ou não.
- **lib-063** — Uso de codificação agêntica em PRs do GitHub: Mineração de repositórios. Comparação de PRs agênticos e humanos com classificação manual de propósito, razões de rejeição e tipos de revisão, e testes estatísticos sobre esforço de revisão. Métricas: taxa de aceitação, proporção mergeada sem revisão, commits, linhas e arquivos de revisão, categorias de revisão.

**G8 Governança, processo e arquitetura para desenvolvimento com IA**

- **lib-011** — Configuração de IA versionada e custo de qualidade: Mineração de repositórios. Estudo 1 caracteriza a adoção de artefatos de configuração em repositórios corporativos; o Estudo 2 reanalisa um painel de adoção de agentes com diferenças-em-diferenças escalonado, estratificado por nível RAMP, e valida o classificador com anotação humana. Métricas: complexidade cognitiva (SonarQube), avisos de análise estática, densidade de linhas duplicadas, densidade de comentários, commits, linhas de código.
- **lib-029** — Documentos arquiteturais e planos na geração de código: Estudo de caso. Estudo de caso com três experimentos (plano + arquitetura, só arquitetura, só requisitos) na geração de um agente ReAct, avaliando conformidade arquitetural, correção funcional e métricas de modularidade. Métricas: conformidade com diagramas, correção funcional do caso de uso principal, arquivos, LOC, M-Score, Propagation Cost.
- **lib-030** — Falhas e mitigações do uso de IA em sistemas (Reddit e GitHub): Levantamento sem avaliação de efeito. As mitigações foram quantificadas pela frequência com que aparecem nas ações de desenvolvedores extraídas por LLM como juiz das discussões, cruzadas com as classes de falha; não há medição do efeito das práticas. Métricas: percentual de registros que mencionam cada mitigação, percentual de registros por classe de falha, percentual de sucesso vs. falha por tarefa e domínio, qui-quadrado e V de Cramér.
- **lib-040** — Command coding: metodologia para agentes de código: Estudo de caso. Estudo de caso exploratório do desenvolvimento da biblioteca all2md, com métricas de qualidade estática e estimativa de esforço triangulada (COCOMO II e Pontos de Função). Métricas: cobertura de testes, cobertura de tipos, violações de lint, alertas de segurança (Bandit/Semgrep/CodeQL), complexidade ciclomática, índice de manutenibilidade.
- **lib-070** — Especificações na geração de código: de vibe a spec: Experimento ou benchmark automatizado. Experimento com três LLMs em cinco projetos de porte médio, variando três formas e quatro granularidades de especificação, com métricas automáticas, correção manual medida pela Usability e questionários com 9 a 15 avaliadores (ICC entre 0,872 e 0,929). Métricas: Accuracy (testes aprovados), BLEU-4, CodeBLEU, uso de tokens, Usability (linhas aceitas e modificadas ponderadas), Specification Supportiveness.
- **lib-072** — Fluxo spec-driven para DDD assistido por IA: Estudo de caso. Análise de artefatos (commits, especificações, conversas com IA) de quatro projetos experimentais e estudo de caso de um sistema legado. Métricas: nº de especificações, razão commits docs/feat, % commits não padronizados, turnos por conversa, correlação specs-arquitetura.
- **lib-086** — ARC: compilação agêntica de requisitos orientada a testes: Experimento ou benchmark automatizado. Comparação com quatro baselines em dois benchmarks com 3 execuções, estudo de ablação, análise de overhead e estudo com usuários. Métricas: taxa de aprovação em testes (GUI), sucesso de compilação, consumo de tokens, tempo de desenvolvimento.
- **lib-120** — Geração de código por IA em fluxos ágeis: Survey ou métodos mistos. Métodos mistos: survey com desenvolvedores, análise estática (SonarQube/CodeQL) de repositórios IA vs humanos e entrevistas com líderes ágeis, com validação psicométrica da escala de confiança. Métricas: densidade de issues por KLOC, distribuição de code smells/bugs/vulnerabilidades, profundidade de aninhamento, densidade de comentários, consistência de identificadores, escalas Likert de percepção e confiança.
- **lib-127** — Governança design-first para agentes de IA: Experimento ou benchmark automatizado. Avaliação preliminar comparando condições governada e não governada em bootstrap de projeto e extensão de funcionalidade com três LLMs. Métricas: violações arquiteturais, índice de manutenibilidade (es6-plato), complexidade ciclomática máxima, linhas extras (bloat), cobertura de entidades.
- **lib-130** — ATeam: manutenção governada assistida por LLM: Experimento ou benchmark automatizado. Avaliação experimental em 24 tarefas de manutenção sobre um sistema de microsserviços, três LLMs e três execuções cada, comparada a baselines AutoGPT e irrestrito, com testes de Welch e d de Cohen. Métricas: escore ponderado, escore por rubrica (LLM juiz), taxa de aprovação, teste t de Welch, d de Cohen.
- **lib-163** — Caret: AI-IDE rastreável com laços de validação: Experimento ou benchmark automatizado. Estudo de ablação no JavaBench (4 projetos, 43 classes, 151 métodos) com 5 LLMs, 2 estratégias de completar classes e 4 configurações (base, contexto, loops, completa), 5 execuções cada, com testes de Wilcoxon e A12; extensibilidade avaliada por complexidade de 21 tarefas e estudo com 14 usuários (SUS). Métricas: taxa de completude, taxa de compilação, taxa de aprovação nos testes JUnit, melhoria percentual sobre a base, LOC e elementos de especificação das tarefas, SUS.

_Não respondem à RQ5:_ lib-003, lib-012, lib-024, lib-025, lib-027, lib-032, lib-035, lib-044, lib-058, lib-085, lib-101, lib-112, lib-125, lib-132

## 7. Primeiras leituras (para discutir com o orientador)

- **RQ1:** a geração de código concentra a origem da dívida (26 de 30); testes (5), manutenção (6) e arquitetura (4) vêm bem atrás; build, refatoração e requisitos têm 1 estudo cada.
- **RQ2:** a dívida é identificada quase sempre por proxy (40 de 46); só 2 estudos a medem explicitamente (SATD) e 4 combinam enquadramento de DT com proxies. Isso responde à segunda metade da RQ2 e é um achado em si.
- **RQ4:** 36 estudos com prática; atividades de GDT mais cobertas: prevenção (21), identificação (18), pagamento (16); menos cobertas: medição (3), priorização (4), comunicação (3). Monitoramento, medição, priorização e comunicação são lacunas.
- **RQ4 × status:** além dos 36, 13 estudos só recomendam práticas a partir dos próprios achados; servem de discussão, não de evidência.
- **RQ5:** predominam experimentos e benchmarks automatizados (19 de 36); avaliação com pessoas (2) e em produção (2) é rara.
- 10 estudos usam o dataset AIDev (lib-003, lib-013, lib-022, lib-027, lib-032, lib-033, lib-043, lib-058, lib-061, lib-101): a evidência sobre origem está concentrada em PRs de agentes em projetos open source.

## 8. Pontos de atenção

Casos limítrofes da classificação, para a conferência do passo 7.

| ID | Observação |
|---|---|
| lib-031 | IA não marcada como origem: a dívida aumenta a falha da IA, e não o contrário. |
| lib-033 | RQ4 por observar diretrizes em uso; RQ5 sem avaliação de efeito. |
| lib-061 | Modelo preditivo (não IA generativa) como prática sobre dívida de IA. |
| lib-075 | LLM avalia código que não foi gerado por IA. |
| lib-086 | Alega manutenibilidade via rastreabilidade, mas não mede. |
| lib-102 | Não enquadra o trabalho em dívida técnica. |
| lib-113 | LLM faz triagem de alertas; não gera código. |
| lib-120 | Números de densidade de issues coincidem com os de Sabra et al. (citado); possível mistura com literatura. |
| lib-130 | Na conferência do passo 7, RQ1 e RQ2 ficaram vazias (dívida só no enquadramento, sem medida); responde à RQ4 e à RQ5. |
| lib-132 | RQ1 marcada com resultado nulo: investiga a associação e não acha efeito. |
| lib-142 | LLM detecta smells em código não gerado por IA; números de tempo divergem entre resumo e conclusão. |
| lib-148 | Geração de testes como prevenção; poderia ser pagamento de dívida de testes. |
| lib-180 | Testes/cobertura sem discussão de dívida; avaliação fraca. Geração de testes registrada como pagamento e prevenção na conferência do passo 7. |

## 9. Validação da taxonomia

Item 4 do passo 8, revisto pela pessoa em 16/12/2026. As checagens são recalculadas a cada execução do script. Decisões da validação: o papel da IA (dimensão transversal) passou a ser derivado dos campos conferidos (RQ1 preenchida = origem; IA como ferramenta da prática = mitigação; os dois = ambos); os valores "outro" foram resolvidos (lib-005 e lib-033 sem termo, removidos; lib-043 ganhou o atributo usabilidade; lib-148 passou a experimento controlado); lib-033 passou a mineração de repositórios na RQ5; as práticas descritas de lib-036, lib-043 e lib-148 vieram da ficha do juiz A.

| Checagem | Resultado |
|---|---|
| Todo estudo tem grupo, família, tipo de estudo, tipo de IA e papel da IA | ok |
| Todo estudo responde a pelo menos uma RQ | ok |
| Nenhum valor "outro" nas dimensões fechadas | ok |
| Valores dentro das listas fechadas | ok |
| Prática (status) ⇔ categoria P ⇔ atividades de GDT ⇔ papel da IA na prática | ok |
| Toda prática tem a lista de práticas descritas | ok |
| Forma de avaliação (RQ5) só e sempre quando a prática conta para a RQ4 | ok |
| Todo estudo com campos v2 conferidos no passo 7 | ok |
| Nenhum grupo nem categoria de prática vazio | ok |

Valores das listas fechadas sem nenhum estudo na base final. Ficam nas dimensões, porque mostram lacunas da literatura e não erros da classificação:

- Tipo de estudo: proposta sem avaliação
- RQ1 atividade de origem: revisão de código, análise estática, requisitos, processo e governança
