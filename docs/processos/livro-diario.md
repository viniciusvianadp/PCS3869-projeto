# Livro diário do projeto

**Projeto:** green4T: documentação técnica das manutenções em data centers (proposta de consultoria em SIG)
**Disciplina:** PCS3869, Sistemas de Informação para Engenharia (2026)
**Grupo:** Gustavo Hess, Igor Pontes Tresolavy, Mariana Dutra e Vinicius Viana
**Prazos:** apresentações do projeto final em 01/12/2026; encerramento com apresentação final em 08/12/2026. O projeto vale 30% da média (texto 0,2; apresentação 0,1).
**Versão:** v5, de 30/11/2026

Este diário registra o que o grupo fez, quando fez e o que decidiu. As primeiras entradas foram escritas depois dos fatos, a partir das apresentações, dos documentos e do histórico de commits; por isso algumas datas aparecem como intervalo. A partir de D12 o registro acompanha o trabalho mais de perto.

## Como ler

Cada entrada traz duas datas: a **data do fato** (quando a atividade aconteceu) e a **data do commit** (quando o material entrou no GitHub). As duas nem sempre coincidem. Boa parte do material de outubro e início de novembro, por exemplo, só foi versionada em 08/11.

As datas das aulas vêm do cronograma oficial da disciplina (`Cronograma.pdf`, que não está no repositório). Os códigos E, H, Q e P remetem à tabela de [evidências e hipóteses](evidencia-e-hipoteses.md). Informantes externos aparecem só como "ex-colaborador" ou "funcionário"; não registramos nomes, contatos, clientes ou dados operacionais.

## Linha do tempo

```mermaid
timeline
    title Projeto green4T
    20/10/2026 : Relatos de ex-colaboradores : Pré-projeto revisado
    27/10/2026 : Apresentação preliminar (Aula 9) : Criação do repositório
    01/11 a 08/11 : Apresentação Proposta de Consultoria SIG
    03/11/2026 : Revisão documental com Codex
    04/11/2026 : Conversa com funcionário sobre a planilha
    08/11/2026 : AS-IS, TO-BE e diagramas no repositório
    15/11/2026 : Livro diário v2
    16/11/2026 : Rascunho da proposta e BPMNs refeitos
    17/11/2026 : Cronograma de desenvolvimento
    21/11/2026 : Livro diário v3
    29/11/2026 : Aviso, seção 7 e diagrama de Laudon
    30/11/2026 : Seção 6 e proposta por gestão, organização e tecnologia : Documento de processo e BPMN do grupo : Livro diário v5
    01/12/2026 : Apresentações do projeto final
    08/12/2026 : Apresentação final
```

| ID | Data do fato | Commit | Atividade |
|---|---|---|---|
| [D01](#d01) | 20/10/2026 | 08/11 (`ef9dbc2`) | Relatos de ex-colaboradores sobre o registro das manutenções |
| [D02](#d02) | 20/10/2026 | 08/11 (`ef9dbc2`) | Pré-projeto revisado e orientações da entrega |
| [D03](#d03) | 27/10/2026 | 08/11 (`ef9dbc2`) | Apresentação preliminar (Aula 9) |
| [D04](#d04) | 27/10/2026 | 27/10 (`787f488`, `866dbe7`) | Criação do repositório e processo preliminar do grupo |
| [D05](#d05) | entre 01/11 e 08/11 | 08/11 (`ef9dbc2`) | Apresentação "Proposta de Consultoria SIG" |
| [D06](#d06) | 03/11/2026 | 08/11 (`ef9dbc2`) | Revisão documental com Codex |
| [D07](#d07) | 04/11/2026 | 08/11 (`ef9dbc2`) | Conversa com funcionário sobre a planilha |
| [D08](#d08) | até 08/11 | 08/11 (`ef9dbc2`) | Análise AS-IS e documentos de apoio |
| [D09](#d09) | até 08/11 | 08/11 (`c9c9412`) | Análise TO-BE e comparação AS-IS × TO-BE |
| [D10](#d10) | até 08/11 | 08/11 (`645a570`) | Diagramas TO-BE |
| [D11](#d11) | 15/11/2026 | 15/11 (`700b91e`, `70b634a`) | Revisão do repositório e livro diário v2 |
| [D12](#d12) | até 16/11 | 16/11 (`0b561b4`) | Rascunho da proposta, BPMNs refeitos e análise de risco |
| [D13](#d13) | até 17/11 | 17/11 (`4deb0f5`) | Cronograma de desenvolvimento da solução |
| [D14](#d14) | 21/11/2026 | 21/11 (`9a9f407`) | Conferência do repositório e livro diário v3 |
| [D15](#d15) | 29/11/2026 | 29/11 (`a281851` a `7c6ea9d`) | Aviso, arquitetura, seção 7 e diagrama de Laudon |
| [D16](#d16) | 29 e 30/11/2026 | 30/11 (`46cf114`, `b83d854`, branch) | Seção 6 e proposta organizada por gestão, organização e tecnologia |
| [D17](#d17) | 30/11/2026 | 30/11 (`8318362`, branch) | Documento de processo, atores e papéis e BPMN do grupo redesenhado |

## Entradas

<a id="d01"></a>
### D01: 20/10/2026, relatos de ex-colaboradores

- **Data do fato:** 20/10/2026, mensagens entre 09:40 e 11:21.
- **Commit:** 08/11/2026, junto com `references/Green4t.docx` (`ef9dbc2`).
- **Participantes:** um ex-colaborador da green4T e Igor, que fez uma pergunta de acompanhamento na conversa. O pré-projeto fala em relatos de dois ex-colaboradores.
- **O que soubemos:** no tempo em que o informante trabalhou lá, tudo era registrado em planilhas Excel, que depois tinham de ser convertidas em PDF para enviar aos clientes. As planilhas ficavam pesadas e travavam ("o PC não ajudava muito"). Os registros eram divididos por área:
  - elétrica: tensão, corrente e potência dos painéis; estado de painéis, disjuntores e cabeamento; geradores e teste manual;
  - automação: sensores de temperatura, umidade e vazamento; sistema de incêndio; monitoramento remoto;
  - climatização: máquinas de ar-condicionado, testes e limpeza;
  - edificação: estrutura e teste de estanqueidade da sala.

  O próprio informante sugeriu "um app para gerar relatórios, com opção de anexar fotos".
- **Evidências:** E01, E02, E03, E05, E07, E13.
- **Observação:** é um relato do passado ("pelo menos quando eu trabalhava lá"), não descrição do processo atual. A falha do aplicativo que exigia internet e a informação de que a empresa ainda buscava alternativas não estão neste trecho da conversa; vêm da síntese do pré-projeto (D02).

<a id="d02"></a>
### D02: 20/10/2026, pré-projeto revisado e orientações da entrega

- **Data do fato:** 20/10/2026, data da "versão revisada" no cabeçalho do documento. Pelo cronograma, foi a aula "Aplicações II: Apresentações Grupos".
- **Commit:** 08/11/2026, em `references/Green4t.docx` (`ef9dbc2`).
- **O que foi feito:** pré-projeto "green4T | Otimização da documentação técnica das manutenções em data centers", com síntese executiva, contexto da empresa e dos sistemas citados (PGI, COR, Salesforce; e, de forma informal, "SAP", Grafana e uma ferramenta de coleta não identificada), tabela de evidências, recorte do subsistema, diagrama de Laudon & Laudon, proposta de FSM offline-first, requisitos não funcionais com testes de aceitação, indicadores, pergunta de pesquisa, plano de levantamento e limitações.
- **Decisões:**
  - propor um módulo de Field Service Management (FSM) offline-first, com formulários leves, fotos e relatório gerado automaticamente;
  - concentrar o estudo nas manutenções preventivas e corretivas (P07);
  - deixar fora do escopo a substituição de Salesforce/PGI, o monitoramento em tempo real da infraestrutura e a implantação de um novo DCIM;
  - não tratar como fato esquecimento de medições, duplicidade ou descumprimento de SLA. O foco é tempo, desempenho, conectividade e esforço para produzir os relatórios.
- **Orientações da entrega**, anotadas ao final do documento: entrega em 1º de dezembro; proposta de consultoria com 7 páginas; livro diário do grupo no GitHub (prompts, apresentações, fontes consultadas), com granularidade escolhida pelo grupo; e um documento "Processo utilizado / Atores / Papéis (3 páginas…", cujo texto foi cortado no próprio arquivo.
- **Evidências:** E04, E08, E14, E15, P07.
- **Observação:** os campos de RAT/OS listados no início do documento são sugestões para levantamento, não o formulário que a empresa usa (E14).
- **Próximo passo:** levantar com um funcionário atual as planilhas em uso, o tamanho de um relatório típico, dispositivos, conectividade, onde ficam os dados e quem revisa os relatórios.

<a id="d03"></a>
### D03: 27/10/2026, apresentação preliminar (Aula 9)

- **Data do fato:** 27/10/2026. O arquivo não tem data; chegamos a ela contando as aulas do cronograma a partir de 01/09 (incluindo a Prova I). A 9ª aula foi "Aplicações III: Apresentações Grupos". Isso bate com as notas do slide 3, que citam o relato de 20/10, e com a criação do repositório na mesma manhã.
- **Commit:** 08/11/2026, `references/Aula 9 - Apresentação preliminar do projeto.pptx` (`ef9dbc2`).
- **Participantes:** os quatro integrantes.
- **O que apresentamos:** "Green4T: do preenchimento técnico à informação confiável". Contexto e porte da empresa (números do próprio site, slide 2); a dor nas quatro áreas e possíveis efeitos gerenciais, como retrabalho na revisão, pouca rastreabilidade e atraso do relatório (slide 3); proposta de FSM móvel; organização do grupo (slide 4); fontes e uso de LLM (slides 5 a 7).
- **Andamento declarado no slide 4:** (1) pesquisa do problema e escopo, feito; (2) levantamento de soluções, em andamento; (3) detalhamento da solução e diagrama, a fazer; (4) documentação, a fazer.
- **Pergunta de pesquisa (notas do slide 3):** como um subsistema FSM centrado no preenchimento técnico pode melhorar a coordenação, a confiabilidade das informações e o acompanhamento dos serviços, apoiando a continuidade dos data centers? O projeto não substitui PGI, DCIM nem monitoramento.
- **Evidências:** E09, E10, E11, E12, H07, H08.
- **Observação:** o slide 3 avisa que as hipóteses seriam validadas em entrevista antes de fecharmos a solução. Os números de porte (500+ data centers, 60 mil+ atendimentos/ano, 700+ técnicos) são autodeclarados e não foram conferidos em fonte primária (E10).
- **Próximo passo:** entrevista com contato interno sobre o sistema de preenchimento, validações, retrabalho, uso offline e métricas.

<a id="d04"></a>
### D04: 27/10/2026, criação do repositório e processo preliminar

- **Data do fato e commits:** 27/10/2026, `787f488` às 08:41 ("initial commit") e `866dbe7` às 08:59 ("docs: add initial process definition"), ambos de Vinicius.
- **O que foi feito:** criamos o repositório `PCS3869-projeto` e colocamos no `README.md` um fluxograma Mermaid com o processo de trabalho do grupo. Há uma raia por integrante e uma da equipe toda. O fluxo passa por definição do problema, contexto da empresa, coleta de relatos e AS-IS, a decisão "problema suficientemente validado?", diagnóstico, pesquisa de soluções e requisitos do FSM, TO-BE, Laudon & Laudon, proposta, documentação, auditoria, a decisão "projeto atende aos requisitos?" e entrega.
- **Decisões:** usar o GitHub como base do projeto e explicitar os papéis por raia (ver [papéis](#papeis)).
- **Observação:** é um plano de trabalho, não um registro do que já tinha sido feito. A versão BPMN deste processo só entrou no repositório em 16/11 (D12).

<a id="d05"></a>
### D05: entre 01/11 e 08/11/2026, apresentação "Proposta de Consultoria SIG"

- **Data do fato:** o slide 1 diz apenas "Novembro de 2026". O arquivo entrou no repositório em 08/11, e os metadados indicam 03/11/2026 com autoria "Equipe PCS3869". O cronograma não prevê apresentação de grupos em novembro (03/11 foi a aula "Aspectos Gerenciais I"), então não sabemos se o material chegou a ser apresentado em aula.
- **Commit:** 08/11/2026, `references/green4T_Proposta_Consultoria_SIG.pptx` (`ef9dbc2`).
- **Participantes:** os quatro integrantes.
- **Conteúdo:** "Atualizações: retomada do problema e definição preliminar do fluxo". Diagnóstico nas quatro áreas e três dores relatadas: planilhas pesadas, conversão para PDF e falta de internet no subsolo, que levou ao abandono do app online (slide 2). Enquadramento da consultoria (slide 3). Fluxo preliminar em cinco passos: preparo, preenchimento offline, persistência local, sincronização e geração do relatório (slide 4). Papéis do grupo (slide 5).
- **Decisões:**
  - a entrega é uma **recomendação organizacional e de SI**; não vamos desenvolver o software;
  - recorte do SI: CRM operacional → aplicação especializada FSM → módulo de preenchimento técnico offline e emissão automática de relatórios;
  - funcionamento sem rede e desempenho passam a ser **critérios de aceitação**, não apenas funcionalidades desejáveis.
- **Evidências:** E04, E09, E11.
- **Observação:** as notas do slide 6 repetem o andamento da Aula 9 ("1 feita; 2 em processo") e não devem ser lidas como situação de novembro.

<a id="d06"></a>
### D06: 03/11/2026, revisão documental com Codex

- **Data do fato:** 03/11/2026, segundo a v1 deste diário.
- **Commit:** os documentos resultantes entraram em 08/11/2026 (`ef9dbc2`).
- **O que foi feito:** revisão dos materiais de referência e atualização da classificação das evidências, das tarefas por especialidade, dos critérios de aceitação e da rastreabilidade.
- **Uso de IA:** sessão de apoio documental com o Codex.
- **Pendente:** revisão humana do material gerado.

<a id="d07"></a>
### D07: 04/11/2026, conversa com funcionário sobre a planilha

- **Data do fato:** 04/11/2026; o integrante que conversou repassou a informação ao grupo, e ela entrou no repositório em 08/11/2026 como E16.
- **Participantes:** um funcionário da green4T e um integrante do grupo (a fonte não diz qual).
- **O que soubemos:** a planilha de manutenção tem **várias abas**, cada uma com informações sobre os campos analisados, incluindo especialidades como elétrica e climatização.
- **Decisão:** com isso, o grupo deu por concluída a etapa de validação da análise AS-IS (DEC-06).
- **Observação:** a conversa foi geral. Não sabemos nomes ou quantidade de abas, campos, obrigatoriedade, ordem de preenchimento ou validações, nem se cada aba corresponde a uma única especialidade. Concluir a etapa do projeto não faz do relato um procedimento oficial da empresa. As perguntas Q01 a Q04 (quem programa e atribui a visita, quem revisa o relatório, vínculo da OS com algum sistema, recorrência de retrabalho e atraso) seguem sem resposta registrada.

<a id="d08"></a>
### D08: até 08/11/2026, análise AS-IS e documentos de apoio

- **Commit:** `ef9dbc2` (08/11/2026 às 11:09, "docs(reviewed): add AS-IS representation"), de Vinicius, com 16 arquivos.
- **O que entrou:**
  - análise: [evidências e hipóteses](evidencia-e-hipoteses.md) (E01–E16, H01–H09, Q01–Q04, P01–P07 e a rastreabilidade com o método da LINFO2382), [catálogo de tarefas](catalogo-tarefas.md) (A01–A09), [atores e papéis](atores-papeis.md) com RACI, [análise AS-IS](as-is-analise.md), [padrões de workflow](padroes-workflow.md), [validação e auditoria](validacao-e-auditoria.md) e a v1 deste diário;
  - diagramas: AS-IS em BPMN 2.0 com BPMN DI, prévia Mermaid e SVG;
  - referências: o docx e as duas apresentações, com um [índice](../../references/README.md);
  - índices: `README.md` e `docs/processos/README.md`.
- **Decisões:**
  - separar sempre relato, fato público, hipótese e proposta, e chamar o processo atual de **"AS-IS relatado"**;
  - o BPMN em XML é a fonte formal; o Mermaid é só prévia;
  - não fazer protótipo, simulação nem análise com redes de Petri, já que o escopo é consultoria e modelagem BPMN;
  - não desenhar integrações corporativas atuais nem tratar revisão e aceite do cliente como fato.
- **Uso de IA:** os documentos indicam uso de agente de IA (notas "Obs." no catálogo e nos padrões) guiado por um "prompt mestre", que foi versionado depois, em 16/11 (D12).
- **Observação:** o prefixo `docs(reviewed)` sugere revisão antes do commit, mas não há registro de quem revisou.

<a id="d09"></a>
### D09: até 08/11/2026, análise TO-BE e comparação

- **Commit:** `c9c9412` (08/11/2026 às 12:12, "docs(reviewed): add TO-BE analysis"), de Vinicius.
- **O que entrou:** [análise TO-BE](to-be-analise.md), com fluxo offline-first em sete passos, exceções, critérios de aceitação e indicadores candidatos; e a [comparação AS-IS × TO-BE](comparacao-as-is-to-be.md) por etapa, com mudança organizacional, requisito tecnológico e indicador.
- **Decisões:** um item só sai da fila de sincronização depois do recibo do servidor; reenvio idempotente; conflito com resolução explícita; PDF gerado a partir dos dados sincronizados; revisão e envio como governança proposta.
- **Uso de IA:** os critérios de aceitação foram sugeridos pelo agente de IA e mantidos como insumo da proposta (nota no próprio documento).
- **Observação:** o TO-BE é proposta, não algo implantado. Metas numéricas só depois de medir uma linha de base.

<a id="d10"></a>
### D10: até 08/11/2026, diagramas TO-BE

- **Commit:** `645a570` (08/11/2026 às 13:12, "docs(reviewed): add TO-BE diagrams"), de Vinicius.
- **O que entrou:** BPMN TO-BE com cinco raias (Coordenação, Técnico de campo, Aplicativo FSM proposto, Revisão/gestão proposta e Cliente) e o Mermaid correspondente. O SVG do AS-IS e a coluna de SVG no índice de diagramas foram removidos.
- **Decisão:** manter os diagramas só em BPMN e Mermaid, sem SVG. O motivo não ficou registrado.

<a id="d11"></a>
### D11: 15/11/2026, revisão do repositório e livro diário v2

- **Commits:** `700b91e` e `70b634a` (15/11/2026, 23:21), de Gustavo.
- **O que foi feito:** leitura de todo o repositório, das referências e do histórico de commits, e reestruturação do diário: separação entre data do fato e data do commit, entradas detalhadas, evolução dos papéis, decisões, registro de uso de IA, fontes e pendências. A v1 foi guardada em `docs/processos/old/`.
- **Correções em relação à v1:** a Aula 9 aparecia ao mesmo tempo como "data não indicada" e "novembro/2026", mas pelo cronograma foi em 27/10/2026; a intenção de manter o diário no GitHub vem das anotações do `Green4t.docx`, não das apresentações; o cronograma confirmou a entrega em 01/12/2026, o nome da disciplina e a edição do Laudon & Laudon (17ª, 2022).
- **Uso de IA:** Claude (Anthropic), via Claude Code.

<a id="d12"></a>
### D12: até 16/11/2026, rascunho da proposta, BPMNs refeitos e análise de risco

- **Commit:** `0b561b4` (16/11/2026 às 14:44, "docs: intial draft for the final documentation"), de Vinicius, com 12 arquivos.
- **O que entrou:**
  - **Proposta de consultoria** (`consulting_docs/proposta.tex` e o PDF compilado), com sete seções, uma por página: contexto e objetivo; os quatro serviços (diagnóstico e requisitos, avaliação de alternativas, desenho da solução e do processo futuro, planejamento do piloto); comparação entre melhorar as planilhas, adotar um FSM de mercado e desenvolver uma aplicação própria; especificação funcional com os requisitos RF01 a RF06; e arquitetura física. As seções 6 (cronograma, atividades e preço) e 7 (benefícios, risco e decisão) ainda estão só com o título.
  - **Arquitetura física** (`arquitetura.dot` e `.png`): tablet Android com banco local, ambiente central em nuvem (VM de aplicação, banco relacional gerenciado, armazenamento de objetos e backups), computador da coordenação via navegador e um sistema de origem tratado só como fronteira de importação e exportação.
  - **BPMN do processo do grupo** (`consultoria-grupo.bpmn`), com uma raia por integrante e uma da equipe: pesquisas em paralelo, consolidação, a decisão "diagnóstico suficiente e validado?", Laudon e solução, BPMNs, cronograma e orçamento, auditoria e revisão cruzada, e a decisão "aprovado?".
  - **BPMNs AS-IS e TO-BE refeitos**, agora com pool separado para o cliente, troca de mensagem na entrega do relatório, raias identificando o que é relato, hipótese ou proposta, e cores por raia. No TO-BE, o atendimento passa a ser importado já programado e a tarefa final é baixar o PDF aprovado e enviar por canal externo.
  - [**Benefícios, risco e decisão**](riscos-e-decisao.md): aplicação da matriz de portfólio de sistemas de Laudon & Laudon (Figura 14.2), sem posicionar o projeto num quadrante por falta de base, e tabela de controles.
  - **Prompt mestre** (`PROMPT_CODEX_GREEN4T_BPMN.md`): a especificação usada para orientar o Codex na modelagem, agora versionada.
  - A pasta `docs/processos/old/`, com a v1 do diário, foi apagada; a v1 continua acessível no histórico (`git show 700b91e:docs/processos/old/livro-diario.md`).
- **Decisões registradas no prompt mestre (seções 8.4 a 8.7):**
  - o trabalho é uma simulação acadêmica: sem contratação, sem desenvolvimento de software e sem piloto executado;
  - foco no ciclo completo de documentação, do registro em campo à entrega do relatório;
  - direção preferida: aplicação própria com funcionamento offline, comparada com a melhoria das planilhas e com a adoção de um FSM;
  - primeira versão: recebe atendimentos já programados; campos estruturados, medições, "não aplicável" e fotos opcionais por item; revisão humana antes da liberação; download do PDF aprovado e envio por canal externo; sem assinaturas, envio automático ou portal do cliente;
  - piloto planejado em uma única área de manutenção, com um checklist representativo;
  - arquitetura: tablet Android como referência, interface web para coordenação e revisão, nuvem sem fornecedor definido e dimensionamento deixado para levantamento posterior;
  - risco avaliado pela matriz de portfólio do livro, não por probabilidade e impacto.
- **Uso de IA:** o prompt mestre é dirigido ao Codex e diz que a `proposta.tex` foi redigida "por autorização posterior do grupo" para revisão dos integrantes. Ou seja, o rascunho da proposta e os BPMNs desta etapa tiveram apoio do Codex.
- **Pontos para revisar na proposta:**
  - a seção 1 diz que a lentidão "deve-se à existência de várias abas", mas nenhum relato faz essa ligação de causa (E02, E16), e a própria análise AS-IS evita afirmar isso;
  - erros de digitação: "setnido", "especcificados", "impresa", "tercceiro";
  - as seções 6 e 7 estão vazias.

<a id="d13"></a>
### D13: até 17/11/2026, cronograma de desenvolvimento da solução

- **Commit:** `4deb0f5` (17/11/2026 às 10:33, "docs: add proposal's schedule diagram"), de Vinicius.
- **O que entrou:** `consulting_docs/cronograma_desenvolvimento_solucao.png`, um Gantt de 12 semanas relativas para desenvolver a aplicação proposta:
  - S1–S2: validar requisitos, checklist e critérios de aceitação;
  - S2–S3: projetar interface, dados e arquitetura; preparar ambientes e infraestrutura;
  - S3–S4: pacote offline (RF01);
  - S4–S6: registro e persistência local (RF02);
  - S5–S7: sincronização e conflitos (RF03);
  - S7–S8: PDF, revisão e aprovação (RF04);
  - S8–S9: download e exportação (RF05); acompanhamento e histórico (RF06);
  - S9–S10: testes de integração, offline e recuperação de falhas;
  - S11: preparar usuários e executar piloto controlado;
  - S12: avaliar o piloto, corrigir e decidir sobre a expansão.
- **Observação:** as semanas e sobreposições são estimativas de planejamento. O piloto depende da aprovação nos testes, e a expansão, da avaliação dos resultados. A figura ainda não foi incluída na `proposta.tex`, e o cronograma da própria consultoria, com horas e preço, ainda não existe.

<a id="d14"></a>
### D14: 21/11/2026, conferência do repositório e livro diário v3

- **Commit:** 21/11/2026 (`9a9f407`).
- **Participantes:** Gustavo.
- **O que foi feito:** conferência de todo o repositório depois dos commits de 16 e 17/11 e atualização deste diário (entradas D12 a D14, decisões, pendências). Também validamos o XML dos três BPMNs: todos são bem formados, e o início e o fim do pool do cliente e o fluxo de mensagem da entrega agora têm informação de diagrama, o que resolve uma das pendências da v2.
- **Uso de IA:** Claude (Anthropic), via Claude Code, na leitura dos arquivos e na redação.

<a id="d15"></a>
### D15: 29/11/2026, aviso, arquitetura, seção 7 e diagrama de Laudon

- **Data do fato e commits:** 29/11/2026, todos de Mariana: `a281851` (21:16), `4cd2f31` (21:17, merge com a v3 deste diário), `3316af6` (21:33), `eb9b853` (23:09), `1d7d046` (23:34) e `7c6ea9d` (23:39).
- **O que entrou:**
  - aviso no início da proposta de que ela é um exercício didático, baseado em informações públicas e relatos, sem dados internos e sem oferta comercial, junto com a correção dos erros de digitação apontados em D12;
  - "sistema de origem" passou a "sistema legado" no diagrama de arquitetura;
  - seção 7 da proposta, com a tabela que liga cada dor relatada à mudança proposta, ao benefício esperado e à forma de medir, e cinco riscos com controle e condição para avançar;
  - diagrama de Laudon & Laudon feito no draw.io (`docs/processos/diagramas/diagrama_laudon.svg` e `.png`);
  - o prompt usado para a seção 7 ([`PROMPT_BENEFICIOS_RISCOS_DECISAO.md`](../../PROMPT_BENEFICIOS_RISCOS_DECISAO.md)), que também fixa regras de estilo para o texto da proposta.
- **Planejamento:** às 23:15, a Mariana listou no grupo o que faltava: diagrama de Laudon, livro diário, seção 6, focar a proposta em gestão, organização e tecnologia, e o documento de processo de 3 páginas.
- **Decisões:** DEC-17 e DEC-18. A seção 7 separa a contratação da consultoria, decisão atual, da implantação da aplicação, decisão posterior, e deixa o nível de risco para a avaliação de alternativas, coerente com DEC-14.
- **Uso de IA:** o prompt da seção 7 está versionado, mas o arquivo não identifica a ferramenta usada.

<a id="d16"></a>
### D16: 29 e 30/11/2026, seção 6 e proposta organizada por gestão, organização e tecnologia

- **Data do fato:** noite de 29/11 para 30/11/2026.
- **Commits:** `46cf114` e `b83d854`, de Gustavo, no branch `proposta-secao6-dimensoes`, ainda não integrado à `main`. Esta v4 do diário entra no commit seguinte do mesmo branch.
- **Participantes:** Gustavo.
- **O que foi feito:**
  - seção 6 da proposta, com cronograma de oito semanas organizado pelos quatro serviços e pelas entregas da seção 2, e planilha de custo com 484 horas, R$ 53.824,00 em serviços e preço total de R$ 69.654,59, números que saem de [`planilha_custos.csv`](../../consulting_docs/planilha_custos.csv);
  - proposta organizada pelas dimensões de Laudon, com uma tabela de gestão, organização e tecnologia na seção 1.2, a seção 3 como "Gestão: escolha da solução e escopo" (e a nova 3.3, sobre escopo e adoção gradual), a seção 4 como "Organização do trabalho e requisitos da aplicação" (e a nova 4.4, sobre a preparação das pessoas) e a seção 5 como "Tecnologia: arquitetura física proposta";
  - correções na proposta: a seção 1 deixou de atribuir a lentidão às várias abas e de falar em "migração sem sucesso", as aspas retas deixaram de grudar na palavra seguinte, "green4t" virou "green4T" no aviso e a primeira coluna da tabela de alternativas deixou de esticar "Facilidade de uso";
  - [rastreabilidade a Laudon & Laudon](laudon-rastreabilidade.md), que resolve o link quebrado dos dois READMEs e registra três frases do diagrama que vão além das evidências;
  - a seção 7 ficou exatamente como a Mariana escreveu.
- **Como o preço foi calculado:** a taxa de venda de cada papel é o salário médio × 1,70 ÷ 182 horas × 1,30 × 1,20, arredondada para reais. Os salários são as médias nacionais do Portal Salário, com dados do Novo CAGED atualizados em novembro de 2026: gerente de projetos de TI (CBO 1425-20, R$ 14.141,78) para coordenação e revisão, analista de sistemas (CBO 2124-05, R$ 8.464,59) para análise de SI, e analista de processos e consultor de organização, que dividem o CBO 2521-05 (R$ 5.085,21), para análise de processos e análise organizacional. O fator 1,70 é a razão entre o "custo para a empresa" e o salário que o próprio Portal Salário publica, as 182 horas vêm da jornada de 42 horas semanais das páginas, e overhead de 30%, margem de 20%, contingência de 10% e tributos de 15% são premissas de exercício. O guia salarial da Robert Half foi consultado e descartado, porque a versão disponível (2027) não traz analista de processos, de sistemas nem de negócios.
- **Verificação:** a proposta foi compilada com pdflatex (TinyTeX) em 7 páginas, uma seção por página, e as somas da tabela de preço foram refeitas por script a partir das horas e taxas escritas no `.tex`.
- **Orientações da entrega:** o grupo compartilhou fotos do quadro de uma aula, sem data registrada. Elas confirmam a entrega em 01/12, a proposta de 7 páginas com cronograma, atividades e preço em "planilha de custo", o diário no GitHub e o documento de processo, atores e papéis em "3 págs impressas", o que completa o texto cortado no `Green4t.docx` (D02). Para esse documento, o quadro define processo como, de preferência, um BPMN do trabalho do grupo, atores como os integrantes reais e papéis como o que cada um faz no processo, lembrando que um papel pode ter mais de um ator e um ator pode ter mais de um papel. O quadro também recomenda estruturar prompts por objetivo, domínio, contexto, persona, atividades, definições, formato de saída e descrição da entrada, e auditar com mais de uma LLM usando a persona de auditor.
- **Decisões:** DEC-19 a DEC-22.
- **Uso de IA:** Claude (Anthropic), via Claude Code, na pesquisa dos salários, no cálculo da planilha, na redação da seção 6 e dos trechos novos, na compilação, na rastreabilidade de Laudon e nesta entrada.
- **Próximo passo:** revisão do grupo e merge do branch na `main`; documento de processo de 3 páginas.

<a id="d17"></a>
### D17: 30/11/2026, documento de processo, atores e papéis e BPMN do grupo

- **Data do fato:** 30/11/2026.
- **Commit:** `8318362`, de Gustavo, no branch `documento-processo`, criado a partir de `proposta-secao6-dimensoes`. O prompt de auditoria e esta v5 do diário entram no commit seguinte do mesmo branch.
- **Participantes:** Gustavo.
- **O que foi feito:**
  - [documento de processo, atores e papéis](../../process_docs/processo.pdf), em 3 páginas e no mesmo estilo da proposta, com as etapas do trabalho e suas datas, a organização pelo repositório e pelo diário, o uso de LLMs e a auditoria, o BPMN numa página deitada, a tabela de papéis e a matriz ator × papel;
  - [BPMN do grupo](diagramas/consultoria-grupo.bpmn) redesenhado como o processo realizado, com seis raias de papel (coordenação e revisão interna, análise organizacional, análise de processos, análise de SI, revisão cruzada, e redação e apresentação), duas decisões (AS-IS validado e aprovação do grupo), atividades em paralelo e o repositório como armazenamento de dados. A versão de 16/11, com uma raia por integrante, continua no histórico (`0b561b4`);
  - o BPMN foi renderizado com o bpmn-js 18.33.1 no Edge, sem janela, importou sem avisos e gerou o [SVG](diagramas/consultoria-grupo.svg) e o PDF vetorial usado no documento;
  - [prompt de auditoria externa](../../PROMPT_AUDITORIA_EXTERNA.md) para o Gemini, na estrutura recomendada em aula;
  - os READMEs passaram a apontar para os dois PDFs, o link quebrado do Mermaid do grupo saiu e o fluxograma de 27/10 ficou marcado como o plano original.
- **Decisões:** DEC-23 a DEC-25.
- **Uso de IA:** Claude (Anthropic), via Claude Code, no BPMN, no documento, no prompt de auditoria e nesta entrada.
- **Próximo passo:** rodar a auditoria no Gemini e registrar os achados; revisão do grupo e merge dos dois branches na `main`, primeiro `proposta-secao6-dimensoes` e depois `documento-processo`.

<a id="papeis"></a>
## Evolução dos papéis do grupo

| Integrante | Aula 9, slide 4 (D03) | README, 27/10 (D04) | Proposta SIG, slide 5 (D05) | BPMN do grupo, 16/11 (D12) | Documento de processo, 30/11 (D17) |
|---|---|---|---|---|---|
| Gustavo Hess | Discussão do problema e validação das fontes | Coordenação e validação | Coordenação e auditoria interna | Coordenação e revisão interna: escopo, consolidação das evidências, decisão sobre o diagnóstico, auditoria e aprovação | Coordenação e revisão interna (principal), revisão cruzada, redação e apresentação |
| Igor Pontes Tresolavy | Pesquisa e coleta de informações sobre o problema | Requisitos e soluções | Consultoria de SI: alternativas, requisitos e avaliação | Análise de SI: requisitos | Análise de SI (principal), revisão cruzada, redação e apresentação |
| Mariana Dutra | Contexto da empresa | Contexto organizacional | Análise organizacional | Análise organizacional: contexto | Análise organizacional (principal), revisão cruzada, redação e apresentação |
| Vinicius Viana | Entendimento detalhado do problema | Análise de processos | Análise de processos | Análise de processos: relatos e BPMNs | Análise de processos (principal), revisão cruzada, redação e apresentação |
| Todos | Modelagem e escrita preliminar | Integração e entrega | — | Laudon, solução, cronograma e orçamento, correções e entrega | Revisão cruzada, redação e apresentação |

Essa é a divisão planejada em cada momento. Pelo histórico, os commits até 08/11 e os de 16 e 17/11 são de Vinicius, e os de 15/11 são de Gustavo; o autor do commit não indica, sozinho, quem produziu o conteúdo.

<a id="decisoes"></a>
## Decisões

| ID | Data | Decisão | Motivo | Fonte |
|---|---|---|---|---|
| DEC-01 | 20/10/2026 | Propor um módulo FSM offline-first para a documentação em campo | Excel pesado, conversão manual para PDF e app anterior dependente de internet | D02 |
| DEC-02 | 20/10/2026 | Recorte em manutenções preventivas e corretivas | Delimitação do trabalho acadêmico | D02 |
| DEC-03 | 20/10/2026 | Não substituir Salesforce, PGI ou DCIM, nem monitorar a infraestrutura | Foco no subsistema de documentação | D02, D03 |
| DEC-04 | até 08/11/2026 | Entregar uma recomendação organizacional e de SI, sem desenvolver software | Enquadramento da consultoria | D05 |
| DEC-05 | até 08/11/2026 | Funcionamento offline e desempenho como critérios de aceitação | Ponto crítico do fluxo proposto | D05 |
| DEC-06 | 04/11/2026 | Dar por concluída a validação da análise AS-IS | Relato sobre a planilha com várias abas | D07 |
| DEC-07 | 08/11/2026 | Separar relato, fato público, hipótese e proposta; chamar o processo atual de "AS-IS relatado" | Não apresentar relato como procedimento oficial | D08 |
| DEC-08 | 08/11/2026 | BPMN 2.0 em XML como fonte formal e Mermaid como prévia; sem protótipo, simulação ou redes de Petri | Escopo de consultoria e modelagem BPMN | D08 |
| DEC-09 | 08/11/2026 | Remover as prévias SVG | Não registrado | D10 |
| DEC-10 | desde 20/10/2026 | Não publicar nomes de informantes, clientes ou dados operacionais | Confidencialidade | D02 |
| DEC-11 | até 16/11/2026 | Recomendar uma aplicação própria de escopo limitado, comparada com planilhas melhoradas e com FSM de mercado | Requisito offline e integração ao fluxo; a escolha não prova superioridade técnica | D12 |
| DEC-12 | até 16/11/2026 | Primeira versão recebe atendimentos já programados, mantém revisão humana e entrega por download e canal externo; sem assinaturas, envio automático ou portal | Manter o escopo inicial pequeno e verificável | D12 |
| DEC-13 | até 16/11/2026 | Tablet Android, interface web e nuvem sem fornecedor definido; dimensionamento deixado para levantamento | Não há dados reais de volume, dispositivos ou infraestrutura | D12 |
| DEC-14 | até 16/11/2026 | Avaliar o investimento pela matriz de portfólio de Laudon & Laudon, sem fixar quadrante | Falta base para classificar benefício e risco como altos ou baixos | D12 |
| DEC-15 | até 16/11/2026 | Piloto planejado em uma área de manutenção, com checklist representativo, sem execução | Adoção gradual; não haverá piloto nesta entrega | D12 |
| DEC-16 | até 17/11/2026 | Desenvolvimento da solução estimado em 12 semanas relativas, com piloto em S11 e decisão de expansão em S12 | Sequência dos requisitos RF01 a RF06 | D13 |
| DEC-17 | 29/11/2026 | Abrir a proposta com aviso de exercício didático, sem dados internos e sem oferta comercial | Deixar claro o caráter acadêmico a quem ler o PDF | D15 |
| DEC-18 | 29/11/2026 | Na seção 7, separar a contratação da consultoria da implantação da aplicação e não fixar o nível de risco | Coerência com DEC-14 e falta de linha de base | D15 |
| DEC-19 | 30/11/2026 | Organizar a proposta por gestão (seção 3), organização (seção 4) e tecnologia (seção 5), mantendo as sete seções, uma por página | Pedido do grupo de focar a proposta nas três dimensões sem desmontar a estrutura existente | D16 |
| DEC-20 | 30/11/2026 | Calcular o preço por horas × taxa de venda, com salários do Portal Salário, fator de encargos de 1,70, overhead de 30%, margem de 20%, contingência de 10% e tributos de 15%, e deslocamento reembolsável | Método explícito e fonte pública, sem inventar valores de mercado | D16 |
| DEC-21 | 30/11/2026 | Usar na proposta uma tabela das três dimensões em vez da figura de Laudon, que fica no repositório | Na largura da página, o texto do diagrama ficaria com cerca de 5 pt | D16 |
| DEC-22 | 30/11/2026 | Não incluir o Gantt de 12 semanas como figura e citá-lo na seção 6 como referência para a decisão posterior | Ele cobre o desenvolvimento, não a consultoria, e não cabia na página | D16 |
| DEC-23 | 30/11/2026 | Redesenhar o BPMN do grupo como o processo realizado, com raias por papel e o repositório como armazenamento de dados | Mostrar papel com mais de um ator e ator com mais de um papel, como pede o enunciado | D17 |
| DEC-24 | 30/11/2026 | Apresentar no documento de processo a divisão de papéis declarada pelo grupo, com um papel principal por integrante e revisão cruzada e redação compartilhadas por todos | Divisão equilibrada do trabalho, coerente com os papéis definidos desde 27/10 | D17 |
| DEC-25 | 30/11/2026 | Fazer a auditoria externa com o Gemini, usando o prompt versionado em `PROMPT_AUDITORIA_EXTERNA.md` | Usar mais de uma LLM na auditoria, como recomendado em aula | D17 |

<a id="uso-ia"></a>
## Uso de IA

| Quando | Ferramenta | Para quê | Onde aparece |
|---|---|---|---|
| até a Aula 9 | LLM identificado como "GPT-6" nos slides | Coleta de dados sobre a empresa, pesquisa de mercado e formatação dos slides | Aula 9 e Proposta SIG, slide 7 (prompt #1 abaixo) |
| 03/11/2026 | Codex | Revisão das referências e atualização de evidências, tarefas, critérios e rastreabilidade | D06 |
| até 08/11/2026 | Codex, guiado pelo prompt mestre | Catálogo de tarefas, padrões de workflow, critérios de aceitação | D08, D09; notas "Obs." nos documentos |
| até 16/11/2026 | Codex, guiado pelo prompt mestre | Rascunho da proposta, BPMNs refeitos, BPMN do grupo, análise de risco | D12; [`PROMPT_CODEX_GREEN4T_BPMN.md`](../../PROMPT_CODEX_GREEN4T_BPMN.md) |
| 15/11 e 21/11/2026 | Claude (Anthropic), via Claude Code | Reestruturação e atualização deste diário | D11, D14 |
| até 29/11/2026 | Não identificada no arquivo | Redação da seção 7 a partir de um prompt estruturado | D15; [`PROMPT_BENEFICIOS_RISCOS_DECISAO.md`](../../PROMPT_BENEFICIOS_RISCOS_DECISAO.md) |
| 29 e 30/11/2026 | Claude (Anthropic), via Claude Code | Pesquisa dos salários de referência, planilha de custo, seção 6, reorganização da proposta, compilação, rastreabilidade de Laudon e v4 deste diário | D16 |
| 30/11/2026 | Claude (Anthropic), via Claude Code | BPMN do grupo, documento de processo, atores e papéis, prompt de auditoria externa e v5 deste diário | D17; [`PROMPT_AUDITORIA_EXTERNA.md`](../../PROMPT_AUDITORIA_EXTERNA.md) |

<details>
<summary>Prompt #1, como aparece no slide 7 das apresentações</summary>

> Analise a green4T, empresa de engenharia e manutenção de data centers, sob a perspectiva de Sistemas de Informação Gerenciais (Laudon & Laudon). Considere os desafios relatados no registro técnico das manutenções: planilhas Excel pesadas, travamentos, elaboração manual de relatórios e falta de internet nos locais de atendimento. Proponha um sistema de Field Service Management (FSM) leve, com funcionamento offline, preenchimento técnico digital, anexação de fotos e geração automática de relatórios, relacionando a solução às dimensões de Gestão, Organização e Tecnologia.

</details>

O prompt mestre completo, incluindo o prompt de auditoria por uma segunda LLM (seção 11), está em [`PROMPT_CODEX_GREEN4T_BPMN.md`](../../PROMPT_CODEX_GREEN4T_BPMN.md).

<a id="fontes"></a>
## Fontes consultadas

| Fonte | Onde foi usada | Acesso |
|---|---|---|
| GREEN4T. Sobre nós. <https://www.green4t.com/sobre-nos/> | Pré-projeto | 20/10/2026 |
| GREEN4T. Manutenção de Data Center — Ongoing. <https://www.green4t.com/servicos/operacao-e-manutencao/manutencao-de-data-center-ongoing/> | Pré-projeto | 20/10/2026 |
| GREEN4T. Operação e manutenção. <https://www.green4t.com/servicos/operacao-e-manutencao/> | Aula 9, slide 6 | não indicado |
| GREEN4T. Vaga Analista de Inteligência de Mercado — CRM Salesforce. <https://green4t.gupy.io/jobs/12495874> | Pré-projeto | out/2026; pode sair do ar |
| GREEN4T. Política de Privacidade Externa, rev. 03 (2025). <https://www.green4t.com/wp-content/uploads/2026/02/PL.00.32.03-Politica-de-Privacidade-Externa_green4T.pdf> | Pré-projeto | não indicado |
| Publicação no LinkedIn sobre Ongoing/PGI. <https://www.linkedin.com/posts/ongoing-pgi-ia-ugcPost-7513953288673964032-QLdu/> | Pré-projeto; Aula 9, slide 6 | não indicado |
| DCD Brasil; IT Forum | Aula 9, slide 2 (números de porte) | citados sem URL |
| LAUDON, K. C.; LAUDON, J. P. *Sistemas de Informação Gerenciais*. 17. ed. São Paulo: Pearson, 2022 | Referencial do projeto; Figura 14.2 em [riscos e decisão](riscos-e-decisao.md); seção 1.2 da proposta e [rastreabilidade](laudon-rastreabilidade.md) | bibliografia da disciplina |
| Portal Salário (salario.com.br), páginas das ocupações CBO 1425-20, 2124-05 e 2521-05, com dados do Novo CAGED atualizados em novembro de 2026 | Seção 6 da proposta; [planilha de custo](../../consulting_docs/planilha_custos.csv), que traz os links de cada página | 29/11/2026 |
| Robert Half, Guia Salarial 2027, páginas de tecnologia e engenharia | Consultado para a seção 6 e descartado (D16) | 29/11/2026 |
| Cronograma de PCS3869, 2026 | Datas das aulas e da entrega | não versionado |
| LINFO2382: slides (2025) e relatório-modelo (2025) | Método de workflow, tarefas e padrões | citados no [índice de referências](../../references/README.md), mas não versionados |
| Relatos de ex-colaboradores e de funcionário | D01, D07 | material não público |

<a id="pendencias"></a>
## Pendências em 30/11/2026

**Proposta (entrega em 01/12):**
- Revisar em grupo a seção 6 (horas por atividade, taxas e premissas de encargos, overhead, margem, contingência e tributos) e a organização por gestão, organização e tecnologia, no branch `proposta-secao6-dimensoes`, e fazer o merge na `main`.
- Ajustar no diagrama de Laudon as três frases apontadas na [rastreabilidade](laudon-rastreabilidade.md#pontos-do-diagrama-que-vão-além-das-evidências) e exportar o PNG em escala maior.

**Outros entregáveis:**
- Revisar em grupo o [documento de processo, atores e papéis](../../process_docs/processo.pdf), no branch `documento-processo`, e fazer o merge depois do branch da proposta.
- Rodar a auditoria externa no Gemini com o [prompt de auditoria](../../PROMPT_AUDITORIA_EXTERNA.md) e registrar cada achado como aceito, rejeitado ou pendente.
- Dar ao professor acesso ao repositório, que é privado.

**Repositório:**
- Link quebrado: os arquivos LINFO2382, citados em `references/README.md`.
- O catálogo de tarefas, a RACI, a análise TO-BE e o Mermaid TO-BE, de 08/11, ainda dizem que a coordenação cria e atribui o atendimento, enquanto a proposta e o BPMN TO-BE, desde 16/11, tratam o atendimento como importado já programado.
- Abrir os BPMNs AS-IS e TO-BE no Camunda Modeler ou no bpmn.io e conferir o layout. O XML já foi validado (D14), e o BPMN do grupo foi renderizado e conferido em D17, mas os outros dois ninguém conferiu visualmente.

**Diário:**
- Confirmar a data de D03, o dia de D05, quem participou de D07 e quem produziu o conteúdo de D08 a D10 e D12.

**Levantamento (seguem sem resposta):**
- Q01 a Q04: quem programa, atribui e encerra a visita; se e como os relatórios são revisados; se a OS tem vínculo com algum sistema; se retrabalho e atraso são frequentes.
- Estrutura das abas e dos checklists, caso haja acesso autorizado à planilha.
- Conferir em fonte primária as informações públicas sobre PGI, DCIM/COR, Salesforce e os números de porte da empresa.

## Como registrar novas entradas

Uma entrada por atividade ou decisão relevante, em ordem cronológica, escrita de preferência no mesmo dia. Cite o commit e os documentos e atualize a tabela da [linha do tempo](#linha-do-tempo).

<details>
<summary>Modelo de entrada</summary>

```markdown
<a id="d18"></a>
### D18: DD/MM/AAAA, título curto

- **Data do fato:** DD/MM/AAAA
- **Commit:** `xxxxxxx` (DD/MM/AAAA)
- **Participantes:**
- **O que foi feito:**
- **Decisões:**
- **Evidências e artefatos:**
- **Uso de IA:** ferramenta e finalidade, ou "não houve"
- **Observação:**
- **Próximo passo:**
```

</details>

## Histórico deste documento

| Versão | Data | Autor | Alteração |
|---|---|---|---|
| v1 | 08/11/2026 | Vinicius Viana (`ef9dbc2`) | Primeira versão, em tabela, com 7 registros; removida do repositório em `0b561b4`, disponível no histórico |
| v2 | 15/11/2026 | Gustavo Hess (`700b91e`) | Separação entre data do fato e data do commit, 11 entradas detalhadas, papéis, decisões, uso de IA, fontes e pendências |
| v3 | 21/11/2026 | Gustavo Hess (`9a9f407`) | Entradas D12 a D14 (proposta, BPMNs refeitos, risco, cronograma), decisões DEC-11 a DEC-16, pendências atualizadas e texto revisado |
| v4 | 30/11/2026 | Gustavo Hess (`78d64ee`) | Entradas D15 e D16 (seção 7, diagrama de Laudon, seção 6 e proposta por dimensões), decisões DEC-17 a DEC-22, orientações do quadro da aula, fontes de salário e pendências atualizadas |
| v5 | 30/11/2026 | Gustavo Hess | Entrada D17 (documento de processo, atores e papéis e BPMN do grupo), decisões DEC-23 a DEC-25, coluna do documento de processo na evolução dos papéis e pendências atualizadas |
