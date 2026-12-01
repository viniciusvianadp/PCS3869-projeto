# Livro diário do projeto: entradas detalhadas

Este arquivo traz o relato completo de cada entrada do [livro diário](livro-diario.md), que resume as entradas numa tabela e reúne as decisões, o uso de IA, as fontes e as pendências.

Cada entrada começa com duas datas, a do fato, quando a atividade aconteceu, e a do commit, quando o material entrou no GitHub, seguidas dos participantes e das evidências quando a fonte os indica. As duas datas nem sempre coincidem, e boa parte do material de outubro e do começo de novembro só foi versionada em 08/11. Depois desse cabeçalho, o texto conta o que foi feito e o que se decidiu.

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

O grupo decidiu usar o GitHub como base do projeto e deixar os papéis explícitos nas raias (ver [papéis](livro-diario.md#papeis)). O fluxograma é um plano de trabalho, e não um registro do que já tinha sido feito, e a versão em BPMN desse processo só entrou no repositório em 16/11 (D12).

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

<a id="d22"></a>
### D22: 30/11/2026, cronograma da consultoria em sete semanas

Data do fato: 30/11/2026. Commit: `205d800`, de Vinicius, no branch `documento-processo`. Participantes: Vinicius, com a concordância de Mariana no grupo.

Às 11:40, Vinicius propôs no grupo mudar só o cronograma da proposta, porque a avaliação de alternativas tomava tempo demais, e Mariana concordou. A avaliação, que ocupava S4 e S5 com 80 horas, virou um ponto de decisão no fim de S3, com 40 horas, que compara as alternativas a partir dos requisitos priorizados no diagnóstico, registra estimativas de ordem de grandeza, riscos e incertezas e deixa de fora pesquisa extensa de fornecedores, demonstrações, cotações e prova de conceito (DEC-29). Com isso, a consultoria passou de oito para sete semanas, com o desenho em S4 a S6 e o planejamento do piloto em S6 e S7, e o total caiu de 484 para 444 horas, com R$ 49.356,00 em serviços, R$ 4.935,60 de contingência, R$ 9.580,87 de tributos e preço total de R$ 63.872,47, os mesmos números que entraram na planilha de custo.

O texto da proposta acompanhou a mudança. A seção 2.2 descreve o ponto de decisão, a seção 3 trata a aplicação específica como hipótese inicial, a seção 6 diz o que acontece em cada semana e resume o ciclo posterior de cerca de 12 semanas para a hipótese da aplicação específica, e dois trechos da seção 7 passaram a falar no ponto de decisão. O Gantt de 12 semanas de D13 (`cronograma_desenvolvimento_solucao.png`) saiu do repositório e continua no histórico (`4deb0f5`), e a seção 6 agora descreve esse ciclo em texto. Vinicius usou o Codex para atualizar os valores.

<a id="d23"></a>
### D23: 30/11/2026, revisão de Vinicius, conferência dos custos e diário em dois arquivos

Data do fato: 30/11/2026. Commit: no branch `documento-processo`, depois de `205d800`. Participantes: Vinicius, que revisou o material, e Gustavo.

Entre 11:14 e 11:39, Vinicius revisou no grupo o que Gustavo tinha feito no branch e deu o restante como conferido, pedindo três mudanças no diário: a linha do tempo em Mermaid antes da tabela de commits ficava ilegível, o diário estava longo demais e a abertura dava a apresentação final como 08/12, quando, segundo ele, ela aconteceu no dia anterior à prova. Ele também pediu que Gustavo conferisse os valores que o Codex recalculou em D22.

Gustavo refez as contas da tabela de preço linha a linha. Cada linha bate com as horas multiplicadas pelas taxas de venda, que não mudaram, e a contingência de 10%, os tributos calculados por dentro e o preço total de R$ 63.872,47 estão certos, assim como a planilha CSV e as semanas do cronograma. A proposta e o documento de processo foram compilados de novo a partir de uma cópia limpa do branch, com 7 e 3 páginas, e são iguais aos PDFs versionados.

O diário foi separado em dois arquivos (DEC-30). Este ficou com o relato de cada entrada, sem mudança de texto, e o [livro diário](livro-diario.md) ficou com a tabela das entradas, a evolução dos papéis, as decisões, o uso de IA, as fontes, as pendências e o histórico. A linha do tempo em Mermaid saiu, porque a tabela já tem as mesmas datas, e a abertura deixou de dar datas de apresentação até a data certa ser confirmada em D24; Mariana já tinha tirado do documento de processo a menção à apresentação final em 08/12 (`2969302`). A pendência que mandava revisar a seção 6 no branch `proposta-secao6-dimensoes` foi atualizada, porque todo o trabalho está no `documento-processo`.

Na conferência e na separação do diário, Gustavo usou o Claude (Anthropic), via Claude Code.

<a id="d24"></a>
### D24: 17/11/2026, apresentação do projeto em aula

Data do fato: 17/11/2026, informada por Gustavo em 30/11. Commit: no branch `documento-processo`, depois de `9f8707c`. Participantes: o grupo.

O grupo apresentou o projeto em aula em 17/11/2026. A entrada foi registrada em 30/11, fora da ordem cronológica, quando o diário corrigiu as datas da abertura, que davam a apresentação final como 08/12 e, depois de D23, não davam data nenhuma. A abertura agora diz que a apresentação foi em 17/11 e que os documentos impressos são entregues em 01/12/2026. O material usado na apresentação não está identificado no repositório.

No documento de processo, a tabela de etapas passou a citar a apresentação de 17/11 dentro da etapa da proposta e a entrega dos documentos impressos em 01/12, e a última tarefa do BPMN do grupo deixou de ser "Entregar e apresentar" e passou a "Entregar os documentos impressos", porque a apresentação aconteceu antes da revisão final. A seção 1.3 do mesmo documento passou a dar a classificação atual da auditoria, com três achados aceitos, seis aceitos em parte e três rejeitados, depois que D21 resolveu AUD-10. Nessas correções, Gustavo usou o Claude (Anthropic), via Claude Code.

## Como registrar novas entradas

Cada atividade ou decisão relevante ganha uma entrada, em ordem cronológica e escrita de preferência no mesmo dia, com o commit e os documentos citados, e a entrada nova também vai para a tabela da [linha do tempo](livro-diario.md#linha-do-tempo).

<details>
<summary>Modelo de entrada</summary>

```markdown
<a id="d25"></a>
### D25: DD/MM/AAAA, título curto

Data do fato: DD/MM/AAAA. Commit: `xxxxxxx` (DD/MM/AAAA). Participantes: nomes. Evidências: códigos, se houver.

O que foi feito e com quais artefatos, as decisões (com o código DEC, se houver) e o uso de IA, com a ferramenta e a finalidade, ou "não houve". O último parágrafo traz o próximo passo, se houver.
```

</details>
