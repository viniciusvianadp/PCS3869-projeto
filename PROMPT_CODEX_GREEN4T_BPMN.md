# PCS3869 — Projeto final: instruções ao Codex para modelagem de processos da green4T

> **Finalidade deste documento:** prompt mestre e especificação de trabalho para um agente de codificação (Codex) que atua diretamente no repositório do projeto. O Codex deverá **produzir os diagramas, arquivos-fonte e documentação**, e não apenas responder com orientações.  
> **Idioma dos entregáveis:** português brasileiro.  
> **Status:** especificação preliminar de consultoria acadêmica; processos empresariais sujeitos à validação com a green4T.

---

## 1. Prompt mestre — estrutura recomendada pelo professor

### Objetivo

Criar uma documentação rastreável e diagramas de processos **AS-IS e TO-BE**, em BPMN, para o problema de documentação técnica das manutenções de data centers da **green4T**. Criar também um BPMN simplificado e separado do **processo de execução do projeto de consultoria pelo grupo**. Relacionar a melhoria proposta às seis dimensões do modelo de **Laudon & Laudon**. A prioridade é **modelagem e recomendação de consultoria**, e **não** implementar um aplicativo.

### Domínio

Sistemas de Informação Gerenciais (SIG); Business Process Management (BPM); BPMN 2.0; análise de tarefas e workflows; operação e manutenção de data centers; Field Service Management (FSM); CRM operacional; aplicativos móveis *offline-first*; controle documental; consultoria em SI.

### Contexto

A green4T atua com engenharia, operação e manutenção de infraestrutura crítica, incluindo data centers. Há informações públicas sobre ferramentas empresariais e operacionais, como PGI, DCIM/COR e CRM comercial Salesforce. **Não presumir** como esses sistemas integram-se, nem afirmar que uma função específica inexiste sem evidências.

Relatos informais de ex-colaboradores indicam que, no processo observado por eles:

- Técnicos realizavam inspeções e manutenções **em campo**, divididas em **elétrica, automação, climatização e edificação**.
- As informações técnicas eram registradas **durante a visita**, em planilhas Excel.
- Planilhas grandes ficavam pesadas e causavam travamentos/lentidão em computadores.
- Posteriormente, as planilhas eram convertidas em PDF para entrega ao cliente.
- Uma tentativa de aplicativo não prosperou por **exigir internet** em locais com conectividade deficiente, como subsolos de data centers.
- Segundo contato do grupo, a empresa ainda discutia formas de resolver a dificuldade na época do relato.

A principal dor **não é necessariamente esquecimento de dados ou falta de preenchimento**; priorizar tempo de documentação, desempenho, conversão manual para PDF e indisponibilidade de conexão. Tratar a validade atual dos relatos como ponto a confirmar.

### Persona

Você é um(a) **analista sênior de processos e consultor(a) de Sistemas de Informação**, especializado(a) em BPMN 2.0, análise organizacional, gestão de serviços técnicos e requisitos de sistemas offline-first. Você trabalha com evidências, evita suposições não identificadas e entrega artefatos editáveis, versionáveis e auditáveis em Git.

### Atividade

1. Inspecionar a organização atual do repositório; **não sobrescrever** arquivos existentes sem necessidade.
2. Verificar se há relatórios, apresentações ou outras evidências locais da green4T. Referenciar arquivos realmente encontrados.
3. Criar catálogo de tarefas, atores, papéis, responsabilidades, regras, hipóteses e exceções para AS-IS e TO-BE.
4. Gerar dois **diagramas BPMN 2.0** para o processo operacional de documentação de manutenções e um terceiro diagrama BPMN para a **condução do projeto pelo grupo**.
5. Gerar documentação de apoio, análise comparativa, tabela de rastreabilidade e critérios de aceitação.
6. Fazer uma revisão crítica independente do conteúdo, documentar limitações e sinalizar itens a validar.
7. Se a ferramenta de modelagem suportar, validar o XML BPMN e gerar SVG/PNG; caso contrário, entregar XML legível e **Mermaid como prévia auxiliar**, explicitando que Mermaid não é BPMN 2.0 formal.
8. Atualizar apenas a seção pertinente do README principal, ou criar um índice separado caso a alteração seja invasiva.

### Definições

- **AS-IS:** representação do processo anterior/relatado; não afirmar que é o procedimento vigente da empresa sem confirmação.
- **TO-BE:** processo futuro **proposto**, não implantado.
- **BPMN:** notação de processos com pools, lanes, eventos, tarefas, gateways e fluxos apropriados.
- **FSM:** aplicação especializada de gestão de serviços em campo, associável ao atendimento/serviços de um CRM operacional; não alegar que é categoria explicitamente definida no livro Laudon & Laudon.
- **Offline-first:** registro e armazenamento local durante desconexão; sincronização idempotente e posterior quando a conectividade retornar.
- **Sistema existente vs. sistema proposto:** distinguir ferramentas corporativas documentadas das funcionalidades que a consultoria está propondo.
- **Fato público / relato / hipótese / proposta:** rotular explicitamente cada afirmação quando relevante.
- **Workflow, processo e tarefa:** usar a decomposição hierárquica sugerida pela disciplina LINFO2382; tarefa deve ser uma unidade significativa de trabalho.
- **Natureza da tarefa:** manual (M), interativa (I), automática (A) ou mecânica (Mec), conforme o material de LINFO2382.
- **Atores operacionais:** papéis da green4T e do cliente, não nomes reais de colaboradores.
- **Atores da consultoria:** integrantes reais do grupo, associados aos respectivos papéis acadêmicos.

### Formato de saída

Artefatos em repositório Git, com documentação em Markdown, diagramas editáveis em `.bpmn` (BPMN 2.0 XML), prévias `.svg`/`.png` sempre que tecnicamente possível e, opcionalmente, `.mmd` como representação simplificada. Exibir na resposta final do Codex uma lista curta de arquivos criados, validações realizadas e pendências de confirmação.

### Descrição de entrada

- Este arquivo Markdown.
- Arquivos da disciplina e documentação da green4T já presentes no repositório, se houver.
- Os relatos resumidos acima; não exigir dados pessoais ou informações confidenciais de clientes.
- O conteúdo do repositório atual, incluindo README, apresentações e livro diário quando disponível.

---

## 2. Evidências, pressupostos e limites da análise

| ID | Informação | Classe | Como usar |
|---|---|---|---|
| E01 | Registros durante visita em planilhas Excel | Relato de ex-colaborador | Base do AS-IS relatado |
| E02 | Planilhas grandes travavam/lentificavam o computador | Relato de ex-colaborador | Dor de desempenho; sem inventar métricas |
| E03 | Conversão posterior de planilha para PDF | Relato de ex-colaborador | Tarefa administrativa no AS-IS |
| E04 | Aplicativo anterior exigia internet e não funcionava em subsolos | Relato de ex-colaborador | Justifica requisito offline-first |
| E05 | Manutenções incluem elétrica, automação, climatização e edificação | Relato de ex-colaborador | Categorias de checklists |
| E06 | Green4T disponibiliza informações públicas sobre operações e PGI | Fonte corporativa pública | Contextualizar, sem presumir integrações internas |
| H01 | Existe revisão formal por gestor antes do envio | Hipótese | Gateway opcional, identificar como pendente |
| H02 | Há aceite formal do cliente no fluxo | Hipótese | Não impor como fato do AS-IS |
| H03 | Há vínculo digital com a PGI/CRM na ordem de serviço | Hipótese | Integração potencial, não comprovada |
| P01 | Formulário móvel por especialidade, com fotografias | Proposta | TO-BE |
| P02 | Armazenamento offline e sincronização posterior | Proposta | TO-BE |
| P03 | Geração automatizada de PDF a partir de dados únicos | Proposta | TO-BE |

**Regra de redação:** substituir “a green4T faz X” por “de acordo com relato sobre o processo anteriormente observado, X” sempre que não houver fonte atual. O AS-IS será denominado preferencialmente **“AS-IS relatado (a validar)”**.

## 3. Referências metodológicas fornecidas pelo usuário

O material da disciplina **LINFO2382 — Computer-Supported Collaborative Work (CSCW), 2025–2026**, apresenta uma metodologia de identificação de tarefas e comparação de workflows AS-IS e TO-BE. O relatório-modelo sobre o sistema VAR ilustra:

1. cenário e hipóteses de trabalho;
2. catálogo de tarefas com ID, predecessor, definição, justificativa e natureza;
3. modelagem de tarefas;
4. identificação de unidades organizacionais;
5. modelagem de papéis, usuários e matriz tarefa × papel;
6. modelagem de processos e workflows;
7. análise de padrões e redesenho TO-BE;
8. comparação estruturada do resultado.

**Adaptação importante:** o relatório-modelo utiliza **redes de Petri** e outras representações acadêmicas; a tarefa presente solicita **BPMN 2.0**, logo aplicar a **metodologia de análise**, sem dizer que a representação original já é BPMN. Não reproduzir as especificidades técnicas do sistema VAR no processo da green4T.

Referências fornecidas pelo usuário (nomes dos arquivos originais; verificar disponibilidade no repositório):

- `LINFO2382-Slides-2025.pptx` — método, hierarquia workflow/processo/tarefa, critérios de identificação, modelos organizacionais, padrões de workflow e AS-IS/TO-BE.
- `LINFO2382-Report2025.docx` — exemplo de estudo de caso, catálogo de tarefas, matriz de papéis, processo AS-IS, análise de padrões e proposta TO-BE.

Referências do projeto green4T para consulta/documentação, sem tratar alegações corporativas como prova de deficiência:

- https://www.green4t.com/sobre-nos/
- https://www.green4t.com/servicos/operacao-e-manutencao/
- https://www.green4t.com/servicos/operacao-e-manutencao/manutencao-de-data-center-ongoing/

## 4. Entregáveis e estrutura sugerida no repositório

Use os diretórios existentes caso o projeto já tenha padrão de organização; caso contrário, crie:

```text
 docs/
   processos/
     README.md
     evidencia-e-hipoteses.md
     catalogo-tarefas.md
     atores-papeis.md
     as-is-analise.md
     to-be-analise.md
     comparacao-as-is-to-be.md
     laudon-rastreabilidade.md
     validacao-e-auditoria.md
     diagramas/
       green4t-manutencao-as-is.bpmn
       green4t-manutencao-to-be.bpmn
       consultoria-grupo.bpmn
       green4t-manutencao-as-is.svg        # se houver renderizador
       green4t-manutencao-to-be.svg        # se houver renderizador
       consultoria-grupo.svg              # se houver renderizador
       green4t-manutencao-as-is.mmd        # opcional, apenas preview
       green4t-manutencao-to-be.mmd        # opcional, apenas preview
       consultoria-grupo.mmd              # opcional, apenas preview
```

Não gerar SVG/PDF fictício: renderize de verdade, quando houver dependências disponíveis. Ao produzir XML BPMN, incluir `definitions`, `process`, `startEvent`, `endEvent`, `task`/`userTask`/`serviceTask`, `exclusiveGateway`, eventos intermediários, `sequenceFlow`, `collaboration`/`participant` e `laneSet` quando apropriados. Para exibição em editores BPMN, incluir **BPMN DI** (`BPMNDiagram`, `BPMNPlane`, `BPMNShape`, `BPMNEdge`) com coordenadas e waypoints consistentes. Diagramas devem abrir no **BPMN.io/Camunda Modeler** sem erros de XML.

## 5. Modelo operacional 1 — AS-IS relatado

### 5.1 Fronteira

**Início:** manutenção preventiva programada ou necessidade de manutenção corretiva encaminhada à equipe.  
**Fim:** relatório técnico entregue/disponibilizado ao cliente e documentação do atendimento arquivada (etapas finais sujeitas à confirmação).  
**Objeto do processo:** registro e entrega da documentação técnica de uma visita de manutenção.  
**Fora do escopo:** monitoramento contínuo do data center, controle integral de energia, faturamento e gestão de estoque de peças, salvo necessidade explícita de interface.

### 5.2 Participantes

- **Pool green4T:** lanes sugeridas `Coordenação/COR`, `Técnico de campo`, `Apoio administrativo/documental` (verificar quem realmente faz conversão PDF).
- **Pool Cliente:** recebimento do relatório; aceite formal é hipótese.
- **Artefatos/documentos:** ordem de serviço (se confirmada), planilha Excel, evidências fotográficas (fluxo ainda não confirmado), PDF, registro final.

### 5.3 Catálogo inicial de tarefas (a completar pelo Codex)

| ID | Nome | Pred. | Execução/responsável provável | Natureza | Evidência |
|---|---|---|---|---|---|
| A01 | Solicitar/programar manutenção | — | Coordenação / cliente | I | Hipótese de início típico |
| A02 | Atribuir visita ao técnico | A01 | Coordenação | I | Hipótese |
| A03 | Realizar inspeção/manutenção | A02 | Técnico | M/I | Relato de atividades |
| A04 | Preencher medições e testes em Excel durante visita | A03 (pode ser concomitante) | Técnico | I | E01, E05 |
| A05 | Salvar/consolidar planilha | A04 | Técnico | I | Inferência necessária ao processo |
| A06 | Converter planilha em PDF | A05 | Responsável a confirmar | I | E03 |
| A07 | Revisar documento | A06 | Gestor a confirmar | I | H01 |
| A08 | Enviar/disponibilizar PDF ao cliente | A06 ou A07 | Responsável a confirmar | I | E03 |
| A09 | Arquivar documento/encerrar atendimento | A08 | Responsável a confirmar | I | Hipótese |

**Cuidados de modelagem:**

- A03 e A04 não devem aparecer como sequência que obrigue **toda** a manutenção a ocorrer antes do preenchimento: o registro ocorria **durante a visita**. Adotar subprocesso de execução com registro associado ou atividades iterativas (inspeção → registro → próxima inspeção), simplificando sem falsificar o relato.
- A lentidão/travamento é um **evento de exceção**, não uma tarefa necessária em toda execução. Modelar um caminho de exceção **“Planilha travou?”**, com recuperação/reabertura somente como hipótese de tratamento; não inventar perda de dados.
- Não afirmar que fotos eram obrigatoriamente anexadas no AS-IS: eventual fluxo de imagens é desconhecido.
- Conversão para PDF deve ocorrer **após** a documentação em Excel, conforme o relato.
- Se a revisão do gestor ou aceite do cliente não for confirmada, incluí-la como etapa **assumida e identificada** ou manter apenas em nota, sem apresentar como fato.

### 5.4 Estrutura de controle sugerida

- Início → preparar atendimento → subprocesso **executar manutenção e registrar em Excel** (ciclo por inspeção/equipamento) → salvar planilha → converter PDF → envio → fim.
- Gateway de exceção para travamento, sem pressupor que ocorre em toda visita.
- Possível revisão e correção documental **somente se** explicitamente rotulada como hipótese.

### 5.5 Análise AS-IS

Em `as-is-analise.md`, documentar, para cada dor: atividade afetada, mecanismo, efeito potencial e evidência. Não inventar números. Destacar: carga computacional do arquivo Excel, esforço do fechamento documental, indisponibilidade de internet na tentativa alternativa (que **não pertence** necessariamente ao fluxo Excel), e possíveis dependências administrativas. A tentativa de aplicativo online deve aparecer como **alternativa histórica frustrada**, não fundida indevidamente ao procedimento de Excel.

## 6. Modelo operacional 2 — TO-BE proposto

### 6.1 Objetivo

Registrar **uma única vez** dados técnicos das manutenções, no local do serviço e mesmo sem internet; gerar documentação padronizada sem conversão manual a partir de planilhas; preservar evidências e disponibilizar resultados quando a sincronização for concluída.

### 6.2 Participantes

- **Pool green4T**, lanes: `Coordenação/COR`, `Técnico de campo`, `Aplicativo FSM (automação)`, `Revisão/gestão` (revisão é recomendação proposta).
- **Pool Cliente:** receber relatório e, caso adotado, validar atendimento.
- Distinção BPMN: o aplicativo pode ocupar **lane de sistema no mesmo pool**, pois executa tarefas automatizadas; mensagens entre green4T e cliente devem usar **message flows entre pools**, não `sequenceFlow` entre pools.

### 6.3 Catálogo inicial TO-BE

| ID | Nome | Pred. | Responsável | Natureza | Condição/saída |
|---|---|---|---|---|---|
| T01 | Criar/atribuir OS | — | Coordenação | I | OS disponível |
| T02 | Preparar pacote offline da visita | T01 | FSM | A | Formulários, dados autorizados e OS salvos localmente |
| T03 | Confirmar disponibilidade local antes de entrar | T02 | Técnico | I | Check pré-visita completo |
| T04 | Executar inspeção/manutenção | T03 | Técnico | M/I | Etapa técnica executada |
| T05 | Registrar medições, testes e observações | T04/iterativo | Técnico | I | Registros no banco local |
| T06 | Capturar/vincular fotografias quando aplicável | T05/iterativo | Técnico | I | Fotos vinculadas à atividade/ativo |
| T07 | Persistir e validar campos localmente | T05,T06 | FSM | A | Dados persistidos sem internet |
| T08 | Finalizar checklist local e registrar pendências | T07 | Técnico | I | Atendimento pronto para envio |
| T09 | Identificar conectividade | T08 | FSM | A | Condição online/offline |
| T10 | Colocar alteração em fila local | T09 sem rede | FSM | A | Dados íntegros, pendentes de sincronização |
| T11 | Sincronizar registros e mídias | T09 com rede ou T10 após rede | FSM | A | Confirmação do servidor |
| T12 | Tratar falhas/conflitos de sincronização | Falha em T11 | FSM + responsável | A/I | Reenvio seguro ou revisão humana |
| T13 | Gerar PDF técnico a partir dos registros | T08 (local) e/ou T11 (final) | FSM | A | Relatório versionado |
| T14 | Revisar e aprovar relatório | T11,T13 | Gestor | I | Aprovado ou devolvido |
| T15 | Corrigir/complementar informações | Reprovação T14 | Técnico | I | Nova versão sincronizada |
| T16 | Enviar/disponibilizar relatório ao cliente | Aprovação T14 | FSM/coordenação | A/I | Relatório disponibilizado |
| T17 | Registrar entrega/encerramento | T16 | FSM/coordenação | A/I | Histórico atualizado |

### 6.4 Regras BPMN e exceções obrigatórias

1. **Preparação offline:** a visita sem rede exige dados e templates baixados *antes* da perda de conexão. Se isso não aconteceu, representar exceção clara (p.ex., reprogramar, obter pacote alternativo); não pressupor que tudo aparece offline magicamente.
2. **Modo avião:** T04–T08 devem completar sem qualquer chamada de rede obrigatória. Falta de internet **não bloqueia o atendimento**.
3. **Conectividade:** gateway exclusivo `Há internet?`; ramo `não` mantém a fila e espera evento de restauração de conexão, sem travar o técnico indefinidamente.
4. **Sincronização:** confirmar recebimento no servidor; falhas temporárias devem resultar em tentativas posteriores, evitando duplicação de registros (idempotência). A fila não pode ser descartada antes da confirmação.
5. **Conflitos:** se um mesmo atendimento for editado por várias partes, usar revisão de versão e resolução de conflitos, não sobrescrever silenciosamente.
6. **PDF:** diferenciar relatório **preliminar local** (opcional) de relatório **final disponibilizado** (idealmente após sincronização e revisão). Se o PDF for criado offline, o envio ao cliente ainda depende de canal disponível.
7. **Fotos:** anexos grandes devem ser armazenados e transmitidos de modo eficiente, podendo ser enviados em lotes sem bloquear o preenchimento.
8. **Revisão/aceite:** etapa proposta de governança, não observação comprovada do processo atual.
9. **Risco técnico crítico:** opcional gateway para ocorrência grave e escalonamento imediato, desde que não desvie o projeto para operação integral do data center.
10. **Sem redundância:** integração com PGI/CRM existente é hipótese de solução, não evidência de APIs internas ou arquitetura atual.

### 6.5 Desempenho e critérios verificáveis

Requisitos não funcionais: responsividade em dispositivo típico; baixo uso de memória; integridade local; operação com rede intermitente; controle de acesso; proteção das informações armazenadas; rastreabilidade de alterações; retenção de fotos e documentos conforme política aplicável; facilidade de treinamento.

Definir metas **como propostas sujeitas a calibração**, não como resultados atuais, por exemplo:

- completar o checklist de teste no modo avião;
- não perder medições após encerramento inesperado do aplicativo;
- preservar imagens associadas ao equipamento correto;
- sincronizar sem duplicação após perda/reestabelecimento de conexão;
- gerar PDF sem ajuste manual em Excel;
- medir `tempo de documentação`, `tempo até relatório disponível`, `percentual de sincronizações com sucesso`, `falhas por visita` e `completude das informações`.

## 7. Análise estruturada AS-IS → TO-BE, inspirada na LINFO2382

Em vez de elaborar apenas dois desenhos, produzir os seguintes artefatos:

### 7.1 Decomposição hierárquica

- **Workflow:** documentação de atendimentos técnicos em data centers.
- **Processos:** preparação, execução e registro, consolidação documental, revisão/entrega.
- **Tarefas:** unidades identificadas na seção 5/6 (criar OS, registrar medição, converter PDF etc.).

### 7.2 Catálogo de tarefas

Criar tabela Markdown completa, com colunas:

`ID | Tarefa | Predecessores | Descrição | Papel responsável | Natureza (M/I/A/Mec) | Dados de entrada | Saída | Justificativa da separação | Evidência/hipótese`.

Na coluna **justificativa**, utilizar os critérios ensinados na LINFO2382 quando se aplicarem: mudança de ator, local, hardware/software ou informação; decisão; espera; periodicidade; interrupção. Evitar artificialmente quebrar uma tarefa em microcliques.

### 7.3 Organização e papéis operacionais

Descrever unidades relevantes apenas até o nível comprovável/necessário (p. ex., coordenação/COR, equipe técnica, revisão documental, cliente). Criar matriz `Tarefa × Papel` usando `R` (executa), `A` (responde pelo resultado), `C` (consultado) e `I` (informado), com **RACI proposto**, não organograma oficial da empresa. Marcar atribuições não confirmadas.

### 7.4 Análise de padrões de workflow

Identificar padrões aplicáveis, sem tentar reproduzir toda a taxonomia de 40+ padrões da disciplina:

- sequência (registro → geração de relatório);
- repetição/iteração (uma lista de equipamentos/inspeções);
- escolha exclusiva (há internet? relatório aprovado?);
- execução paralela quando apropriado (transmissão assíncrona de fotos e continuidade de tarefas);
- espera por evento (conexão restabelecida);
- trabalho humano vs. automático;
- alocação por capacidade: técnicos habilitados para elétrica, automação, climatização e edificação, se relevante ao escopo;
- separação de funções: autor do relatório e aprovador, como regra proposta, se houver revisão.

Criar tabela `Padrão | Evidência no AS-IS | Aplicação TO-BE | Benefício esperado | Limitação/hipótese`.

### 7.5 Comparação explícita

Criar tabela com `Etapa | AS-IS relatado | TO-BE proposto | Mudança organizacional | Requisito tecnológico | Indicador de resultado`, incluindo pelo menos preenchimento, disponibilidade offline, anexos, PDF, revisão e entrega.

### 7.6 Critérios de consistência dos fluxos

- Sem caminhos sem saída não intencionais.
- Todo gateway exclusivo com condições explicitamente rotuladas.
- Ciclos de correção retornam à atividade adequada.
- Caminho offline reingressa no fluxo após sincronização bem-sucedida.
- Diferenciar execução humana, automática e evento de sistema.
- AS-IS não deve conter benefícios nem funcionalidades TO-BE.
- Atributos e tarefas não confirmados devem estar listados em `evidencia-e-hipoteses.md`.

## 8. Modelo 3 — BPMN do desenvolvimento do projeto de consultoria

**Este processo é separado da manutenção da green4T.** Serve para satisfazer a orientação do professor sobre *atores reais, papéis e processo usado pelo grupo*.

### 8.1 Atores reais e papéis sugeridos

| Ator | Papel proposto | Responsabilidades típicas |
|---|---|---|
| Gustavo Hess | Coordenação e auditoria **interna** | Coordenar escopo, validar fontes, revisar entregáveis e promover auditoria de LLMs |
| Igor Pontes Tresolavy | Análise de SI e soluções | Pesquisa de alternativas, requisitos de FSM e avaliação técnica |
| Mariana Dutra | Análise organizacional | Pesquisa da green4T, contexto, sistemas existentes e fontes públicas |
| Vinicius Viana | Análise de processos | Levantamento de relatos, tarefas, gargalos e modelagem BPMN |

A distribuição é **sugestão baseada em conversas e na apresentação preliminar**, não aprovação formal de cada integrante. O título “auditor” não implica independência externa: Gustavo deve ser descrito como **revisor/auditor interno**, e alguém que elaborou um artefato não deve ser seu único aprovador quando viável.

### 8.2 Fluxo sugerido

Início → organizar projeto/escopo → **paralelismo**: pesquisa documental (Mariana), levantamento do problema (Vinicius) e pesquisa de SI (Igor) → consolidar evidências (Gustavo) → gateway `Diagnóstico suficiente?` (se não, aprofundar pesquisas/entrevista) → elaborar diagrama Laudon & Laudon (grupo) → definir serviços de consultoria e solução (grupo/Igor) → produzir BPMN AS-IS/TO-BE (Vinicius com revisão dos demais) → cronograma e orçamento → auditoria crítica (Gustavo, segunda LLM e checagem humana) → gateway `Aprovado?` (se não, corrigir) → registrar decisões e tarefas no GitHub → entrega.

**Nota:** o diário de bordo no GitHub é contínuo durante o trabalho, não deve parecer uma atividade executada apenas no último dia. Representar essa obrigação em texto ou por subprocesso recorrente, caso o desenho principal fique complexo demais.

### 8.3 Entregáveis da consultoria

Entregáveis conforme orientação confirmada pelo grupo:

1. **Proposta de consultoria — 7 páginas impressas.** Objetivo: apresentar os serviços oferecidos para solucionar os desafios identificados. Deve conter **cronograma/atividades e preço, com planilha de custos**, conforme orientação adicional informada pelo grupo.
2. **Livro diário do grupo — GitHub.** Registro contínuo das atividades, decisões e evolução do trabalho.
3. **Processo utilizado, atores e papéis — 3 páginas impressas.** Descrever o processo utilizado pelo grupo para desenvolver o projeto, identificando seus integrantes e respectivos papéis. Este documento é separado da proposta de consultoria.

Análise segundo Laudon & Laudon, cronograma, estimativa de horas e preço (dados de exercício, não valores comerciais efetivos), BPMNs e documentação de fontes, prompts e auditoria são conteúdos de apoio à elaboração dos entregáveis; não constituem entregáveis adicionais nesta lista.

### 8.4 Definições de escopo confirmadas pelo grupo

- **Natureza:** simulação acadêmica de consultoria; não haverá contratação ou entrega efetiva à empresa, desenvolvimento de software ou piloto executado nesta entrega.
- **Foco:** melhorar o ciclo completo de documentação, do registro em campo à entrega do relatório. A evidência mais recente continua sendo o relato de 04/11/2026 já documentado.
- **Resultado pretendido:** especificação suficientemente detalhada para orientar uma futura implantação, incluindo requisitos, TO-BE, responsabilidades, arquitetura física, plano de implantação e planejamento do piloto. Lacunas de informação devem permanecer explícitas; o documento não equivale a uma especificação validada pela empresa.
- **Serviços:** diagnóstico e requisitos; avaliação de alternativas; desenho da solução e do processo futuro; planejamento do piloto e de sua avaliação. O piloto não será executado.
- **Direção preferida:** aplicação específica concebida pelo grupo, com funcionamento offline. Comparar com melhoria das planilhas e adoção/configuração de FSM para justificar a escolha. A preferência não comprova superioridade técnica; não atribuir a causa dos travamentos à quantidade de informação sem evidência causal.
- **Critérios prioritários:** integração ao fluxo e, quando documentadas, interfaces com sistemas; facilidade de uso; desempenho. Funcionamento offline permanece requisito central. Não presumir APIs ou integrações disponíveis.
- **Premissas do cenário:** participação de técnicos e responsáveis e acesso autorizado a exemplos de formulários, dispositivos e sistemas podem ser descritos como condições de uma execução hipotética, sem afirmar que foram obtidos. Restrições reais de orçamento, prazo, dispositivos e hospedagem não foram informadas; adotar premissas de exercício identificadas quando necessárias.
- **Custos:** apresentar preço e composição de custos da consultoria e, na medida do possível, estimativas separadas de desenvolvimento/configuração, implantação, integrações, migração, treinamento, infraestrutura e suporte. Essas estimativas não ampliam o escopo dos serviços oferecidos. Separar custos iniciais e recorrentes e explicitar bases, premissas e incertezas; não tratar estimativas como cotações.
- **Redação:** por autorização posterior do grupo, `consulting_docs/proposta.tex` contém uma proposta completa de sete páginas para revisão e adaptação pelos integrantes, incluindo estimativas acadêmicas explícitas.

### 8.5 Recorte da primeira versão da aplicação proposta

Definições confirmadas pelo grupo para orientar a especificação, sem descrever práticas empresariais como confirmadas:

- Receber/importar dados de atendimento já programado e preparar o pacote offline; criação, agendamento e atribuição de atendimentos ficam fora da primeira versão.
- Planejar adoção gradual e piloto restrito a uma área de manutenção e checklist representativo, a selecionar após levantamento; não presumir que uma aba corresponda a uma área. O piloto será apenas planejado nesta entrega acadêmica.
- Preencher campos estruturados, medições, observações, indicação de não aplicável e fotos opcionais por item, com salvamento local. Regras de aplicabilidade e obrigatoriedade deverão ser especificadas. Assinaturas não integram o escopo inicial por falta de informação sobre sua necessidade.
- Distinguir configuração do modelo (itens e regras) de preenchimento de uma instância pelo técnico. Prever configuração central por papel autorizado de coordenação, com versionamento e preservação do modelo associado a cada atendimento; responsabilidade é proposta, não prática confirmada.
- Manter revisão humana, aprovação ou devolução para correção antes da disponibilização final. Automatizar a geração do PDF a partir dos dados registrados, sem conversão manual intermediária em Excel. Validação local e sincronização continuam funções do sistema; não equivalem à aprovação automática do conteúdo técnico.
- Disponibilizar geração e download do PDF aprovado; envio automático e portal do cliente ficam fora da primeira versão. O envio ocorrerá por canal externo autorizado, sem afirmar que a aplicação comprova a entrega ao cliente.
- Prever importação/exportação inicialmente, sem presumir APIs corporativas. Especificar dados mínimos, formato, identificadores, validação e tratamento de duplicidades.
- Oferecer à coordenação lista de atendimentos, responsável, estado da documentação e histórico de relatórios; indicadores mais elaborados ficam para evolução.

### 8.6 Decisões de arquitetura confirmadas pelo grupo

- Tablet Android como referência proposta para o campo, com possibilidade de smartphone condicionada à avaliação; não é informação sobre equipamentos atuais da empresa.
- Aplicativo móvel para o técnico e interface web para coordenação e revisão.
- Ambiente central em nuvem, sem fornecedor definido; adequação à infraestrutura e às políticas reais depende de levantamento.
- Dimensionamento para levantamento posterior: não inventar número de técnicos, dispositivos, atendimentos ou volumes do piloto. Escolhas de arquitetura são propostas, não relatos da infraestrutura existente.
- Manter localmente os atendimentos necessários ao trabalho e prever remoção controlada após confirmação central de dados e anexos e período de retenção a definir. Preservar pendências e conflitos; relatórios e histórico ficam centralmente, com política própria de retenção.

- Autenticação e preparação dos atendimentos com conexão antes da visita; acesso offline aos dados preparados, com validade e tratamento de revogação a definir posteriormente.
- Falha ou perda do tablet: dados sincronizados poderão ser recuperados centralmente, conforme condições de recuperação; registros exclusivamente locais poderão ser perdidos. Planejar contingência sem prometer sua recuperação por backup central.
- Indisponibilidade central: manter registro local dos atendimentos preparados, respeitando validade de acesso; sincronização, revisão e geração final de PDF aguardam o retorno do serviço.

### 8.7 Avaliação de risco e decisão segundo o portfólio de sistemas

Usar a matriz da Figura 14.2 de Laudon & Laudon fornecida pelo grupo: benefícios potenciais para a empresa × risco do projeto. Edição e página pendentes. Distinguir essa avaliação da matriz de incidentes por probabilidade/impacto. Não fixar quadrante sem base para classificar benefícios e risco como altos/baixos. A recomendação é avançar com levantamento/especificação e condicionar futura implantação e expansão à avaliação de benefícios, custos, adesão e viabilidade. Controles técnicos são apoio, não a análise principal de portfólio. Referência aplicada em `docs/processos/riscos-e-decisao.md`, seção 7 da proposta e slides principais; controles detalhados em slide de apoio.

## 9. Integração com o diagrama de Laudon & Laudon

O **diagrama de Laudon & Laudon é a estrutura conceitual**, e os BPMNs demonstram como o processo operacional pode mudar. Criar `laudon-rastreabilidade.md` com esta matriz inicial:

| Dimensão | Diagnóstico e proposta |
|---|---|
| **Desafios de negócios** | Continuidade da prestação do serviço; documentação eficiente; lentidão/travamentos; falta de conectividade; rapidez na entrega de relatórios |
| **Gestão** | Metas de produtividade, prioridades, indicadores de documentação, critérios de qualidade e acompanhamento de pendências |
| **Organização** | Fluxo de preparação, registro no local, validação/revisão, responsabilidades por especialidade, capacitação e rotina de sincronização |
| **Tecnologia** | App leve, banco de dados local, sincronização, controle de acesso, captura de fotos e geração automática de PDF |
| **Sistema de informação** | Funcionalidade de FSM especializada no registro técnico; associada a CRM operacional/serviços e potencialmente integrada à PGI existente |
| **Soluções de negócios** | Redução **esperada** de tempo e retrabalho, registro viável sem internet, relatórios disponíveis mais cedo, histórico mais acessível e melhor apoio às decisões |

Para cada característica TO-BE, apontar **qual dor** motivou a proposta e **qual dimensão** a explica. Evitar tratar “continuidade da operação do data center” como efeito causal garantido do aplicativo de documentação; no máximo, contribuição indireta pelo acompanhamento mais eficiente.

## 10. Prompts de apoio — zero-shot, few-shot e análise fundamentada

### 10.1 Zero-shot — revisão de consistência

**Objetivo:** verificar a coerência entre AS-IS, TO-BE e Laudon.  
**Domínio:** SIG, BPMN e manutenção de data centers.  
**Contexto:** utilizar os arquivos produzidos pelo projeto e as evidências rotuladas.  
**Persona:** analista de processos com experiência em engenharia de serviços.  
**Atividade:** revisar as mudanças do processo e detectar etapas presumidas como reais sem confirmação.  
**Definições:** AS-IS = relatado; TO-BE = proposto; evidência ≠ hipótese.  
**Formato de saída:** tabela `Achado | Arquivo/elemento | Severidade | Evidência | Correção sugerida`.  
**Descrição de entrada:** catálogo de tarefas, BPMNs e notas de evidência.

### 10.2 Few-shot — classificação de evidências

**Objetivo:** padronizar a classificação das afirmações.  
**Domínio:** auditoria de modelos de processo.  
**Contexto:** um ex-colaborador descreveu procedimentos passados; alguns passos são propostas.  
**Persona:** curador de evidências.  
**Atividade:** classificar afirmações por origem.  
**Definições:** relato, fato público, hipótese, proposta.  
**Formato de saída:** tabela `Afirmação | Classificação | Justificativa | Ação`.  
**Descrição de entrada:** lista de afirmações dos arquivos do projeto.

**Exemplos de entrada/saída (few-shot):**

- Entrada: `O técnico preenchia a planilha no local da visita.` → Saída: `Relato | Ex-colaborador descreve prática observada | Verificar vigência atual`.
- Entrada: `O novo sistema deve funcionar sem internet.` → Saída: `Proposta | Requisito motivado por falha de solução anterior | Testar em modo avião`.
- Entrada: `Um gestor sempre aprovava cada relatório.` → Saída: `Hipótese | Fluxo não confirmado | Validar em entrevista`.

Agora classifique as afirmações efetivamente encontradas nos artefatos, sem inventar referências.

### 10.3 Análise em etapas (justificativa auditável)

**Objetivo:** explicar decisões de modelagem de forma verificável.  
**Domínio:** BPMN, melhoria de processos e SIG.  
**Contexto:** os dois fluxos da green4T.  
**Persona:** consultor de processos.  
**Atividade:** para cada mudança relevante, apresentar **(i)** evidência/hipótese, **(ii)** problema, **(iii)** alteração de processo, **(iv)** requisito do SI, **(v)** benefício esperado, **(vi)** método de validação.  
**Definições:** não solicitar nem revelar raciocínio interno privado de uma LLM; fornecer apenas justificativas e etapas explícitas.  
**Formato de saída:** matriz com as seis colunas acima.  
**Descrição de entrada:** catálogo AS-IS, catálogo TO-BE e matriz Laudon.

## 11. Prompt de auditoria com persona independente — segunda LLM

Copiar este bloco para outra LLM, juntamente com os documentos gerados:

> **Objetivo:** auditar a proposta de consultoria e os processos BPMN AS-IS/TO-BE da green4T.  
> **Domínio:** auditoria de Sistemas de Informação, gestão de processos, BPMN 2.0 e operação de serviços em campo.  
> **Contexto:** existem relatos históricos sobre uso de Excel, travamentos, conversão a PDF e falha de um aplicativo dependente de internet. O projeto propõe um FSM offline-first.  
> **Persona:** atue como **auditor externo cético e tecnicamente independente** da equipe autora; não presuma que a proposta está correta.  
> **Atividade:** aponte afirmações sem evidência, lacunas de processo, erros de notação BPMN, caminhos sem saída, integrações inventadas, riscos de segurança e benefícios indevidamente garantidos; avalie a relação com Laudon & Laudon.  
> **Definições:** separar relato, fonte pública, hipótese e proposta; não tratar ferramentas atuais como ausentes sem confirmação.  
> **Formato de saída:** tabela `ID | Gravidade (alta/média/baixa) | Artefato e elemento | Problema | Evidência ou ausência | Correção proposta`, seguida de um veredito `apto / apto com ressalvas / requer revisão`, com justificativa curta.  
> **Descrição de entrada:** arquivos BPMN, catálogo de tarefas, análise AS-IS/TO-BE, evidências e diagrama Laudon.

Depois da auditoria por outra LLM, a **equipe humana** deve avaliar os apontamentos, registrar se cada um foi `aceito`, `rejeitado` ou `pendente` e justificar. Uma LLM não valida fatos empresariais por si só.

## 12. Verificações de qualidade que o Codex deve executar

### 12.1 Validação técnica

- Verificar estrutura XML dos três `.bpmn`.
- Quando disponível, abrir/modelar com ferramenta BPMN 2.0 (BPMN.io, Camunda Modeler ou biblioteca instalada compatível).
- Validar referências (`sourceRef`, `targetRef`, IDs únicos, `laneSet`/`flowNodeRef`, `BPMNEdge`/`BPMNShape`).
- Garantir legibilidade e ausência de conexões espúrias ou sobreposições importantes nos diagramas renderizados.
- Garantir fluxo de mensagens entre pools distintos, e sequência de tarefas somente dentro do participante adequado.
- Quando não for possível renderizar, explicar no README e **não** marcar o diagrama como visualmente verificado.

### 12.2 Validação do conteúdo

- AS-IS e TO-BE são processos **operacionais da green4T**; o terceiro é o **processo acadêmico da equipe**.
- AS-IS não afirma como certeza o que é apenas hipótese.
- O preenchimento em Excel ocorre **durante a visita**, não somente depois.
- A tentativa anterior de aplicativo online é contextualizada corretamente e não inserida como tarefa obrigatória no fluxo Excel.
- No TO-BE, registro continua funcionando **sem internet**.
- Sincronização depende de rede, mas o registro e armazenamento local não.
- PDF pode ser gerado automaticamente; disponibilização ao cliente depende de revisão e canal conforme a proposta.
- Não inventar integrações com Salesforce, PGI, Grafana, coletores ou APIs.
- Não inventar tempo economizado, percentual de erros ou custos finais.
- Padrões do relatório LINFO2382 são usados como **referencial**, não como exigência de copiar redes de Petri.

### 12.3 Critérios mínimos de aceite

1. Três BPMNs editáveis em XML, com títulos claros e legíveis.
2. Catálogo de tarefas detalhado, com predecessores e natureza.
3. Matriz de atores/papéis e organização para processos operacionais e grupo.
4. Evidências, hipóteses e premissas explicitamente identificadas.
5. Análise comparativa AS-IS/TO-BE com consequências gerenciais e indicadores.
6. Relação clara com as seis dimensões Laudon & Laudon.
7. Auditoria documentada, incluindo limitações da análise e pendências de entrevista.
8. README apontando para os três diagramas e seus documentos.

## 13. Prioridades e limites para execução autônoma

**Prioridade 1:** arquivos BPMN AS-IS e TO-BE do processo de documentação de manutenção, com fontes editáveis e catálogo de tarefas.  
**Prioridade 2:** análise comparativa, padrões e integração com Laudon & Laudon.  
**Prioridade 3:** BPMN simplificado do processo de consultoria e papéis dos integrantes.  
**Prioridade 4:** SVGs, prévias Mermaid e melhoria da navegação do README.

**Não fazer automaticamente:** desenvolver aplicativo funcional, criar bancos de dados reais, buscar informação privada da green4T, supor credenciais/acessos internos, publicar informações confidenciais, escolher preços comerciais sem metodologia ou inventar entrevistas.

**Tratamento de incertezas:** prosseguir com hipóteses declaradas, quando possível. Perguntar apenas se faltar dado realmente indispensável para compor um diagrama coerente. Se uma biblioteca BPMN não estiver instalada, priorizar arquivos XML escritos e validados localmente; não instalar grandes dependências sem necessidade.

## 14. Instrução final ao Codex

**Execute agora a criação dos artefatos no repositório.** Primeiro inspecione seus arquivos e preserve a estrutura existente. Em seguida, gere os BPMNs e a documentação, usando o presente documento como especificação. Ao terminar, informe:

- árvore de arquivos criados/alterados;
- status de validação dos diagramas e ferramentas utilizadas;
- decisões de modelagem mais relevantes;
- suposições pendentes de validação com a empresa;
- sugestões de próximos commits e revisão do grupo.

A documentação precisa ser utilizável em uma proposta acadêmica de consultoria: **foco no processo empresarial e nas decisões de gestão**, não em implementação extensa de software.
