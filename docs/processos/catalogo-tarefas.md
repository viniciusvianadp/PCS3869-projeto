# Catálogo de tarefas

Predecessores são precedência lógica simplificada, não tempos/dados empresariais confirmados. Execução e registro em campo são iterativos/concomitantes.

Obs.: Neste documento, o agente de IA utilizado explicita o catálogo de tarefas, utilizando uma estrutura baseada em um documento de referência.

## Decomposição hierárquica e modelos de tarefa

Aplicando a decomposição workflow → processo → tarefa ensinada em LINFO2382:

```text
Workflow: documentar atendimentos técnicos de manutenção em data centers
├── AS-IS relatado (validação de análise concluída no projeto)
│   ├── Preparar/atribuir visita [A01–A02; início hipotético]
│   ├── Executar e registrar no campo [A03–A05; ciclo por inspeção]
│   └── Consolidar e entregar documento [A06–A09; final parcialmente hipotético]
├── TO-BE proposto
│   ├── Preparar atendimento e pacote offline [T01–T04]
│   ├── Executar e registrar localmente [T05–T10; ciclo por item]
│   └── Sincronizar, revisar e entregar [T11–T19]
└── Workflow acadêmico separado: condução da consultoria [G01–G14]
```

**Modelo da tarefa composta “executar e registrar visita” (AS-IS):** para cada equipamento/inspeção, técnico inspeciona/executa → registra dados na planilha durante a visita → gateway (ponto de decisão BPMN) verifica se há outro item e retorna à inspeção ou encerra a lista. Lentidão/travamento pode interromper esse ciclo, mas seu tratamento não está documentado; eventual retomada aparece como hipótese no BPMN. O registro não é uma fase posterior obrigatória a toda a execução.

**Modelo da tarefa “capturar e fechar visita” (TO-BE):** para cada item, técnico inspeciona → registra medições → vincula foto quando aplicável → sistema persiste/valida localmente; gateway repete para o próximo item ou encaminha ao fechamento do checklist. Depois, a escolha online/offline governa somente sincronização e entrega: offline conserva a fila até a rede retornar. Esta decomposição expõe atores, software, informação, decisão e espera significativos sem descer a cliques de interface.

O material de referência trata tarefa como unidade lógica significativa, indivisível no nível escolhido e normalmente associada a um recurso. A atomicidade é relativa ao escopo: separar registro da inspeção é útil aqui porque muda a interação/software e a informação produzida, mantendo explícito que ambos ocorrem juntos no tempo. A coluna “Justificativa” aponta os critérios de separação aplicáveis (mudança de ator, local, recurso humano/técnico, informação, decisão, espera ou interrupção); diferenças de periodicidade não foram inventadas quando não há evidência.

### Conteúdo de registro: observado versus candidato

O relato de 04/11/2026 acrescenta que a planilha de manutenção contém **várias abas** com informações sobre diferentes campos analisados, incluindo especialidades como elétrica e climatização (E16). A conversa foi geral: não foram identificados nomes/quantidade de abas, correspondência exclusiva entre aba e especialidade, campos, obrigatoriedade, ordem ou validações. Assim, A04 passa a ser descrita como consulta e preenchimento do workbook com várias abas, sem inventar conteúdo ou sequência interna.

Os relatos de 20/10/2026 listam exemplos de atividade/verificações por especialidade: **elétrica** (tensão, corrente, potência, painéis, disjuntores, cabeamento e geradores); **automação** (sensores de temperatura, umidade e vazamento, incêndio e monitoramento remoto); **climatização** (máquinas, testes e limpeza); **edificação** (estrutura e estanqueidade) (E07). São exemplos de campos/itens analisados, não transcrição dos checklists nem prova de que todos os itens estejam em abas separadas ou sejam obrigatórios em toda visita.

**Modelo da tarefa A04 (nível composto):** contexto = técnico de campo durante inspeção/manutenção; entrada = item/equipamento e campos analisados na atividade; ação = consultar e preencher informações pertinentes na planilha Excel de várias abas; saída = registro da visita no workbook; recurso = técnico + Excel; natureza = interativa (I). A tarefa pode se repetir ao longo da visita. O relato não esclarece a escolha da aba, validações, ordem de preenchimento ou como tratar campos não aplicáveis; esses aspectos não são adicionados ao fluxo como regras.

A síntese/proposta da documentação preliminar do grupo sugere campos para um RAT/OS: identificação do atendimento e cliente/local, técnico, horários, tipo de serviço, ativo, problema, procedimentos, medições/resultados, status (concluído/parcial/pendente), recomendações e validação do cliente. Cita ainda fotos, peças utilizadas e riscos. Esses são **campos candidatos para elicitação**, não formulário Green4T confirmado. Usar os itens aplicáveis como requisitos de T06/T07/T09; submeter validação do cliente e dados pessoais a revisão de processo, segurança e confidencialidade.

## AS-IS relatado

| ID | Tarefa | Pred. | Descrição | Papel | Nat. | Entrada → saída | Justificativa | Base |
|---|---|---|---|---|---|---|---|---|
| A01 | Solicitar/programar manutenção | — | Definir necessidade e visita. | Coordenação/cliente* | I | Necessidade → visita prevista | Decisão/possível ator distinto | H01 |
| A02 | Atribuir visita ao técnico | A01 | Direcionar técnico com competência apropriada. | Coordenação* | I | Visita → técnico designado | Mudança de ator/alocação | H01; E05 lista áreas, não escala |
| A03 | Executar inspeção/manutenção | A02 | Realizar atividade técnica no local nas especialidades incluídas no atendimento; os exemplos de análise orientados pela planilha estão descritos acima. | Técnico de campo; especialidade/capacidade específica não mapeada à escala | M/I | Escopo/equipamento → execução e campos observados | Mudança de local/hardware e julgamento | E01/E05/E07/E16 |
| A04 | Consultar e preencher planilha/checklists em Excel | A03 iterativo/concomitante | Registrar informações durante a visita em workbook com várias abas e campos relativos a análises como elétrica e climatização. Conteúdo e sequência internos das abas não foram detalhados. | Técnico | I | Equipamento/inspeção e valores observados → registro em aba(s) da planilha | Mudança de informação/software; repetição por inspeção/campo | E01/E07/E13/E16 |
| A05 | Tratar lentidão/travamento se ocorrer | A04 | Exceção/interrupção quando arquivo ou computador fica lento/trava; modo de recuperação ou retomada não está documentado. | Técnico* | I | Arquivo em uso → estado a confirmar | Exceção, não caminho normal | E02; retorno ao fluxo é hipótese |
| A06 | Salvar/consolidar planilha | A04 | Persistir o arquivo antes da conversão. | Técnico/apoio* | I | Planilha → arquivo de trabalho | Mudança de estado; inferência necessária | H02 |
| A07 | Converter para PDF | A06 | Produzir PDF para entrega. | Responsável desconhecido | I | Excel → PDF | Mudança de formato | E03 |
| A08 | Enviar/disponibilizar | A07 | Entregar ao cliente por canal desconhecido. | Responsável desconhecido | I | PDF → disponibilização | Mudança de ator/canal | E03; canal hipótese |
| A09 | Arquivar/encerrar | A08 | Encerrar/preservar documentação, se aplicável. | Responsável desconhecido | I | Entrega → estado encerrado | Mudança de estado | H04 |

## TO-BE proposto

| ID | Tarefa | Pred. | Descrição | Papel | Nat. | Entrada → saída | Justificativa | Base |
|---|---|---|---|---|---|---|---|---|
| T01 | Importar atendimento já programado | — | Receber a visita e o técnico já definidos fora da aplicação; criação, agendamento e atribuição ficam fora do recorte da primeira versão. | Coordenação | I | Atendimento programado → atendimento importado | Mudança de sistema/fronteira de importação | Proposta (DEC-12); OS atual não presumida |
| T02 | Preparar pacote offline | T01 | Baixar templates e dados autorizados. | FSM | A | Atendimento → pacote local | Software/local e pré-condição | P02 |
| T03 | Confirmar pacote | T02 | Técnico verifica dados antes de entrar em área sem rede. | Técnico | I | Pacote → pronto/exceção | Decisão/local | P02 |
| T04 | Resolver pacote ausente | T03 não | Obter pacote ou reagendar/seguir alternativa autorizada. | Coordenação+técnico | I | Ausência → pronto ou reagendado | Exceção/espera | Proposta, política a validar |
| T05 | Executar manutenção | T03 sim | Executar inspeção por item/especialidade. | Técnico | M/I | Escopo → serviço | Julgamento e iteração | E05; proposta |
| T06 | Registrar medições/observações localmente | T05 iterativo | Capturar os campos validados para a especialidade, ativo e tipo de atendimento, sem chamada de rede obrigatória. | Técnico | I | Leituras/testes → registro local | Informação/software | P01/P02/P05 |
| T07 | Capturar foto quando aplicável | T05/T06 | Vincular imagem ao equipamento/campo correspondente, respeitando autorização e confidencialidade. | Técnico | I | Imagem → anexo local | Mudança de informação; condicional | P01/P05 |
| T08 | Persistir/validar localmente | T06/T07 | Salvar e validar campos/referências offline. | FSM | A | Registros → dados íntegros locais | Software/controle | P02 |
| T09 | Finalizar checklist/pendências | Gmore (sem itens) | Confirmar conclusão local e status (concluído, parcial ou pendente), recomendações e campos aplicáveis. | Técnico | I | Dados → pronto para sync | Decisão/estado | Proposta P05 |
| T10 | Gerar prévia local, opcional | T09 | PDF marcado como não sincronizado, se permitido. | FSM | A | Dados locais → prévia | Formato/estado | P03; regra a validar |
| T11 | Verificar conectividade | T09 | Detectar rede disponível. | FSM | A | Estado de rede → ramo | Decisão automática | P02 |
| T12 | Manter fila/aguardar rede | T11 offline | Preservar dados e esperar reconexão sem bloquear técnico. | FSM | A | Fila local → pendente preservada | Espera por evento | P02/P04 |
| T13 | Sincronizar/confirmar | T11 online ou T12 rede restaurada | Enviar dados/anexos; remover da fila só após recibo. | FSM | A | Fila → recibo servidor | Mudança de rede/estado | P04 |
| T14 | Resolver falha/conflito | T13 falha | Repetir falha temporária; resolver divergência explicitamente. | FSM+responsável* | A/I | Erro/versões → reenvio ou resolução | Decisão/interrupção | P04; política a definir |
| T15 | Gerar relatório final | T13 confirmado | Gerar PDF versionado dos dados sincronizados. | FSM | A | Dados → PDF final | Formato/estado | P03 |
| T16 | Revisar relatório | T15 | Aprovar ou devolver. | Revisor* | I | PDF → aprovado/devolvido | Decisão/separação proposta | H03/P03 |
| T17 | Corrigir informação | T16 devolvido | Corrigir com trilha e sincronizar nova versão. | Técnico+FSM | I/A | Pendências → versão corrigida | Ciclo de correção | Proposta |
| T18 | Baixar PDF aprovado e enviar por canal externo | T16 aprovado | Baixar o PDF aprovado e enviá-lo por canal externo autorizado; a aplicação não envia automaticamente nem comprova o recebimento. | Coordenação* | I | PDF aprovado → PDF enviado | Ator/canal | Proposta (DEC-12); canal a validar |
| T19 | Registrar encerramento | T18 | Marcar o atendimento como encerrado e preservar o histórico conforme política. | Coordenação/FSM* | I/A | PDF enviado → atendimento encerrado | Mudança de estado | Proposta (RF06); não aparece como tarefa no BPMN TO-BE |
