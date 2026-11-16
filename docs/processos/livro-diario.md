# Livro diário do projeto

**Projeto:** green4T — documentação técnica das manutenções em data centers (proposta de consultoria em SIG)
**Disciplina:** PCS3869 — Sistemas de Informação para Engenharia (2026)
**Grupo:** Gustavo Hess · Igor Pontes Tresolavy · Mariana Dutra · Vinicius Viana
**Marcos do cronograma:** 01/12/2026, apresentações do projeto final; 08/12/2026, conclusão com apresentação final. O projeto vale 30% da média: texto com peso 0,2 e apresentação com peso 0,1.
**Versão:** v2, de 15/11/2026, reestruturação da [v1 de 08/11/2026](old/livro-diario.md)

> Este diário é em grande parte uma **reconstrução** feita a partir dos materiais versionados e do histórico do repositório, não um registro escrito no dia de cada atividade. Datas ausentes não foram inventadas; estados e atribuições históricos precisam de confirmação dos integrantes. A v2 foi reorganizada com apoio de IA (ver [D11](#d11)) e aguarda revisão humana.

## Como ler este diário

- **Data do fato × registro no repositório.** Cada entrada separa *quando a atividade aconteceu segundo a fonte* de *quando o material entrou no GitHub*. Os commits se concentram em 27/10 e 08/11/2026; a data de um commit indica quando o arquivo foi versionado, **não** quando o trabalho foi feito, nem que o grupo trabalhou em cadência regular.
- **Intervalos.** Quando a fonte não traz o dia, o diário indica apenas o intervalo que as evidências sustentam (por exemplo, "entre 01/11 e 08/11").
- **Cronograma da disciplina.** As datas das aulas vêm do cronograma oficial de PCS3869-2026 (`Cronograma.pdf`, não versionado). Ele foi usado para datar a Aula 9 e confirmar a entrega.
- **Natureza da informação** segue as convenções de [evidências e hipóteses](evidencia-e-hipoteses.md): *relato* (atribuído a ex-colaborador/funcionário), *registro do grupo* (planejamento, apresentações, documentos), *proposta* e *hipótese*. Os códigos E/H/Q/P citados remetem àquele documento.
- **Uso de IA** é sinalizado em cada entrada e consolidado em [Registro de uso de IA](#uso-ia).
- **Privacidade.** Informantes externos aparecem apenas como "ex-colaborador" ou "funcionário"; não registrar nomes, contatos, clientes ou dados operacionais.
- **Formato.** O diário é mantido em Markdown no próprio repositório, conforme pedido na orientação da entrega ("Livro diário do grupo (GitHub)"). Assim o histórico de commits complementa cada entrada com data e autoria verificáveis.

## Linha do tempo

```mermaid
timeline
    title Projeto green4T - datas conforme as fontes
    20/10/2026 : Relatos de ex-colaboradores : Pré-projeto (versão revisada)
    27/10/2026 : Repositório criado : Processo preliminar do grupo no README : Apresentação preliminar (Aula 9)
    01/11 a 08/11 (dia não indicado) : Apresentação Proposta de Consultoria SIG
    03/11/2026 : Revisão documental assistida por Codex
    04/11/2026 : Conversa com funcionário sobre a planilha
    08/11/2026 : AS-IS, TO-BE e diagramas versionados
    15/11/2026 : Livro diário v2
    01/12/2026 : Apresentações do projeto final
    08/12/2026 : Conclusão e apresentação final
```

| ID | Data do fato | Registro no repositório | Atividade | Status |
|---|---|---|---|---|
| [D01](#d01) | 20/10/2026 | 08/11/2026 (`ef9dbc2`) | Relatos de ex-colaboradores sobre o registro das manutenções | Relato histórico |
| [D02](#d02) | 20/10/2026 (versão do documento) | 08/11/2026 (`ef9dbc2`) | Pré-projeto revisado e orientações da entrega | Registro do grupo |
| [D03](#d03) | 27/10/2026 (pelo cronograma) | 08/11/2026 (`ef9dbc2`) | Apresentação preliminar (Aula 9) | Registro do grupo |
| [D04](#d04) | 27/10/2026 | 27/10/2026 (`787f488`, `866dbe7`) | Criação do repositório e processo preliminar do grupo | Registro do grupo |
| [D05](#d05) | Entre 01/11 e 08/11/2026 | 08/11/2026 (`ef9dbc2`) | Apresentação "Proposta de Consultoria SIG" | Registro do grupo; dia a confirmar |
| [D06](#d06) | 03/11/2026 | 08/11/2026 (`ef9dbc2`) | Revisão documental assistida por Codex | Assistido por IA; revisão humana pendente |
| [D07](#d07) | 04/11/2026 | 08/11/2026 (`ef9dbc2`) | Conversa com funcionário: planilha com várias abas | Relato; validação AS-IS concluída pelo grupo |
| [D08](#d08) | Até 08/11/2026 | 08/11/2026 11:09 (`ef9dbc2`) | Versionamento da análise AS-IS e documentos de apoio | Registro do grupo |
| [D09](#d09) | Até 08/11/2026 | 08/11/2026 12:12 (`c9c9412`) | Análise TO-BE e comparação AS-IS × TO-BE | Proposta |
| [D10](#d10) | Até 08/11/2026 | 08/11/2026 13:12 (`645a570`) | Diagramas TO-BE e remoção das prévias SVG | Proposta |
| [D11](#d11) | 15/11/2026 | 15/11/2026 (`700b91e`) | Revisão do repositório e livro diário v2 | Assistido por IA; revisão humana pendente |

## Entradas

<a id="d01"></a>
### D01 — 20/10/2026 — Relatos de ex-colaboradores sobre o registro das manutenções

- **Data do fato:** 20/10/2026, mensagens entre 09:40 e 11:21, conforme a transcrição.
- **Registro no repositório:** 08/11/2026, com `references/Green4t.docx` (commit `ef9dbc2`).
- **Participantes:** ex-colaborador (informante); Igor Pontes Tresolavy aparece na transcrição fazendo uma pergunta de acompanhamento. O pré-projeto menciona relatos de dois ex-colaboradores.
- **O que foi registrado:** quando o informante trabalhava na empresa, o registro era feito em planilhas Excel; depois era preciso transformá-las em PDF para enviar aos clientes; as planilhas ficavam pesadas e travavam ("o PC não ajudava muito"). O informante descreve os registros divididos por áreas: elétrica (tensão, corrente e potência de painéis; painéis, disjuntores e cabeamento; geradores e teste manual), automação (sensores de temperatura, umidade e vazamento; sistema de incêndio; monitoramento remoto), climatização (máquinas de ar-condicionado, testes e limpeza) e edificação (estrutura e teste de estanqueidade da sala). Sugere "um app para gerar relatórios, com opção de anexar fotos".
- **Evidências:** E01, E02, E03, E05, E07, E13.
- **Uso de IA:** não houve.
- **Status e ressalvas:** relato histórico ("pelo menos quando eu trabalhava lá"), não procedimento vigente. A falha do aplicativo online e a informação de que a empresa ainda avaliava alternativas **não** aparecem neste trecho de conversa; vêm da síntese do pré-projeto ([D02](#d02), E04/E08).
- **Próximo passo registrado:** validar o problema com contato interno (ver [D03](#d03)).

<a id="d02"></a>
### D02 — 20/10/2026 — Pré-projeto revisado e orientações da entrega

- **Data do fato:** 20/10/2026, data da "Versão revisada" no cabeçalho; referências web com acesso em 20/10/2026. Pelo cronograma, é o dia da aula "Aplicações II: Apresentações Grupos".
- **Registro no repositório:** 08/11/2026, `references/Green4t.docx` (commit `ef9dbc2`).
- **Participantes:** autoria não indicada no documento.
- **O que foi feito:** pré-projeto "green4T | Otimização da documentação técnica das manutenções em data centers", com: síntese executiva; contexto da empresa e sistemas citados (PGI, COR, Salesforce; menções informais a "SAP", Grafana e ferramenta não identificada); tabela de evidências relatadas; delimitação do subsistema; modelo de Laudon & Laudon aplicado; proposta funcional FSM offline-first com formulários por especialidade e recursos prioritários; requisitos não funcionais e testes de aceitação; indicadores de sucesso; pergunta de pesquisa e objetivos; plano de levantamento; limitações; referências. O documento abre com uma síntese contextual sem data (tipos de manutenção, campos de RAT/OS e papel de um FSM).
- **Decisões registradas:**
  - Propor um módulo especializado de Field Service Management (FSM), offline-first, com formulários leves, registro fotográfico e geração automática de relatórios.
  - Concentrar o estudo em manutenções **preventivas e corretivas** (P07).
  - Deixar fora do escopo inicial: substituir Salesforce/PGI, monitorar toda a infraestrutura em tempo real, controlar máquinas ou implantar um novo DCIM.
  - Não afirmar como fatos esquecimento de medições, duplicidade ou descumprimento de SLA; a questão central é tempo, desempenho, conectividade e esforço na produção dos relatórios.
- **Orientações da entrega:** anotações ao final do documento registram: "Entrega: 1/dezembro"; proposta de consultoria (7 páginas); livro diário do grupo no GitHub (ex.: prompts, apresentações, fontes consultadas), que "registra o que vai sendo feito com documentos associados" e cuja granularidade o grupo escolhe; "Processo utilizado / Atores / Papéis (3 páginas…" (texto interrompido no próprio documento).
- **Evidências:** E04, E08, E14, E15, P07.
- **Uso de IA:** não indicado no documento.
- **Status e ressalvas:** conteúdo analítico do grupo; os campos de RAT/OS são candidatos para elicitação, não formulário confirmado (E14). A anotação não traz o ano da entrega, mas o cronograma confirma 01/12/2026 ("Apresentações: Projeto Final").
- **Próximo passo registrado:** plano de levantamento com colaborador atual: planilhas e formulários em uso, dimensionamento de um relatório, dispositivos e conectividade, onde ficam os dados, quem revisa/aprova e piloto com dados fictícios.

<a id="d03"></a>
### D03 — 27/10/2026 — Apresentação preliminar do projeto (Aula 9)

- **Data do fato:** 27/10/2026, inferida pelo cronograma. O arquivo não tem data. Contando as aulas a partir de 01/09, incluindo a Prova I, a 9ª aula é 27/10, "Aplicações III: Apresentações Grupos". Isso é coerente com as notas do slide 3, que citam o relato de 20/10, e com a criação do repositório na mesma manhã ([D04](#d04)). Confirmar com o grupo.
- **Registro no repositório:** 08/11/2026, `references/Aula 9 - Apresentação preliminar do projeto.pptx` (commit `ef9dbc2`).
- **Participantes:** os quatro integrantes constam na capa.
- **O que foi apresentado:** "Green4T: do preenchimento técnico à informação confiável". Contexto e escala da empresa (números autodeclarados, slide 2); dor operacional nas quatro áreas e efeitos gerenciais levantados como hipótese (retrabalho na revisão, pouca rastreabilidade, atraso do relatório); proposta de FSM móvel (slide 3); organização e planejamento (slide 4); fontes e uso de LLM (slides 5–7).
- **Andamento registrado (slide 4):** (1) pesquisa do problema e definição do escopo, **feito**; (2) discussão e levantamento de possíveis soluções, **em processo**; (3) definição e detalhamento da solução e diagrama, **a fazer**; (4) documentação, **a fazer**.
- **Divisão de trabalho (slide 4):** ver [Evolução dos papéis](#papeis).
- **Pergunta de pesquisa (notas do slide 3):** como um subsistema FSM centrado no preenchimento técnico pode melhorar coordenação, confiabilidade das informações e acompanhamento dos serviços, apoiando a continuidade dos data centers. O projeto não substitui PGI, DCIM nem monitoramento.
- **Evidências:** E09, E10, E11, E12, H07, H08.
- **Uso de IA:** LLM para coleta de dados sobre a empresa, pesquisa de mercado e formatação dos slides; prompt de exemplo no slide 7 (ver [Registro de uso de IA](#uso-ia)).
- **Status e ressalvas:** o próprio slide 3 diz que as hipóteses seriam validadas em entrevista antes de definir a solução. Os números de escala são autodeclarados e não foram verificados em fontes primárias (E10).
- **Próximo passo registrado:** entrevista com contato interno para validar o problema. Pauta indicada nas notas: sistema usado no preenchimento, validações, retrabalho, uso offline e métricas.

<a id="d04"></a>
### D04 — 27/10/2026 — Criação do repositório e processo preliminar do grupo

- **Data do fato:** 27/10/2026.
- **Registro no repositório:** `787f488` (08:41, "initial commit") e `866dbe7` (08:59, "docs: add initial process definition"), ambos de Vinicius Viana.
- **O que foi feito:** criação do repositório `PCS3869-projeto` e inclusão no `README.md` do diagrama Mermaid "Processo preliminar". O diagrama modela a condução da consultoria pelo grupo, com uma raia por integrante e uma raia da equipe completa: definição do problema → contexto da empresa → coleta de relatos e AS-IS → decisão "problema suficientemente validado?" → diagnóstico → pesquisa de soluções e requisitos do FSM → TO-BE → Laudon & Laudon → proposta FSM offline-first → documentação, auditoria e decisão "projeto atende aos requisitos?" → apresentação e entrega.
- **Decisões registradas:** usar o GitHub como base do projeto e explicitar papéis por raia (ver [Evolução dos papéis](#papeis)).
- **Contexto:** pelo cronograma, é o dia da apresentação preliminar ([D03](#d03)); os commits são da manhã.
- **Uso de IA:** não indicado.
- **Status e ressalvas:** o processo é plano de trabalho, não registro de execução. Os índices citam um BPMN da "Consultoria do grupo" (`diagramas/consultoria-grupo.bpmn`/`.mmd`) que não está versionado (ver [Pendências](#pendencias)).

<a id="d05"></a>
### D05 — Entre 01/11 e 08/11/2026 — Apresentação "Proposta de Consultoria SIG"

- **Data do fato:** o slide 1 indica "Novembro de 2026" sem dia; a entrada no repositório limita o intervalo a 08/11. Os metadados do arquivo trazem a data 03/11/2026 e a autoria "Equipe PCS3869", indício que não confirma a data da apresentação. O cronograma não prevê apresentação de grupos em novembro (03/11 é a aula "Aspectos Gerenciais I"), então não se sabe se o material foi apresentado em aula.
- **Registro no repositório:** 08/11/2026, `references/green4T_Proposta_Consultoria_SIG.pptx` (commit `ef9dbc2`).
- **Participantes:** os quatro integrantes constam na capa.
- **O que foi apresentado:** "Atualizações: retomada do problema e definição preliminar do fluxo". Diagnóstico com as quatro áreas e três dores relatadas: planilhas pesadas, conversão em PDF e falta de internet no subsolo, que levou ao abandono da tentativa de app online (slide 2). Enquadramento da consultoria (slide 3). Fluxo preliminar em cinco passos: preparo → preencher offline → persistir localmente → sincronizar → gerar relatório (slide 4). Papéis do grupo (slide 5). Fontes e uso de LLM (slides 6–7).
- **Decisões registradas:**
  - O objetivo da entrega é **recomendar uma melhoria organizacional e de SI**, não desenvolver o software.
  - Recorte do SI: CRM operacional → aplicação especializada FSM → módulo de preenchimento técnico offline e emissão automatizada de relatórios.
  - Funcionamento desconectado e desempenho passam a ser **critérios de aceitação**, não apenas funcionalidades desejadas.
- **Evidências:** E04, E09, E11.
- **Uso de IA:** mesmo registro de LLM e prompt de exemplo da Aula 9 (slide 7).
- **Status e ressalvas:** o slide 2 pede confirmar a situação atual e os impactos quantitativos antes de apresentar o diagnóstico como definitivo. O andamento "1 feita; 2 em processo" aparece apenas nas notas do slide 6, idênticas às da Aula 9; não deve ser lido como andamento de novembro.

<a id="d06"></a>
### D06 — 03/11/2026 — Revisão documental assistida por Codex

- **Data do fato:** 03/11/2026, conforme a v1 deste diário.
- **Registro no repositório:** os documentos resultantes entram em 08/11/2026 (commit `ef9dbc2`).
- **O que foi feito:** revisão dos materiais de referência; atualização da classificação de evidências, das tarefas por especialidade, dos critérios de aceitação e da rastreabilidade.
- **Uso de IA:** Codex, em sessão de apoio documental.
- **Status e ressalvas:** atualização assistida, não trabalho realizado exclusivamente pelos integrantes. Revisão humana pendente.

<a id="d07"></a>
### D07 — 04/11/2026 — Conversa com funcionário da Green4T sobre a planilha

- **Data do fato:** 04/11/2026; informado ao repositório por integrante em 08/11/2026.
- **Registro no repositório:** 08/11/2026 (commit `ef9dbc2`), incorporado como E16.
- **Participantes:** funcionário da Green4T e integrante do grupo (não identificado na fonte).
- **O que foi registrado:** em nível geral, a planilha de manutenção contém **várias abas** com informações dos campos analisados, incluindo especialidades como elétrica e climatização.
- **Decisão registrada:** o grupo deu como **concluída a etapa de validação da análise AS-IS**.
- **Evidências:** E16.
- **Uso de IA:** não houve.
- **Status e ressalvas:** a conversa não detalhou nomes/quantidade de abas, campos, obrigatoriedade, sequência ou validações; não inferir uma aba exclusiva por especialidade. A conclusão da etapa não transforma o relato em procedimento oficial confirmado pela empresa. As perguntas Q01–Q04 continuam sem resposta documentada.

<a id="d08"></a>
### D08 — 08/11/2026 — Versionamento da análise AS-IS e documentos de apoio

- **Data do fato:** elaboração não datada, concluída até 08/11/2026; parte do conteúdo vem da sessão de [D06](#d06).
- **Registro no repositório:** `ef9dbc2` (08/11/2026 11:09, "docs(reviewed): add AS-IS representation"), de Vinicius Viana, com 16 arquivos.
- **O que entrou:**
  - Análise: [evidências, hipóteses e limites](evidencia-e-hipoteses.md) (E01–E16, H01–H09, Q01–Q04, P01–P07, rastreabilidade metodológica LINFO2382); [catálogo de tarefas](catalogo-tarefas.md) (A01–A09); [atores e papéis](atores-papeis.md) (RACI); [análise AS-IS](as-is-analise.md); [padrões de workflow](padroes-workflow.md); [validação e auditoria](validacao-e-auditoria.md); v1 deste diário.
  - Diagramas: AS-IS em BPMN 2.0 com BPMN DI, Mermaid auxiliar e prévia SVG.
  - Referências: os três materiais de `references/` e o [índice de referências](../../references/README.md).
  - Índices: `README.md` e `docs/processos/README.md`.
- **Decisões registradas:**
  - Distinguir sistematicamente relato, fato público, hipótese e proposta, e nomear o processo atual como **"AS-IS relatado"**.
  - BPMN 2.0 em XML é a fonte formal; Mermaid é auxiliar.
  - Não criar protótipo funcional nem simulação formal, e não fazer análise de redes de Petri, porque o escopo é consultoria e recomendação BPMN.
  - Não desenhar integrações corporativas atuais nem tratar revisão e aceite como fato.
- **Uso de IA:** os documentos registram uso de "agente de IA" (catálogo, padrões) e citam um "prompt mestre". A v1 do diário atribui à sessão de 03/11 a atualização assistida.
- **Status e ressalvas:** o prefixo `docs(reviewed)` sugere revisão antes do commit, sem registro de quem revisou. A revisão interna está em [validação e auditoria](validacao-e-auditoria.md); a auditoria independente e a abertura dos BPMNs em ferramenta BPMN seguem pendentes.

<a id="d09"></a>
### D09 — 08/11/2026 — Análise TO-BE e comparação AS-IS × TO-BE

- **Registro no repositório:** `c9c9412` (08/11/2026 12:12, "docs(reviewed): add TO-BE analysis"), de Vinicius Viana.
- **O que entrou:** [análise TO-BE](to-be-analise.md) (fluxo offline-first em sete passos, exceções e controles, critérios de aceitação, indicadores candidatos) e [comparação AS-IS × TO-BE](comparacao-as-is-to-be.md) por etapa, com mudança organizacional, requisito tecnológico e indicador. O BPMN AS-IS foi regravado; a diferença é de serialização do XML.
- **Decisões registradas:** sincronização só remove itens da fila após recibo; reenvio idempotente; conflito com resolução explícita; PDF gerado dos dados sincronizados; revisão e envio como governança proposta.
- **Uso de IA:** os critérios de aceitação foram sugeridos por agente de IA e mantidos como insumo da proposta (nota no próprio documento).
- **Status e ressalvas:** TO-BE é recomendação acadêmica, não implantada. Metas só depois de medir a linha de base.

<a id="d10"></a>
### D10 — 08/11/2026 — Diagramas TO-BE e remoção das prévias SVG

- **Registro no repositório:** `645a570` (08/11/2026 13:12, "docs(reviewed): add TO-BE diagrams"), de Vinicius Viana.
- **O que entrou:** BPMN TO-BE com cinco raias (Coordenação, Técnico de campo, Aplicativo FSM proposto, Revisão/gestão proposta, Cliente) e Mermaid TO-BE. Foram removidos o SVG do AS-IS e a coluna SVG do índice de diagramas.
- **Decisão registrada:** os diagramas ficam em BPMN (formal) e Mermaid (auxiliar), sem prévias SVG. O motivo não foi registrado.
- **Status e ressalvas:** falta conferir a abertura visual no Camunda Modeler/BPMN.io.

<a id="d11"></a>
### D11 — 15/11/2026 — Revisão do repositório e livro diário v2

- **Data do fato:** 15/11/2026.
- **Registro no repositório:** `700b91e` (15/11/2026), de Gustavo Hess.
- **Participantes:** Gustavo Hess, com apoio de IA.
- **O que foi feito:** leitura de todos os documentos, dos três materiais de referência e do histórico de commits; reestruturação deste diário com separação entre data do fato e registro no repositório, entradas detalhadas, evolução dos papéis, registro de uso de IA, fontes consultadas e pendências encontradas.
- **Correções em relação à v1:** (a) a v1 listava a Aula 9 tanto como "data não indicada" quanto como "Novembro/2026"; pelo cronograma da disciplina, ela é de 27/10/2026; (b) a intenção de manter o diário no GitHub está nas anotações finais do `Green4t.docx`, não nas apresentações; (c) o cronograma confirma a entrega em 01/12/2026, o nome da disciplina (Sistemas de Informação para Engenharia) e a edição do Laudon & Laudon adotada (17ª, 2022).
- **Arquivamento:** a v1 foi preservada sem alterações em [old/livro-diario.md](old/livro-diario.md).
- **Uso de IA:** Claude (Anthropic), via Claude Code.
- **Status e ressalvas:** revisão humana pendente; os integrantes devem confirmar datas, participantes e estados.

<a id="papeis"></a>
## Evolução dos papéis do grupo

| Integrante | Aula 9, slide 4 ([D03](#d03)) | README, 27/10 ([D04](#d04)) | Proposta SIG, slide 5 ([D05](#d05)) |
|---|---|---|---|
| Gustavo Hess | Discussão do problema e validação das fontes | Coordenação e validação | Coordenação e auditoria interna: validação de evidências, revisão crítica e consolidação |
| Igor Pontes Tresolavy | Pesquisa e coleta de informações sobre o problema | Requisitos e soluções | Consultoria de SI: pesquisa de alternativas, requisitos e avaliação da solução |
| Mariana Dutra | Pesquisa e entendimento do contexto da empresa | Contexto organizacional | Análise organizacional: contexto da empresa, processos e sistemas existentes |
| Vinicius Viana | Entendimento detalhado do problema | Análise de processos | Análise de processos: relatos internos, diagnóstico e documentação do problema |
| Todos | Modelagem do problema e escrita preliminar da documentação | Integração e entrega: Laudon & Laudon, proposta FSM, documentação, auditoria, apresentação | — |

Distribuição pretendida, não prova de execução (E12). Todos os commits até 08/11/2026 foram feitos por Vinicius Viana; o autor do commit não indica, por si só, quem produziu o conteúdo.

<a id="decisoes"></a>
## Decisões consolidadas

| ID | Data | Decisão | Motivação registrada | Fonte |
|---|---|---|---|---|
| DEC-01 | 20/10/2026 | Propor módulo FSM offline-first para a documentação em campo | Excel pesado, conversão manual em PDF e app anterior dependente de internet | [D02](#d02) |
| DEC-02 | 20/10/2026 | Recorte em manutenções preventivas e corretivas | Delimitação acadêmica; não é limite dos serviços da empresa | [D02](#d02), P07 |
| DEC-03 | 20/10/2026 | Não substituir Salesforce/PGI/DCIM nem monitorar toda a infraestrutura | Foco no subsistema de documentação | [D02](#d02), [D03](#d03) |
| DEC-04 | Até 08/11/2026 | Entrega é recomendação organizacional e de SI, sem desenvolver software | Enquadramento da consultoria | [D05](#d05) |
| DEC-05 | Até 08/11/2026 | Offline e desempenho como critérios de aceitação | "Ponto crítico" do fluxo proposto | [D05](#d05) |
| DEC-06 | 04/11/2026 | Etapa de validação da análise AS-IS concluída | Relato sobre a planilha com várias abas | [D07](#d07) |
| DEC-07 | 08/11/2026 | Separar relato, fato público, hipótese e proposta; processo atual como "AS-IS relatado" | Evitar tratar relato como procedimento oficial | [D08](#d08) |
| DEC-08 | 08/11/2026 | BPMN 2.0 XML como fonte formal; Mermaid auxiliar; sem protótipo, simulação ou Petri | Escopo de consultoria e recomendação BPMN | [D08](#d08) |
| DEC-09 | 08/11/2026 | Remover prévias SVG | Não registrada | [D10](#d10) |
| DEC-10 | Desde 20/10/2026 | Não publicar nomes de informantes, clientes ou dados operacionais | Confidencialidade (limitações do pré-projeto) | [D02](#d02) |

<a id="uso-ia"></a>
## Registro de uso de IA

| Quando | Ferramenta | Finalidade | Onde aparece | Observação |
|---|---|---|---|---|
| Até a Aula 9 (sem data) | LLM rotulado "GPT-6" nos slides | Coleta de dados sobre a empresa, pesquisa de mercado e formatação dos slides | Aula 9 e Proposta SIG, slide 7 | Só o prompt #1 está reproduzido (abaixo) |
| 03/11/2026 | Codex | Revisão de referências e atualização de evidências, tarefas, critérios e rastreabilidade | [D06](#d06) | Revisão humana pendente |
| Até 08/11/2026 | Agente de IA não identificado, guiado por "prompt mestre" | Catálogo de tarefas, padrões de workflow, critérios de aceitação | Notas "Obs." em [catálogo](catalogo-tarefas.md), [padrões](padroes-workflow.md) e [TO-BE](to-be-analise.md) | O prompt mestre, incluindo a seção 11 de auditoria, não está versionado |
| 15/11/2026 | Claude (Anthropic) | Reestruturação deste diário | [D11](#d11) | Revisão humana pendente |

<details>
<summary>Prompt #1, conforme slide 7 das apresentações</summary>

> Analise a green4T, empresa de engenharia e manutenção de data centers, sob a perspectiva de Sistemas de Informação Gerenciais (Laudon & Laudon). Considere os desafios relatados no registro técnico das manutenções: planilhas Excel pesadas, travamentos, elaboração manual de relatórios e falta de internet nos locais de atendimento. Proponha um sistema de Field Service Management (FSM) leve, com funcionamento offline, preenchimento técnico digital, anexação de fotos e geração automática de relatórios, relacionando a solução às dimensões de Gestão, Organização e Tecnologia.

</details>

<a id="fontes"></a>
## Fontes consultadas

| Fonte | Onde foi usada | Acesso/observação |
|---|---|---|
| GREEN4T. Sobre nós. <https://www.green4t.com/sobre-nos/> | Pré-projeto | Acesso em 20/10/2026 |
| GREEN4T. Manutenção de Data Center — Ongoing. <https://www.green4t.com/servicos/operacao-e-manutencao/manutencao-de-data-center-ongoing/> | Pré-projeto | Acesso em 20/10/2026 |
| GREEN4T. Operação e manutenção. <https://www.green4t.com/servicos/operacao-e-manutencao/> | Aula 9, slide 6 | Data de acesso não indicada |
| GREEN4T. Vaga Analista de Inteligência de Mercado — CRM Salesforce. <https://green4t.gupy.io/jobs/12495874> | Pré-projeto | Consultada em out/2026; pode sair do ar |
| GREEN4T. Política de Privacidade Externa, rev. 03 (2025). <https://www.green4t.com/wp-content/uploads/2026/02/PL.00.32.03-Politica-de-Privacidade-Externa_green4T.pdf> | Pré-projeto | Data de acesso não indicada |
| Publicação no LinkedIn sobre Ongoing/PGI. <https://www.linkedin.com/posts/ongoing-pgi-ia-ugcPost-7513953288673964032-QLdu/> | Pré-projeto; Aula 9, slide 6 | Data de acesso não indicada |
| DCD Brasil; IT Forum | Aula 9, slide 2 (números de escala) | Citados sem URL; verificar (E10) |
| LAUDON, K. C.; LAUDON, J. P. *Sistemas de Informação Gerenciais*. São Paulo: Pearson, 17ª ed., 2022 | Referencial do projeto | Bibliografia básica do cronograma |
| Cronograma de PCS3869 — Sistemas de Informação para Engenharia, 2026 | Datas das aulas e da entrega | Não versionado no repositório |
| LINFO2382: slides (2025) e relatório-modelo (2025) | Metodologia de workflow, tarefas e padrões | Listados no [índice de referências](../../references/README.md), mas não versionados |
| Relatos internos de ex-colaboradores e de funcionário | [D01](#d01), [D07](#d07) | Material não público |

<a id="pendencias"></a>
## Pendências identificadas na revisão de 15/11

**Do diário:**
- Confirmar a data inferida de [D03](#d03), o dia de [D05](#d05), os participantes de [D07](#d07) e quem produziu o conteúdo de [D08](#d08)–[D10](#d10).
- Confirmar o item "Processo utilizado / Atores / Papéis (3 páginas…)", que está interrompido na fonte.
- Versionar o "prompt mestre" e os demais prompts usados, já que a orientação da entrega cita prompts como conteúdo do diário.

**Do repositório:**
- Links para arquivos ausentes: `laudon-rastreabilidade.md` e `diagramas/consultoria-grupo.bpmn`/`.mmd` (citados nos dois READMEs); `LINFO2382-Slides-2025.pptx` e `LINFO2382-Report2025.docx` (citados em `references/README.md`). O `README.md` ainda fala em "BPMN 2.0 editáveis e SVG", mas as prévias SVG foram removidas em [D10](#d10).
- Nos dois BPMNs, o início e o fim da raia *Cliente* e o fluxo de mensagem da entrega do relatório não têm informação de diagrama (BPMN DI). Podem não aparecer ao abrir o arquivo no Camunda Modeler/BPMN.io; conferir junto com a pendência de abertura visual.

**Do projeto** (continuidade da v1):
- Detalhar, se autorizado, a estrutura das abas e checklists e registrar as respostas a Q01–Q04 (papéis, revisão, vínculo da OS, recorrência de retrabalho/atraso), com fonte e limites e sem informação confidencial.
- Confirmar ou corrigir os relatos e os papéis internos.
- Registrar as decisões do grupo sobre campos candidatos, fluxo offline, revisão e canal de entrega.
- Registrar o resultado da revisão cruzada dos BPMNs e da auditoria independente.
- Registrar as revisões da proposta, a conferência das referências primárias e os indicadores/metas definidos.

## Como registrar novas entradas

Uma entrada por atividade ou decisão relevante, em ordem cronológica, escrita no mesmo dia sempre que possível. Associar o commit e os documentos correspondentes e atualizar a tabela da [linha do tempo](#linha-do-tempo).

<details>
<summary>Modelo de entrada</summary>

```markdown
<a id="d12"></a>
### D12 — DD/MM/AAAA — Título curto da atividade

- **Data do fato:** DD/MM/AAAA (ou intervalo sustentado pela fonte)
- **Registro no repositório:** commit `xxxxxxx` (DD/MM/AAAA)
- **Participantes:** integrantes envolvidos; informantes externos sem nome
- **O que foi feito:**
- **Decisões:** o que foi decidido e por quê; alternativas descartadas, se houver
- **Evidências e artefatos:** links para documentos, slides, fontes; códigos E/H/Q/P
- **Uso de IA:** ferramenta, finalidade e link do prompt (ou "não houve")
- **Status e ressalvas:**
- **Próximo passo:**
```

</details>

## Histórico deste documento

| Versão | Data | Autor | Alteração |
|---|---|---|---|
| v1 | 08/11/2026 | Vinicius Viana (commit `ef9dbc2`) | Rascunho reconstruído em tabela, com 7 entradas e continuidade; arquivado em [old/livro-diario.md](old/livro-diario.md) |
| v2 | 15/11/2026 | Gustavo Hess, com apoio de IA ([D11](#d11)) | Data do fato × registro, 11 entradas detalhadas, papéis, decisões, uso de IA, fontes, pendências, modelo de entrada e datas conferidas com o cronograma da disciplina |
