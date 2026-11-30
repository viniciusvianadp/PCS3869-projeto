# Livro diário do projeto

Projeto final de PCS3869, Sistemas de Informação para Engenharia (2026), do grupo formado por Gustavo Hess, Igor Pontes Tresolavy, Mariana Dutra e Vinicius Viana. O tema é a documentação técnica das manutenções da green4T em data centers, tratada como uma proposta de consultoria em SIG. Os documentos são entregues em 01/12/2026, dia das apresentações do projeto final, e a disciplina termina com a apresentação final em 08/12/2026. O projeto vale 30% da média, com 0,2 para o texto e 0,1 para a apresentação.

Versão v10, de 30/11/2026.

O diário registra o que o grupo fez, quando fez e o que decidiu. As primeiras entradas foram escritas depois dos fatos, a partir das apresentações, dos documentos e do histórico de commits, e por isso algumas datas aparecem como intervalo; a partir de D12 o registro acompanha o trabalho mais de perto.

## Como ler

Cada entrada começa com duas datas, a do fato, quando a atividade aconteceu, e a do commit, quando o material entrou no GitHub, seguidas dos participantes e das evidências quando a fonte os indica. As duas datas nem sempre coincidem, e boa parte do material de outubro e do começo de novembro só foi versionada em 08/11. Depois desse cabeçalho, o texto conta o que foi feito e o que se decidiu.

As datas das aulas vêm do cronograma oficial da disciplina (`Cronograma.pdf`, que não está no repositório), e os códigos E, H, Q e P remetem à tabela de [evidências e hipóteses](evidencia-e-hipoteses.md). Informantes externos aparecem só como "ex-colaborador" ou "funcionário", e o diário não registra nomes, contatos, clientes nem dados operacionais (DEC-10).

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
    30/11/2026 : Seção 6 e proposta por gestão, organização e tecnologia : Documento de processo e BPMN do grupo : Livro diário v6 : Auditoria externa com o Gemini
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
| [D17](#d17) | 30/11/2026 | 30/11 (`8318362`, `6ab1a4b`, branch) | Documento de processo, atores e papéis e BPMN do grupo redesenhado |
| [D18](#d18) | 30/11/2026 | 30/11 (`e8be147`, branch) | Revisão do livro diário para a entrega |
| [D19](#d19) | 30/11/2026 | 30/11 (`b229012`, branch) | Auditoria externa com o Gemini e correções |
| [D20](#d20) | 30/11/2026 | 30/11 (branch) | Revisão geral para a impressão |
| [D21](#d21) | 30/11/2026 | 30/11 (`4afc6bc`, branch) | Ajuste do diagrama de Laudon e identificação do modelo usado na seção 7 |

## Entradas

<a id="d01"></a>
### D01: 20/10/2026, relatos de ex-colaboradores

Data do fato: 20/10/2026, mensagens entre 09:40 e 11:21. Commit: 08/11/2026 (`ef9dbc2`), junto com `references/Green4t.docx`. Participantes: um ex-colaborador da green4T e Igor, que fez uma pergunta de acompanhamento na conversa. Evidências: E01, E02, E03, E05, E07 e E13.

O pré-projeto fala em relatos de dois ex-colaboradores, e nesta conversa um deles conta que, no tempo em que trabalhou na empresa, tudo era registrado em planilhas Excel, que depois precisavam ser convertidas em PDF para enviar aos clientes. As planilhas ficavam pesadas e travavam ("o PC não ajudava muito"), e os registros eram divididos por área:

- elétrica: tensão, corrente e potência dos painéis; estado de painéis, disjuntores e cabeamento; geradores e teste manual;
- automação: sensores de temperatura, umidade e vazamento; sistema de incêndio; monitoramento remoto;
- climatização: máquinas de ar-condicionado, testes e limpeza;
- edificação: estrutura e teste de estanqueidade da sala.

O próprio informante sugeriu "um app para gerar relatórios, com opção de anexar fotos", mas fala de um tempo passado ("pelo menos quando eu trabalhava lá"), e o relato não descreve o processo atual. A falha do aplicativo que exigia internet e a informação de que a empresa ainda buscava alternativas não aparecem neste trecho da conversa e vêm da síntese do pré-projeto (D02).

<a id="d02"></a>
### D02: 20/10/2026, pré-projeto revisado e orientações da entrega

Data do fato: 20/10/2026, a data da "versão revisada" no cabeçalho do documento, que pelo cronograma foi a aula "Aplicações II: Apresentações Grupos". Commit: 08/11/2026 (`ef9dbc2`), em `references/Green4t.docx`. Evidências: E04, E08, E14, E15 e P07.

O pré-projeto "green4T | Otimização da documentação técnica das manutenções em data centers" traz síntese executiva, contexto da empresa e dos sistemas citados (PGI, COR e Salesforce e, de forma informal, "SAP", Grafana e uma ferramenta de coleta não identificada), tabela de evidências, recorte do subsistema, diagrama de Laudon & Laudon, proposta de FSM offline-first, requisitos não funcionais com testes de aceitação, indicadores, pergunta de pesquisa, plano de levantamento e limitações.

Foi nele que o grupo decidiu propor um módulo de Field Service Management (FSM) offline-first, com formulários leves, fotos e relatório gerado automaticamente, e concentrar o estudo nas manutenções preventivas e corretivas (P07). Ficaram fora do escopo a substituição de Salesforce e PGI, o monitoramento em tempo real da infraestrutura e a implantação de um novo DCIM (DEC-01 a DEC-03). O grupo também decidiu não tratar como fato o esquecimento de medições, a duplicidade ou o descumprimento de SLA e manter o foco no tempo, no desempenho, na conectividade e no esforço para produzir os relatórios. Os campos de RAT/OS listados no início do documento são sugestões para o levantamento, e não o formulário que a empresa usa (E14).

As orientações da entrega, anotadas no fim do documento, pedem entrega em 1º de dezembro, uma proposta de consultoria com 7 páginas, o livro diário do grupo no GitHub (prompts, apresentações e fontes consultadas), com a granularidade que o grupo escolher, e um documento "Processo utilizado / Atores / Papéis (3 páginas…", cujo texto está cortado no próprio arquivo. O passo seguinte era levantar com um funcionário atual as planilhas em uso, o tamanho de um relatório típico, os dispositivos, a conectividade, onde ficam os dados e quem revisa os relatórios.

<a id="d03"></a>
### D03: 27/10/2026, apresentação preliminar (Aula 9)

Data do fato: 27/10/2026. Commit: 08/11/2026 (`ef9dbc2`), em `references/Aula 9 - Apresentação preliminar do projeto.pptx`. Participantes: os quatro integrantes. Evidências: E09, E10, E11, E12, H07 e H08.

O arquivo não tem data, e chegamos a 27/10 contando as aulas do cronograma a partir de 01/09, com a Prova I incluída, o que faz da apresentação a 9ª aula, "Aplicações III: Apresentações Grupos". A data bate com as notas do slide 3, que citam o relato de 20/10, e com a criação do repositório na mesma manhã.

A apresentação, "Green4T: do preenchimento técnico à informação confiável", mostrou o contexto e o porte da empresa com números do próprio site (slide 2), a dor nas quatro áreas e possíveis efeitos gerenciais, como retrabalho na revisão, pouca rastreabilidade e atraso do relatório (slide 3), a proposta de FSM móvel, a organização do grupo (slide 4) e as fontes e o uso de LLM (slides 5 a 7). O slide 4 dividia o trabalho em quatro etapas e dava como feita a primeira, pesquisa do problema e escopo, como em andamento a segunda, levantamento de soluções, e como a fazer a terceira, detalhamento da solução e diagrama, e a quarta, documentação.

Nas notas do slide 3, a pergunta de pesquisa é como um subsistema FSM centrado no preenchimento técnico pode melhorar a coordenação, a confiabilidade das informações e o acompanhamento dos serviços, apoiando a continuidade dos data centers, sem que o projeto substitua PGI, DCIM ou monitoramento. O mesmo slide avisa que as hipóteses seriam validadas em entrevista antes de fecharmos a solução, e ficou como próximo passo uma entrevista com um contato interno sobre o sistema de preenchimento, as validações, o retrabalho, o uso offline e as métricas. Os números de porte (500+ data centers, 60 mil+ atendimentos por ano e 700+ técnicos) são autodeclarados e não foram conferidos em fonte primária (E10).

<a id="d04"></a>
### D04: 27/10/2026, criação do repositório e processo preliminar

Data do fato e commits: 27/10/2026, `787f488` às 08:41 ("initial commit") e `866dbe7` às 08:59 ("docs: add initial process definition"), os dois de Vinicius.

Nessa manhã foi criado o repositório `PCS3869-projeto`, e o `README.md` recebeu um fluxograma Mermaid do processo de trabalho do grupo, com uma raia por integrante e uma da equipe toda. O fluxo vai da definição do problema à entrega, passando por contexto da empresa, coleta de relatos e AS-IS, a decisão "problema suficientemente validado?", diagnóstico, pesquisa de soluções e requisitos do FSM, TO-BE, Laudon & Laudon, proposta, documentação, auditoria e a decisão "projeto atende aos requisitos?".

O grupo decidiu usar o GitHub como base do projeto e deixar os papéis explícitos nas raias (ver [papéis](#papeis)). O fluxograma é um plano de trabalho, e não um registro do que já tinha sido feito, e a versão em BPMN desse processo só entrou no repositório em 16/11 (D12).

<a id="d05"></a>
### D05: entre 01/11 e 08/11/2026, apresentação "Proposta de Consultoria SIG"

Data do fato: entre 01/11 e 08/11/2026. Commit: 08/11/2026 (`ef9dbc2`), em `references/green4T_Proposta_Consultoria_SIG.pptx`. Participantes: os quatro integrantes. Evidências: E04, E09 e E11.

O slide 1 diz apenas "Novembro de 2026", e os metadados do arquivo indicam 03/11/2026, com autoria "Equipe PCS3869". Como o cronograma não prevê apresentação de grupos em novembro (03/11 foi a aula "Aspectos Gerenciais I"), não sabemos se o material chegou a ser apresentado em aula.

A apresentação se chama "Atualizações: retomada do problema e definição preliminar do fluxo", e o slide 2 traz o diagnóstico nas quatro áreas e três dores relatadas, que são as planilhas pesadas, a conversão para PDF e a falta de internet no subsolo, motivo do abandono do app online. Depois vêm o enquadramento da consultoria (slide 3), um fluxo preliminar em cinco passos, com preparo, preenchimento offline, persistência local, sincronização e geração do relatório (slide 4), e os papéis do grupo (slide 5).

Daqui saíram a decisão de entregar uma recomendação organizacional e de SI, sem desenvolver o software (DEC-04), o recorte do SI em CRM operacional → aplicação especializada FSM → módulo de preenchimento técnico offline e emissão automática de relatórios, e a decisão de tratar o funcionamento sem rede e o desempenho como critérios de aceitação, e não só como funcionalidades desejáveis (DEC-05). As notas do slide 6 repetem o andamento da Aula 9 ("1 feita; 2 em processo") e não devem ser lidas como a situação de novembro.

<a id="d06"></a>
### D06: 03/11/2026, revisão documental com Codex

Data do fato: 03/11/2026, segundo a v1 deste diário. Commit: os documentos resultantes entraram em 08/11/2026 (`ef9dbc2`).

Numa sessão de apoio documental com o Codex, foram revisados os materiais de referência e atualizadas a classificação das evidências, as tarefas por especialidade, os critérios de aceitação e a rastreabilidade. A revisão humana do material gerado ficou pendente.

<a id="d07"></a>
### D07: 04/11/2026, conversa com funcionário sobre a planilha

Data do fato: 04/11/2026. Commit: 08/11/2026 (`ef9dbc2`), como E16. Participantes: um funcionário da green4T e um integrante do grupo, que a fonte não identifica.

O integrante repassou ao grupo que a planilha de manutenção tem várias abas, cada uma com informações sobre os campos analisados, incluindo especialidades como elétrica e climatização, e com isso o grupo deu por concluída a etapa de validação da análise AS-IS (DEC-06). A validação foi do AS-IS relatado, no limite do que os informantes podiam confirmar, e o que ficou sem resposta passou, na proposta, para o diagnóstico, que é o primeiro serviço oferecido (seção 2.1).

A conversa foi geral, e não sabemos o nome nem a quantidade das abas, os campos, o que é obrigatório, a ordem de preenchimento ou as validações, nem se cada aba corresponde a uma única especialidade. Concluir essa etapa do projeto também não faz do relato um procedimento oficial da empresa, e as perguntas Q01 a Q04 (quem programa e atribui a visita, quem revisa o relatório, se a OS tem vínculo com algum sistema e se retrabalho e atraso são recorrentes) seguem sem resposta registrada.

<a id="d08"></a>
### D08: até 08/11/2026, análise AS-IS e documentos de apoio

Data do fato: até 08/11/2026. Commit: `ef9dbc2`, em 08/11/2026 às 11:09 ("docs(reviewed): add AS-IS representation"), de Vinicius, com 16 arquivos.

O commit trouxe a análise do processo atual e os documentos de apoio:

- análise: [evidências e hipóteses](evidencia-e-hipoteses.md) (E01–E16, H01–H09, Q01–Q04, P01–P07 e a rastreabilidade com o método da LINFO2382), [catálogo de tarefas](catalogo-tarefas.md) (A01–A09), [atores e papéis](atores-papeis.md) com RACI, [análise AS-IS](as-is-analise.md), [padrões de workflow](padroes-workflow.md), [validação e auditoria](validacao-e-auditoria.md) e a v1 deste diário;
- diagramas: AS-IS em BPMN 2.0 com BPMN DI, prévia Mermaid e SVG;
- referências: o docx e as duas apresentações, com um [índice](../../references/README.md);
- índices: `README.md` e `docs/processos/README.md`.

Nessa etapa o grupo decidiu separar sempre relato, fato público, hipótese e proposta e chamar o processo atual de "AS-IS relatado" (DEC-07), tratar o BPMN em XML como fonte formal e o Mermaid só como prévia, não fazer protótipo, simulação nem análise com redes de Petri, já que o escopo é consultoria e modelagem BPMN (DEC-08), e não desenhar integrações corporativas atuais nem tratar a revisão e o aceite do cliente como fato.

Os documentos indicam o uso de um agente de IA, nas notas "Obs." do catálogo e dos padrões, guiado por um "prompt mestre" que só foi versionado em 16/11 (D12). O prefixo `docs(reviewed)` sugere revisão antes do commit, mas não há registro de quem revisou.

<a id="d09"></a>
### D09: até 08/11/2026, análise TO-BE e comparação

Data do fato: até 08/11/2026. Commit: `c9c9412`, em 08/11/2026 às 12:12 ("docs(reviewed): add TO-BE analysis"), de Vinicius.

Entraram a [análise TO-BE](to-be-analise.md), com um fluxo offline-first em sete passos, exceções, critérios de aceitação e indicadores candidatos, e a [comparação AS-IS × TO-BE](comparacao-as-is-to-be.md) por etapa, com a mudança organizacional, o requisito tecnológico e o indicador de cada uma. Ficou decidido que um item só sai da fila de sincronização depois do recibo do servidor, que o reenvio é idempotente, que um conflito tem resolução explícita, que o PDF é gerado a partir dos dados sincronizados e que a revisão e o envio entram como governança proposta.

Os critérios de aceitação foram sugeridos pelo agente de IA e mantidos como insumo da proposta, como diz uma nota no próprio documento. O TO-BE é proposta e não algo implantado, e metas numéricas só depois de medir uma linha de base.

<a id="d10"></a>
### D10: até 08/11/2026, diagramas TO-BE

Data do fato: até 08/11/2026. Commit: `645a570`, em 08/11/2026 às 13:12 ("docs(reviewed): add TO-BE diagrams"), de Vinicius.

Entrou o BPMN TO-BE, com cinco raias (Coordenação, Técnico de campo, Aplicativo FSM proposto, Revisão/gestão proposta e Cliente), e o Mermaid correspondente. O mesmo commit removeu o SVG do AS-IS e a coluna de SVG do índice de diagramas, e os diagramas ficaram só em BPMN e Mermaid (DEC-09), sem registro do motivo.

<a id="d11"></a>
### D11: 15/11/2026, revisão do repositório e livro diário v2

Data do fato e commits: 15/11/2026, `700b91e` e `70b634a` às 23:21, de Gustavo.

Gustavo leu todo o repositório, as referências e o histórico de commits e reestruturou o diário, separando a data do fato da data do commit e acrescentando entradas detalhadas, a evolução dos papéis, as decisões, o registro de uso de IA, as fontes e as pendências. A v1 foi guardada em `docs/processos/old/`.

Em relação à v1, a Aula 9 deixou de aparecer ao mesmo tempo como "data não indicada" e "novembro/2026", porque pelo cronograma ela foi em 27/10/2026, e a intenção de manter o diário no GitHub passou a ser atribuída às anotações do `Green4t.docx`, e não às apresentações. O cronograma também confirmou a entrega em 01/12/2026, o nome da disciplina e a edição do Laudon & Laudon (17ª, 2022). O trabalho teve apoio do Claude (Anthropic), via Claude Code.

<a id="d12"></a>
### D12: até 16/11/2026, rascunho da proposta, BPMNs refeitos e análise de risco

Data do fato: até 16/11/2026. Commit: `0b561b4`, em 16/11/2026 às 14:44 ("docs: intial draft for the final documentation"), de Vinicius, com 12 arquivos.

Este commit trouxe o primeiro rascunho dos documentos finais:

- a proposta de consultoria (`consulting_docs/proposta.tex` e o PDF compilado), com sete seções, uma por página, das quais as cinco primeiras tratam de contexto e objetivo, dos quatro serviços (diagnóstico e requisitos, avaliação de alternativas, desenho da solução e do processo futuro, e planejamento do piloto), da comparação entre melhorar as planilhas, adotar um FSM de mercado e desenvolver uma aplicação própria, da especificação funcional com os requisitos RF01 a RF06 e da arquitetura física, enquanto as seções 6 (cronograma, atividades e preço) e 7 (benefícios, risco e decisão) tinham só o título;
- a arquitetura física (`arquitetura.dot` e `.png`), com um tablet Android com banco local, um ambiente central em nuvem (VM de aplicação, banco relacional gerenciado, armazenamento de objetos e backups), o computador da coordenação via navegador e um sistema de origem tratado só como fronteira de importação e exportação;
- o BPMN do processo do grupo (`consultoria-grupo.bpmn`), com uma raia por integrante e uma da equipe, pesquisas em paralelo, consolidação, a decisão "diagnóstico suficiente e validado?", Laudon e solução, BPMNs, cronograma e orçamento, auditoria e revisão cruzada, e a decisão "aprovado?";
- os BPMNs AS-IS e TO-BE refeitos, agora com pool separado para o cliente, troca de mensagem na entrega do relatório, raias que identificam o que é relato, hipótese ou proposta, e cores por raia; no TO-BE, o atendimento passou a ser importado já programado, e a tarefa final é baixar o PDF aprovado e enviá-lo por canal externo;
- [benefícios, risco e decisão](riscos-e-decisao.md), que aplica a matriz de portfólio de sistemas de Laudon & Laudon (Figura 14.2) sem posicionar o projeto num quadrante, por falta de base, e traz uma tabela de controles;
- o prompt mestre (`PROMPT_CODEX_GREEN4T_BPMN.md`), a especificação usada para orientar o Codex na modelagem, agora versionada.

O commit também apagou a pasta `docs/processos/old/`, com a v1 do diário, que continua acessível no histórico (`git show 700b91e:docs/processos/old/livro-diario.md`).

As seções 8.4 a 8.7 do prompt mestre registram as decisões desta etapa (DEC-11 a DEC-15). O trabalho é uma simulação acadêmica, sem contratação, sem desenvolvimento de software e sem piloto executado, e o foco é o ciclo completo de documentação, do registro em campo à entrega do relatório. Como direção, o grupo prefere uma aplicação própria com funcionamento offline, que é comparada com a melhoria das planilhas e com a adoção de um FSM. Na primeira versão, essa aplicação recebe atendimentos já programados e tem campos estruturados, medições, "não aplicável" e fotos opcionais por item, com revisão humana antes da liberação e download do PDF aprovado para envio por canal externo, sem assinaturas, envio automático ou portal do cliente. O piloto fica planejado em uma única área de manutenção, com um checklist representativo, e a arquitetura toma o tablet Android como referência, com interface web para coordenação e revisão, nuvem sem fornecedor definido e dimensionamento deixado para um levantamento posterior. Para o risco, vale a matriz de portfólio do livro, e não a análise por probabilidade e impacto.

O prompt mestre é dirigido ao Codex e diz que a `proposta.tex` foi redigida "por autorização posterior do grupo" para revisão dos integrantes, de modo que o rascunho da proposta e os BPMNs desta etapa tiveram apoio do Codex.

Na conferência de 21/11 (D14) ficaram três pontos para revisar na proposta. A seção 1 dizia que a lentidão "deve-se à existência de várias abas", mas nenhum relato faz essa ligação de causa (E02, E16) e a própria análise AS-IS evita afirmá-la; havia os erros de digitação "setnido", "especcificados", "impresa" e "tercceiro"; e as seções 6 e 7 estavam vazias. Os erros de digitação foram corrigidos em D15, a ligação de causa saiu em D16, a seção 7 entrou em D15 e a 6, em D16.

<a id="d13"></a>
### D13: até 17/11/2026, cronograma de desenvolvimento da solução

Data do fato: até 17/11/2026. Commit: `4deb0f5`, em 17/11/2026 às 10:33 ("docs: add proposal's schedule diagram"), de Vinicius.

Entrou `consulting_docs/cronograma_desenvolvimento_solucao.png`, um Gantt de 12 semanas relativas para desenvolver a aplicação proposta:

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

As semanas e as sobreposições são estimativas de planejamento, o piloto depende da aprovação nos testes e a expansão, da avaliação dos resultados. O cronograma da própria consultoria, com horas e preço, só foi feito em D16, e a seção 6 cita este Gantt como referência para a decisão posterior sem incluí-lo como figura (DEC-22).

<a id="d14"></a>
### D14: 21/11/2026, conferência do repositório e livro diário v3

Data do fato e commit: 21/11/2026 (`9a9f407`). Participantes: Gustavo.

Depois dos commits de 16 e 17/11, Gustavo conferiu todo o repositório e atualizou este diário com as entradas D12 a D14, as decisões e as pendências. Também validou o XML dos três BPMNs, que são todos bem formados, e o início e o fim do pool do cliente e o fluxo de mensagem da entrega passaram a ter informação de diagrama, o que resolve uma das pendências da v2. Na leitura dos arquivos e na redação, ele usou o Claude (Anthropic), via Claude Code.

<a id="d15"></a>
### D15: 29/11/2026, aviso, arquitetura, seção 7 e diagrama de Laudon

Data do fato e commits: 29/11/2026, todos de Mariana: `a281851` (21:16), `4cd2f31` (21:17, merge com a v3 deste diário), `3316af6` (21:33), `eb9b853` (23:09), `1d7d046` (23:34) e `7c6ea9d` (23:39).

A proposta ganhou no início um aviso de que é um exercício didático, baseado em informações públicas e relatos, sem dados internos e sem oferta comercial, e os erros de digitação apontados em D12 foram corrigidos. No diagrama de arquitetura, "sistema de origem" passou a "sistema legado". Entraram também a seção 7 da proposta, com a tabela que liga cada dor relatada à mudança proposta, ao benefício esperado e à forma de medir e com cinco riscos, cada um com controle e condição para avançar, o diagrama de Laudon & Laudon feito no draw.io (`docs/processos/diagramas/diagrama_laudon.svg` e `.png`) e o prompt usado para a seção 7 ([`PROMPT_BENEFICIOS_RISCOS_DECISAO.md`](../../PROMPT_BENEFICIOS_RISCOS_DECISAO.md)), que também fixa regras de estilo para o texto da proposta.

Às 23:15, Mariana listou no grupo o que faltava: o diagrama de Laudon, o livro diário, a seção 6, focar a proposta em gestão, organização e tecnologia e o documento de processo de 3 páginas.

As decisões desta entrada são DEC-17, o aviso de exercício didático, e DEC-18, pela qual a seção 7 separa a contratação da consultoria, que é a decisão atual, da implantação da aplicação, que fica para depois, e deixa o nível de risco para a avaliação de alternativas, coerente com DEC-14. O prompt da seção 7 está versionado, mas o arquivo não identifica a ferramenta usada.

<a id="d16"></a>
### D16: 29 e 30/11/2026, seção 6 e proposta organizada por gestão, organização e tecnologia

Data do fato: noite de 29/11 para 30/11/2026. Commits: `46cf114` e `b83d854`, de Gustavo, no branch `proposta-secao6-dimensoes`, ainda não integrado à `main`, com a v4 do diário no commit seguinte do mesmo branch (`78d64ee`). Participantes: Gustavo.

O branch recebeu:

- a seção 6 da proposta, com um cronograma de oito semanas organizado pelos quatro serviços e pelas entregas da seção 2 e uma planilha de custo com 484 horas, R$ 53.824,00 em serviços e preço total de R$ 69.654,59, números que saem de [`planilha_custos.csv`](../../consulting_docs/planilha_custos.csv);
- a organização da proposta pelas dimensões de Laudon, com uma tabela de gestão, organização e tecnologia na seção 1.2, a seção 3 como "Gestão: escolha da solução e escopo" (com a nova 3.3, sobre escopo e adoção gradual), a 4 como "Organização do trabalho e requisitos da aplicação" (com a nova 4.4, sobre a preparação das pessoas) e a 5 como "Tecnologia: arquitetura física proposta";
- correções na proposta: a seção 1 deixou de atribuir a lentidão às várias abas e de falar em "migração sem sucesso", as aspas retas deixaram de grudar na palavra seguinte, "green4t" virou "green4T" no aviso e a primeira coluna da tabela de alternativas deixou de esticar "Facilidade de uso";
- a [rastreabilidade a Laudon & Laudon](laudon-rastreabilidade.md), que resolve o link quebrado dos dois READMEs e registra três frases do diagrama que vão além das evidências.

A seção 7 ficou exatamente como estava no commit de Mariana.

Para o preço, a taxa de venda de cada papel é o salário médio × 1,70 ÷ 182 horas × 1,30 × 1,20, arredondada para reais. Os salários são as médias nacionais do Portal Salário, com dados do Novo CAGED atualizados em novembro de 2026: gerente de projetos de TI (CBO 1425-20, R$ 14.141,78) para coordenação e revisão, analista de sistemas (CBO 2124-05, R$ 8.464,59) para análise de SI, e analista de processos e consultor de organização, que dividem o CBO 2521-05 (R$ 5.085,21), para análise de processos e análise organizacional. O fator 1,70 é a razão entre o "custo para a empresa" e o salário que o próprio Portal Salário publica, as 182 horas vêm da jornada de 42 horas semanais das páginas, e o overhead de 30%, a margem de 20%, a contingência de 10% e os tributos de 15% são premissas de exercício. Também foi consultado o guia salarial da Robert Half, descartado porque a versão disponível (2027) não traz analista de processos, de sistemas nem de negócios.

A proposta foi compilada com pdflatex (TinyTeX) em 7 páginas, uma seção por página, e as somas da tabela de preço foram refeitas por script a partir das horas e taxas escritas no `.tex`.

O grupo também compartilhou fotos do quadro de uma aula, sem data registrada, que confirmam a entrega em 01/12, a proposta de 7 páginas com cronograma, atividades e preço em "planilha de custo", o diário no GitHub e o documento de processo, atores e papéis em "3 págs impressas", o que completa o texto cortado no `Green4t.docx` (D02). Para esse documento, o quadro define processo como, de preferência, um BPMN do trabalho do grupo, atores como os integrantes reais e papéis como o que cada um faz no processo, e lembra que um papel pode ter mais de um ator e um ator pode ter mais de um papel. O quadro também recomenda estruturar os prompts por objetivo, domínio, contexto, persona, atividades, definições, formato de saída e descrição da entrada, e auditar com mais de uma LLM usando a persona de auditor.

As decisões desta entrada são DEC-19 a DEC-22. Na pesquisa dos salários, no cálculo da planilha, na redação da seção 6 e dos trechos novos, na compilação, na rastreabilidade de Laudon e na v4 do diário, Gustavo usou o Claude (Anthropic), via Claude Code. Faltavam então a revisão do grupo, o merge do branch na `main` e o documento de processo de 3 páginas.

<a id="d17"></a>
### D17: 30/11/2026, documento de processo, atores e papéis e BPMN do grupo

Data do fato: 30/11/2026. Commits: `8318362`, de Gustavo, no branch `documento-processo`, criado a partir de `proposta-secao6-dimensoes`, e `6ab1a4b`, com o prompt de auditoria e a v5 do diário. Participantes: Gustavo.

Entraram no branch:

- o [documento de processo, atores e papéis](../../process_docs/processo.pdf), em 3 páginas e no mesmo estilo da proposta, com as etapas do trabalho e suas datas, a organização pelo repositório e pelo diário, o uso de LLMs e a auditoria, o BPMN numa página deitada, a tabela de papéis e a matriz ator × papel;
- o [BPMN do grupo](diagramas/consultoria-grupo.bpmn) redesenhado como o processo realizado, com seis raias de papel (coordenação e revisão interna, análise organizacional, análise de processos, análise de SI, revisão cruzada, e redação e apresentação), duas decisões (AS-IS validado e aprovação do grupo), atividades em paralelo e o repositório como armazenamento de dados, enquanto a versão de 16/11, com uma raia por integrante, continua no histórico (`0b561b4`);
- o [SVG](diagramas/consultoria-grupo.svg) desse BPMN e o PDF vetorial usado no documento, gerados com o bpmn-js 18.33.1 no Edge sem janela e com importação sem avisos, o que devolve a prévia em SVG a este diagrama, ao contrário do que DEC-09 fez com os diagramas de 08/11;
- o [prompt de auditoria externa](../../PROMPT_AUDITORIA_EXTERNA.md) para o Gemini, na estrutura recomendada em aula;
- os READMEs, que passaram a apontar para os dois PDFs, perderam o link quebrado do Mermaid do grupo e marcaram o fluxograma de 27/10 como o plano original.

As decisões desta entrada são DEC-23 a DEC-25. No BPMN, no documento, no prompt de auditoria e na v5 do diário, Gustavo usou o Claude (Anthropic), via Claude Code. Ficaram para depois a auditoria no Gemini, com o registro dos achados, e a revisão do grupo com o merge dos dois branches na `main`, primeiro `proposta-secao6-dimensoes` e depois `documento-processo`.

<a id="d18"></a>
### D18: 30/11/2026, revisão do livro diário para a entrega

Data do fato: 30/11/2026. Commit: `e8be147`, no branch `documento-processo`. Participantes: Gustavo.

Para a entrega, Gustavo revisou a redação do diário inteiro sem mudar fatos, datas, commits, decisões nem atribuições. As entradas, que eram listas de campos, passaram a texto corrido com um cabeçalho de datas, participantes e evidências, e o modelo de entrada foi ajustado a esse formato. D12 e D13 agora dizem onde foram resolvidos os pontos que deixavam em aberto, e a nota sobre a evolução dos papéis deixou de citar só os commits até 17/11.

O prompt de auditoria externa passou a incluir o diário e o diagrama de Laudon entre os anexos, para que a auditoria confira também a coerência entre o diário e os dois documentos, e os índices do repositório deixaram de chamar o diário de rascunho. Na revisão, Gustavo usou o Claude (Anthropic), via Claude Code. Faltava rodar a auditoria no Gemini e registrar o resultado em D19.

<a id="d19"></a>
### D19: 30/11/2026, auditoria externa com o Gemini e correções

Data do fato: 30/11/2026. Commit: `b229012`, no branch `documento-processo`. Participantes: Gustavo.

Gustavo rodou a auditoria no Gemini com o prompt de [`PROMPT_AUDITORIA_EXTERNA.md`](../../PROMPT_AUDITORIA_EXTERNA.md) e os sete anexos, que eram os dois PDFs, o diário, a tabela de evidências, a rastreabilidade de Laudon, o diagrama de Laudon e a planilha de custo. O relatório voltou com 12 achados, quatro de gravidade alta, seis média e dois baixa, e com os vereditos "apto com ressalvas" para a proposta e o diário e "requer revisão" para o documento de processo. Ele está versionado sem alterações em [`auditoria/relatorio-gemini-2026-11-30.md`](auditoria/relatorio-gemini-2026-11-30.md).

Cada achado foi conferido na fonte antes de ser classificado, comparando o PDF com o `.tex`, extraindo o texto com pdftotext, renderizando as páginas como imagem e lendo o XML do BPMN (DEC-27). Dois achados foram aceitos, seis aceitos em parte, três rejeitados e um ficou pendente, e seis se apoiavam, no todo ou em parte, em leitura errada do PDF, como as letras gregas que não existem no título "BPMN" e o laço que, no XML, não passa pelo gateway paralelo. A classificação de cada um, com a justificativa, está em [auditoria externa](auditoria-externa.md).

As correções aceitas mudaram a proposta, o documento de processo, o BPMN do grupo e este diário. Na proposta, a aplicação própria passou a ser uma direção preliminar, que a avaliação de alternativas confirma ou revê (DEC-26), a seção 2 passou a citar a coordenação que a seção 6 cobra, a 4.2 foi reescrita, a tabela de requisitos ganhou espaço entre as linhas e a 6.1 diz que os tributos são calculados por dentro, enquanto a seção 7 ficou como estava. No documento de processo, a seção 1.2 diz o limite da validação do AS-IS, a 1.3 traz o resultado da auditoria e a 2.2 diz que os papéis foram ajustados ao longo do trabalho. O BPMN do grupo ganhou junções exclusivas antes de "Validar o AS-IS com informantes" e de "Redigir proposta, diário e documentos" (DEC-28), e DEC-06 e D07 passaram a dizer o limite da validação. Os dois PDFs foram recompilados, com 7 e 3 páginas.

O Gemini (Google) foi a LLM auditora, e na triagem e nas correções Gustavo usou o Claude (Anthropic), via Claude Code. Ficam pendentes as três frases do diagrama de Laudon e a identificação da ferramenta usada na seção 7, que dependem de Mariana, e a revisão do grupo sobre a classificação.

<a id="d20"></a>
### D20: 30/11/2026, revisão geral para a impressão

Data do fato: 30/11/2026. Commit: no branch `documento-processo`, depois de `b229012`. Participantes: Gustavo.

Antes da impressão, Gustavo revisou a proposta inteira e o repositório em busca de inconsistências. Na proposta, as seções 2 a 5, que ainda tinham a redação do rascunho de 16/11, foram reescritas sem mudar o conteúdo: saiu o erro "requerir" da tabela de alternativas, a aplicação passou a se chamar sempre "aplicação específica", como na seção 7, a sigla FSM passou a ser definida onde aparece pela primeira vez (seção 1.2) e a entrega do diagnóstico passou a nomear o mapeamento do processo atual (AS-IS). A figura de arquitetura foi regerada a partir do mesmo `.dot`, com os rótulos das setas em fonte maior e "HTTPS quando houver rede" reescrito como "HTTPS, com rede" e reposicionado para não cruzar a seta, e entrou na proposta como PDF vetorial. A seção 7 não mudou, a proposta continua com 7 páginas e as somas da tabela de preço foram conferidas de novo por script.

No repositório, o catálogo de tarefas, a RACI, a análise TO-BE e o Mermaid TO-BE passaram a dizer, como o BPMN TO-BE e a proposta, que a coordenação importa o atendimento já programado e que o PDF aprovado é baixado e enviado por canal externo, sem envio automático nem comprovação de recebimento pela aplicação. Os BPMNs AS-IS e TO-BE foram renderizados com o bpmn-js e conferidos visualmente pela primeira vez. Os dois abrem sem avisos, mas no TO-BE os rótulos "sim" e "não" do gateway "Sem conflito?" estavam desenhados trocados de lugar, embora o XML estivesse certo, e no AS-IS dois rótulos estavam longe das linhas. As posições foram corrigidas, e um script confirmou que, nos três BPMNs, cada rótulo de saída de gateway fica mais perto do próprio fluxo. Os arquivos do LINFO2382, que não estão no repositório, deixaram de aparecer como links no índice de referências.

Uma última leitura independente, feita por outra instância do Claude sem acesso às correções anteriores, confirmou o preço, as páginas, o cronograma e a lógica dos BPMNs e apontou que o documento de processo afirmava como feito o que este diário ainda lista como pendente. A descrição dos papéis passou a falar em responsabilidade por cada parte da proposta, e não em quem a redigiu, a revisão cruzada passou a incluir a revisão dos achados da auditoria, e não a condução dela, e a coordenação passou a conduzir as decisões que o grupo aprova. A matriz de atores e papéis não mudou. A revisão do grupo, que fecha as pendências de revisão, fica para a entrada seguinte.

Na revisão e nas correções, Gustavo usou o Claude (Anthropic), via Claude Code.

<a id="d21"></a>
### D21: 30/11/2026, ajuste do diagrama de Laudon e modelo usado na seção 7

Data do fato: 30/11/2026. Commits: `4afc6bc`, de Mariana, no branch `documento-processo`, com a identificação do modelo no prompt; o ajuste do diagrama entra no mesmo branch, em commit posterior. Participantes: Mariana.

As três frases do diagrama de Laudon apontadas na [rastreabilidade](laudon-rastreabilidade.md#pontos-do-diagrama-que-vão-além-das-evidências) e no achado AUD-10 da auditoria foram ajustadas no SVG. O desafio das planilhas passou a falar em várias abas e campos de especialidades como elétrica e climatização, com lentidão e travamentos relatados sem causa apontada; "tentativas anteriores de migração e de app online sem sucesso" virou "tentativa anterior de app online falhou sem conexão"; e o benefício "fim dos travamentos das planilhas" virou "menos interrupções no preenchimento". Mariana exportou o PNG de novo em escala 3×, e a rastreabilidade passou a registrar a frase anterior, a atual e o motivo de cada ajuste.

O [prompt da seção 7](../../PROMPT_BENEFICIOS_RISCOS_DECISAO.md) agora informa que foi enviado ao modelo Claude Opus 5.5 (Anthropic), o que resolve a identificação que faltava em D15 e no achado AUD-09. A [classificação dos achados](auditoria-externa.md) passou a registrar AUD-09 e AUD-10 como resolvidos.

No ajuste do SVG, na rastreabilidade, na classificação dos achados e nesta entrada, Mariana usou o Claude (Anthropic), via Claude Code.

<a id="papeis"></a>
## Evolução dos papéis do grupo

| Integrante | Aula 9, slide 4 (D03) | README, 27/10 (D04) | Proposta SIG, slide 5 (D05) | BPMN do grupo, 16/11 (D12) | Documento de processo, 30/11 (D17) |
|---|---|---|---|---|---|
| Gustavo Hess | Discussão do problema e validação das fontes | Coordenação e validação | Coordenação e auditoria interna | Coordenação e revisão interna: escopo, consolidação das evidências, decisão sobre o diagnóstico, auditoria e aprovação | Coordenação e revisão interna (principal), revisão cruzada, redação e apresentação |
| Igor Pontes Tresolavy | Pesquisa e coleta de informações sobre o problema | Requisitos e soluções | Consultoria de SI: alternativas, requisitos e avaliação | Análise de SI: requisitos | Análise de SI (principal), revisão cruzada, redação e apresentação |
| Mariana Dutra | Contexto da empresa | Contexto organizacional | Análise organizacional | Análise organizacional: contexto | Análise organizacional (principal), revisão cruzada, redação e apresentação |
| Vinicius Viana | Entendimento detalhado do problema | Análise de processos | Análise de processos | Análise de processos: relatos e BPMNs | Análise de processos (principal), revisão cruzada, redação e apresentação |
| Todos | Modelagem e escrita preliminar | Integração e entrega | — | Laudon, solução, cronograma e orçamento, correções e entrega | Revisão cruzada, redação e apresentação |

A tabela mostra a divisão planejada em cada momento. O autor de cada commit está nas entradas, mas não indica, sozinho, quem produziu o conteúdo.

<a id="decisoes"></a>
## Decisões

| ID | Data | Decisão | Motivo | Fonte |
|---|---|---|---|---|
| DEC-01 | 20/10/2026 | Propor um módulo FSM offline-first para a documentação em campo | Excel pesado, conversão manual para PDF e app anterior dependente de internet | D02 |
| DEC-02 | 20/10/2026 | Recorte em manutenções preventivas e corretivas | Delimitação do trabalho acadêmico | D02 |
| DEC-03 | 20/10/2026 | Não substituir Salesforce, PGI ou DCIM, nem monitorar a infraestrutura | Foco no subsistema de documentação | D02, D03 |
| DEC-04 | até 08/11/2026 | Entregar uma recomendação organizacional e de SI, sem desenvolver software | Enquadramento da consultoria | D05 |
| DEC-05 | até 08/11/2026 | Funcionamento offline e desempenho como critérios de aceitação | Ponto crítico do fluxo proposto | D05 |
| DEC-06 | 04/11/2026 | Dar por concluída a validação do AS-IS relatado, no limite do que os informantes podiam confirmar | Relato sobre a planilha com várias abas; Q01 a Q04 e os campos da planilha ficam para o diagnóstico da proposta | D07 |
| DEC-07 | 08/11/2026 | Separar relato, fato público, hipótese e proposta e chamar o processo atual de "AS-IS relatado" | Não apresentar relato como procedimento oficial | D08 |
| DEC-08 | 08/11/2026 | BPMN 2.0 em XML como fonte formal e Mermaid como prévia, sem protótipo, simulação ou redes de Petri | Escopo de consultoria e modelagem BPMN | D08 |
| DEC-09 | 08/11/2026 | Remover as prévias SVG | Não registrado | D10 |
| DEC-10 | desde 20/10/2026 | Não publicar nomes de informantes, clientes ou dados operacionais | Confidencialidade | D02 |
| DEC-11 | até 16/11/2026 | Recomendar uma aplicação própria de escopo limitado, comparada com planilhas melhoradas e com FSM de mercado | Requisito offline e integração ao fluxo, sem que a escolha prove superioridade técnica | D12 |
| DEC-12 | até 16/11/2026 | Primeira versão recebe atendimentos já programados, mantém revisão humana e entrega por download e canal externo, sem assinaturas, envio automático ou portal | Manter o escopo inicial pequeno e verificável | D12 |
| DEC-13 | até 16/11/2026 | Tablet Android, interface web e nuvem sem fornecedor definido, com dimensionamento deixado para levantamento | Não há dados reais de volume, dispositivos ou infraestrutura | D12 |
| DEC-14 | até 16/11/2026 | Avaliar o investimento pela matriz de portfólio de Laudon & Laudon, sem fixar quadrante | Falta base para classificar benefício e risco como altos ou baixos | D12 |
| DEC-15 | até 16/11/2026 | Piloto planejado em uma área de manutenção, com checklist representativo, sem execução | Adoção gradual, sem piloto nesta entrega | D12 |
| DEC-16 | até 17/11/2026 | Desenvolvimento da solução estimado em 12 semanas relativas, com piloto em S11 e decisão de expansão em S12 | Sequência dos requisitos RF01 a RF06 | D13 |
| DEC-17 | 29/11/2026 | Abrir a proposta com aviso de exercício didático, sem dados internos e sem oferta comercial | Deixar claro o caráter acadêmico a quem ler o PDF | D15 |
| DEC-18 | 29/11/2026 | Na seção 7, separar a contratação da consultoria da implantação da aplicação e não fixar o nível de risco | Coerência com DEC-14 e falta de linha de base | D15 |
| DEC-19 | 30/11/2026 | Organizar a proposta por gestão (seção 3), organização (seção 4) e tecnologia (seção 5), mantendo as sete seções, uma por página | Pedido do grupo de focar a proposta nas três dimensões sem desmontar a estrutura existente | D16 |
| DEC-20 | 30/11/2026 | Calcular o preço por horas × taxa de venda, com salários do Portal Salário, fator de encargos de 1,70, overhead de 30%, margem de 20%, contingência de 10%, tributos de 15% e deslocamento reembolsável | Método explícito e fonte pública, sem inventar valores de mercado | D16 |
| DEC-21 | 30/11/2026 | Usar na proposta uma tabela das três dimensões em vez da figura de Laudon, que fica no repositório | Na largura da página, o texto do diagrama ficaria com cerca de 5 pt | D16 |
| DEC-22 | 30/11/2026 | Não incluir o Gantt de 12 semanas como figura e citá-lo na seção 6 como referência para a decisão posterior | Ele cobre o desenvolvimento, não a consultoria, e não cabia na página | D16 |
| DEC-23 | 30/11/2026 | Redesenhar o BPMN do grupo como o processo realizado, com raias por papel e o repositório como armazenamento de dados | Mostrar papel com mais de um ator e ator com mais de um papel, como pede o enunciado | D17 |
| DEC-24 | 30/11/2026 | Apresentar no documento de processo a divisão de papéis declarada pelo grupo, com um papel principal por integrante e revisão cruzada e redação compartilhadas por todos | Divisão equilibrada do trabalho, coerente com os papéis definidos desde 27/10 | D17 |
| DEC-25 | 30/11/2026 | Fazer a auditoria externa com o Gemini, usando o prompt versionado em `PROMPT_AUDITORIA_EXTERNA.md` | Usar mais de uma LLM na auditoria, como recomendado em aula | D17 |
| DEC-26 | 30/11/2026 | Apresentar a aplicação própria como direção preliminar, que a avaliação de alternativas confirma ou revê | A comparação se apoia em relatos, e a proposta não pode dar como decidida a escolha que um de seus serviços vai avaliar (AUD-01) | D19 |
| DEC-27 | 30/11/2026 | Conferir cada achado da auditoria na fonte (`.tex`, XML do BPMN e PDF renderizado) antes de classificá-lo | Seis dos 12 achados se apoiavam, no todo ou em parte, em leitura errada do PDF | D19 |
| DEC-28 | 30/11/2026 | Usar junções exclusivas explícitas nos dois laços de retorno do BPMN do grupo | Cada tarefa passa a ter um só fluxo de entrada, e os laços ficam legíveis (AUD-02) | D19 |

<a id="uso-ia"></a>
## Uso de IA

| Quando | Ferramenta | Para quê | Onde aparece |
|---|---|---|---|
| até a Aula 9 | LLM identificado como "GPT-6" nos slides | Coleta de dados sobre a empresa, pesquisa de mercado e formatação dos slides | Aula 9 e Proposta SIG, slide 7 (prompt #1 abaixo) |
| 03/11/2026 | Codex | Revisão das referências e atualização de evidências, tarefas, critérios e rastreabilidade | D06 |
| até 08/11/2026 | Codex, guiado pelo prompt mestre | Catálogo de tarefas, padrões de workflow e critérios de aceitação | D08, D09; notas "Obs." nos documentos |
| até 16/11/2026 | Codex, guiado pelo prompt mestre | Rascunho da proposta, BPMNs refeitos, BPMN do grupo e análise de risco | D12; [`PROMPT_CODEX_GREEN4T_BPMN.md`](../../PROMPT_CODEX_GREEN4T_BPMN.md) |
| 15/11 e 21/11/2026 | Claude (Anthropic), via Claude Code | Reestruturação e atualização deste diário | D11, D14 |
| até 29/11/2026 | Claude Opus 5.5 (Anthropic) | Redação da seção 7 a partir de um prompt estruturado | D15; [`PROMPT_BENEFICIOS_RISCOS_DECISAO.md`](../../PROMPT_BENEFICIOS_RISCOS_DECISAO.md) |
| 29 e 30/11/2026 | Claude (Anthropic), via Claude Code | Pesquisa dos salários de referência, planilha de custo, seção 6, reorganização da proposta, compilação, rastreabilidade de Laudon e v4 deste diário | D16 |
| 30/11/2026 | Claude (Anthropic), via Claude Code | BPMN do grupo, documento de processo, atores e papéis, prompt de auditoria externa, v5 a v8 deste diário, triagem dos achados da auditoria, correções e revisão geral para a impressão | D17 a D20; [`PROMPT_AUDITORIA_EXTERNA.md`](../../PROMPT_AUDITORIA_EXTERNA.md) |
| 30/11/2026 | Gemini (Google) | Auditoria externa dos três entregáveis, com a persona de auditor cético e independente | D19; [relatório](auditoria/relatorio-gemini-2026-11-30.md) e [classificação dos achados](auditoria-externa.md) |
| 30/11/2026 | Claude (Anthropic), via Claude Code | Ajuste do diagrama de Laudon, atualização da rastreabilidade e da classificação dos achados e v10 deste diário | D21 |

<details>
<summary>Prompt #1, como aparece no slide 7 das apresentações</summary>

> Analise a green4T, empresa de engenharia e manutenção de data centers, sob a perspectiva de Sistemas de Informação Gerenciais (Laudon & Laudon). Considere os desafios relatados no registro técnico das manutenções: planilhas Excel pesadas, travamentos, elaboração manual de relatórios e falta de internet nos locais de atendimento. Proponha um sistema de Field Service Management (FSM) leve, com funcionamento offline, preenchimento técnico digital, anexação de fotos e geração automática de relatórios, relacionando a solução às dimensões de Gestão, Organização e Tecnologia.

</details>

O prompt mestre completo, com o prompt de auditoria por uma segunda LLM na seção 11, está em [`PROMPT_CODEX_GREEN4T_BPMN.md`](../../PROMPT_CODEX_GREEN4T_BPMN.md).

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

### Proposta, para 01/12

- Revisar em grupo a seção 6 (horas por atividade, taxas e premissas de encargos, overhead, margem, contingência e tributos) e a organização por gestão, organização e tecnologia, no branch `proposta-secao6-dimensoes`, e fazer o merge na `main`.

### Outros entregáveis

- Revisar em grupo o [documento de processo, atores e papéis](../../process_docs/processo.pdf), este diário e a [classificação dos achados da auditoria](auditoria-externa.md), no branch `documento-processo`, e fazer o merge na `main`.
- Dar ao professor acesso ao repositório, que é privado.

### Diário

- Confirmar a data de D03, o dia de D05, quem participou de D07 e quem produziu o conteúdo de D08 a D10 e D12.

### Levantamento, ainda sem resposta

- Q01 a Q04: quem programa, atribui e encerra a visita, se e como os relatórios são revisados, se a OS tem vínculo com algum sistema e se retrabalho e atraso são frequentes.
- Estrutura das abas e dos checklists, caso haja acesso autorizado à planilha.
- Conferir em fonte primária as informações públicas sobre PGI, DCIM/COR, Salesforce e os números de porte da empresa.

## Como registrar novas entradas

Cada atividade ou decisão relevante ganha uma entrada, em ordem cronológica e escrita de preferência no mesmo dia, com o commit e os documentos citados, e a entrada nova também vai para a tabela da [linha do tempo](#linha-do-tempo).

<details>
<summary>Modelo de entrada</summary>

```markdown
<a id="d22"></a>
### D22: DD/MM/AAAA, título curto

Data do fato: DD/MM/AAAA. Commit: `xxxxxxx` (DD/MM/AAAA). Participantes: nomes. Evidências: códigos, se houver.

O que foi feito e com quais artefatos, as decisões (com o código DEC, se houver) e o uso de IA, com a ferramenta e a finalidade, ou "não houve". O último parágrafo traz o próximo passo, se houver.
```

</details>

## Histórico deste documento

| Versão | Data | Autor | Alteração |
|---|---|---|---|
| v1 | 08/11/2026 | Vinicius Viana (`ef9dbc2`) | Primeira versão, em tabela, com 7 registros; removida do repositório em `0b561b4` e disponível no histórico |
| v2 | 15/11/2026 | Gustavo Hess (`700b91e`) | Separação entre data do fato e data do commit, 11 entradas detalhadas, papéis, decisões, uso de IA, fontes e pendências |
| v3 | 21/11/2026 | Gustavo Hess (`9a9f407`) | Entradas D12 a D14 (proposta, BPMNs refeitos, risco, cronograma), decisões DEC-11 a DEC-16, pendências atualizadas e texto revisado |
| v4 | 30/11/2026 | Gustavo Hess (`78d64ee`) | Entradas D15 e D16 (seção 7, diagrama de Laudon, seção 6 e proposta por dimensões), decisões DEC-17 a DEC-22, orientações do quadro da aula, fontes de salário e pendências atualizadas |
| v5 | 30/11/2026 | Gustavo Hess (`6ab1a4b`) | Entrada D17 (documento de processo, atores e papéis e BPMN do grupo), decisões DEC-23 a DEC-25, coluna do documento de processo na evolução dos papéis e pendências atualizadas |
| v6 | 30/11/2026 | Gustavo Hess (`e8be147`) | Redação revista no diário inteiro, com as entradas em texto corrido e sem mudança de fatos, datas, commits, decisões ou atribuições; entrada D18, desfecho dos pontos abertos em D12 e D13, nota dos papéis atualizada e pendências reorganizadas |
| v7 | 30/11/2026 | Gustavo Hess (`b229012`) | Entrada D19 (auditoria externa com o Gemini e correções), decisões DEC-26 a DEC-28, limite da validação do AS-IS em D07 e DEC-06, Gemini na tabela de uso de IA e pendências atualizadas |
| v8 | 30/11/2026 | Gustavo Hess (`5b16cb7`) | Entrada D20 (revisão geral para a impressão) e pendências do repositório resolvidas |
| v9 | 30/11/2026 | Gustavo Hess | Resultado da leitura independente final em D20 e ajuste da descrição dos papéis no documento de processo |
| v10 | 30/11/2026 | Mariana Dutra | Entrada D21 (ajuste do diagrama de Laudon e modelo usado na seção 7), tabela de uso de IA atualizada e duas pendências resolvidas |
