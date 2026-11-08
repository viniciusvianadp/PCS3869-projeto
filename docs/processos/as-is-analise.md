# Análise do processo AS-IS relatado

> A etapa de validação da análise AS-IS foi concluída pelo grupo e inclui o relato de 04/11/2026 sobre a estrutura com várias abas da planilha. O processo abaixo continua sendo uma representação baseada em relatos; não equivale a um procedimento oficial vigente confirmado pela empresa. Evidências, inferências e hipóteses são identificadas separadamente.

## 1. Cenário e fronteira

O workflow analisado é a documentação técnica de uma visita de manutenção. O escopo acadêmico prioriza manutenções preventivas e corretivas (P07); a fonte contextual também cita modalidades preditiva e evolutiva, sem demonstrar que todas usem o mesmo processo. O fluxo conhecido começa na necessidade/visita prevista e chega à disponibilização do relatório PDF ao cliente. Quem solicita, programa e atribui a visita, assim como eventual arquivamento ou encerramento formal, não foi descrito com detalhe suficiente para tratá-los como etapas confirmadas.

**Objeto de trabalho:** planilha Excel usada durante a visita, com várias abas que reúnem campos de análise de diferentes aspectos da manutenção; ao fim, um PDF é disponibilizado ao cliente. Essa estrutura foi descrita em nível geral (E16); o inventário de abas e campos não está disponível.

**Incluído:** execução e registro técnico em campo, interrupção por lentidão/travamento quando ocorre, preparação/conversão do documento e disponibilização do PDF.

**Fora do escopo:** monitoramento contínuo do data center, gestão integral da operação, faturamento e estoque, salvo interfaces que venham a ser confirmadas.

## 2. Participantes, papéis e usuários

As unidades e os papéis são delimitados. Não há evidência suficiente para representar o organograma oficial da Green4T.

| Participante/papel analítico | Trabalho no processo | Natureza da evidência |
|---|---|---|
| Técnico de campo | Executa a manutenção e usa a planilha para registrar dados durante a visita, consultando campos distribuídos em várias abas. | Atividade relatada diretamente (E01/E13/E16); divisão organizacional não detalhada. |
| Coordenação/COR | Poderia programar e atribuir a visita no início do fluxo. | Papel e regra são hipótese analítica (H01/H05), sem responsável confirmado. |
| Cliente/solicitante | Pode originar a necessidade de manutenção. | Iniciativa do cliente não foi confirmada para todos os atendimentos; início segue hipótese (H01). |
| Apoio documental | Poderia consolidar, converter ou enviar o PDF. | Conversão e disponibilização são relatadas; responsável específico é desconhecido (E03/H02). |
| Cliente | Recebe o PDF. | Recebimento relatado; aceite ou interação com a planilha não confirmados (E03/H04). |

Elétrica, automação, climatização e edificação são **especialidades/áreas de análise**, não unidades organizacionais comprovadas. O relato de 04/11 cita elétrica e climatização ao explicar as abas; o relato de 20/10 apresenta exemplos adicionais (E05/E07/E16). Capacidades, qualificação e regras de alocação de técnicos por especialidade não foram descritas. A distinção entre usuário direto (técnico que registra) e destinatário indireto do resultado (cliente) segue o modelo job/user; não se presume que o cliente opere o sistema.

Ver o [modelo de atores e papéis](atores-papeis.md) para a relação tarefa × papel e a RACI proposta.

## 3. Decomposição e categorização das tarefas

O processo é decomposto em preparação/atribuição, trabalho técnico com registro em Excel e fechamento documental. A tarefa é classificada por natureza: **M** manual, **I** interativa, **A** automática e **Mec** mecânica. A natureza descreve o trabalho modelado, não automatização existente.

| Nível de processo | Atividades/tarefas | Situação |
|---|---|---|
| Workflow: documentar atendimento de manutenção | A01–A08 | Fronteira analítica do estudo. |
| Preparar visita | A01–A02 | Início e papéis são hipóteses (H01). |
| Executar manutenção e registrar checklist | A03–A04, repetidas ao longo da visita | Parte mais bem sustentada: execução técnica e Excel durante visita; estrutura com várias abas relatada (E01/E05/E13/E16). |
| Tratar interrupção de registro | A05, se ocorrer | Lentidão/travamento relatados; recuperação e retomada não descritas (E02/E13). |
| Consolidar e entregar documentação | A06–A08 | PDF posterior e disponibilização relatados; consolidação separada é inferência; responsáveis/canal desconhecidos (H02/E03). |
| Arquivar/encerrar | A09 | Extensão possível do workflow, não observada/confirmada (H04). |

| ID | Tarefa no processo | Natureza | Ator/recurso | Entrada → saída | Status da base |
|---|---|---|---|---|---|
| A01 | Solicitar/programar manutenção | I | Coordenação/cliente* | Necessidade → visita prevista | Hipótese de início (H01). |
| A02 | Atribuir visita ao técnico | I | Coordenação* | Visita → técnico designado | Hipótese; regra de atribuição não conhecida (H01). |
| A03 | Inspecionar/executar manutenção | M/I | Técnico de campo | Escopo/equipamento → atividade e observações | Atividade relatada; especialidades exemplificadas (E05/E07). |
| A04 | Consultar e preencher campos da planilha/checklist em Excel durante a visita | I | Técnico + workbook com várias abas | Item/campos analisados → registro em Excel | Excel e abas/campos de análise relatados (E01/E13/E16); sequência interna desconhecida. |
| A05 | Tratar interrupção por lentidão/travamento, se ocorrer | I | Técnico* + planilha/computador | Arquivo lento/travado → estado de trabalho | Lentidão/travamento relatados (E02/E13); ação de recuperação e retomada não descritas. |
| A06 | Salvar/consolidar planilha antes da conversão | I | Responsável desconhecido | Workbook → arquivo de trabalho | Inferência operacional para conectar o relato Excel→PDF (H02). |
| A07 | Converter Excel em PDF | I | Responsável desconhecido | Workbook → PDF | Conversão posterior relatada (E03/E13). |
| A08 | Disponibilizar PDF ao cliente | I | Responsável/canal desconhecidos | PDF → documento disponibilizado | Disponibilização relatada; canal e responsável não identificados (E03). |
| A09 | Arquivar/encerrar atendimento | I | Responsável desconhecido | Entrega → registro encerrado | Não confirmado; fora do fim observado (H04). |

Predecessores, entradas/saídas, racional de separação e referências completas constam no [catálogo de tarefas](catalogo-tarefas.md). A programação/atribuição e A06/A09 são hipóteses ou inferências e devem ser lidas como tais no diagrama e no catálogo.

## 4. Modelo da tarefa composta: executar e registrar

No nível de detalhe suportado pelas fontes, a tarefa composta ocorre durante a visita:

1. O técnico inspeciona/executa uma atividade de manutenção em um equipamento ou sistema (A03).
2. Enquanto trabalha, consulta e registra informações na planilha Excel (A04). O workbook contém várias abas com campos de análise; o relato não confirma a correspondência exata entre cada aba, especialidade, ativo ou tipo de atendimento.
3. O trabalho prossegue pelos itens pertinentes à visita. A iteração por item é uma simplificação de modelagem compatível com o relato de registro durante a atividade, não uma regra formal de checklist confirmada.
4. Planilhas grandes podiam ficar lentas ou travar (A05). A recuperação, preservação do que foi digitado e eventual retomada não foram descritas; por isso, o caminho de exceção no BPMN é uma abstração e não especifica uma política conhecida.

### Estrutura conhecida da planilha e limites dos checklists

O relato de 04/11/2026 informa que a planilha tem várias abas, cada uma com informações relativas aos diferentes campos analisados nas manutenções, incluindo elétrica e climatização (E16). Não foram apresentados nomes/quantidade de abas, imagens ou cópia do workbook. Portanto, o modelo registra **abas que agrupam campos/checklists de análise**, mas não indica uma aba exclusiva por especialidade, uma sequência fixa ou campos obrigatórios.

O relato de 20/10/2026 oferece exemplos do conteúdo técnico que pode orientar a compreensão dos checklists: elétrica (tensão, corrente, potência, painéis, disjuntores, cabeamento e teste manual de geradores); automação (sensores de temperatura, umidade e vazamento, sistema de incêndio e monitoramento remoto); climatização (máquinas, testes e limpeza); edificação (estrutura e estanqueidade) (E07). Esses exemplos não substituem o inventário real dos campos. Os campos de RAT/OS, cliente, horário, status, recomendações, fotos, peças e riscos descritos na síntese do DOCX permanecem requisitos candidatos, não conteúdo comprovado da planilha (E14).

## 5. Sequência do workflow e padrões observáveis

O fluxo simplificado é: necessidade/visita prevista → solicitação/programação → atribuição → execução e registro iterativo em Excel → possível interrupção por lentidão → salvar/consolidar (inferência) → converter para PDF → disponibilizar ao cliente. A revisão formal, o aceite, o arquivamento e o encerramento não são acrescentados como caminhos confirmados.

| Padrão/categoria | Evidência no AS-IS | Interpretação e limite |
|---|---|---|
| Sequência | Excel é convertido posteriormente em PDF (E03). | Há uma transição documental; consolidação anterior é inferida. |
| Iteração/repetição | Registro acontece durante a visita e a planilha tem campos de análise em várias abas (E01/E13/E16). | A repetição por item/inspeção é uma abstração útil; quantidade, ordem e regra de seleção de abas não foram relatadas. |
| Escolha/execução de exceção | Lentidão/travamento pode ocorrer (E02/E13). | Gateway expressa ocorrência possível, não passo normal. Tratamento não conhecido; não se presume perda de dados. |
| Trabalho humano e recurso informacional | Técnico registra em Excel; não há automação atual confirmada nessa etapa (E01/E13/E16). | Natureza interativa. Não presumir validações automáticas do workbook sem inspecioná-lo. |
| Alocação/distribuição de trabalho (job/resource patterns) | Há áreas técnicas diferentes, mas nenhuma regra de oferta, distribuição, escolha, início, delegação ou reassociação de tarefas foi relatada. | Não é possível atribuir padrões do relatório VAR como RBA/push/pull ao processo atual. A matriz tarefa × papel é descritiva/proposta, não prova de mecanismo digital. |

Esta aplicação classifica apenas padrões sustentados por evidências sobre a Green4T. A análise ampliada está em [padrões de workflow](padroes-workflow.md).

## 6. Dores e mecanismo

| Dor/condição | Atividade afetada | Mecanismo relatado | Efeito possível | Base e limite |
|---|---|---|---|---|
| Desempenho do arquivo | Registro em Excel | Planilhas grandes podiam ficar pesadas, lentas ou travar. | Interrupção/esforço adicional durante a visita. | E02/E13; sem frequência, duração, perda ou causa técnica determinada. O número de abas não foi ligado causalmente à lentidão. |
| Complexidade de consulta/registro | Uso do workbook com várias abas | Várias abas reúnem campos analisados em especialidades diferentes. | Pode exigir localizar os campos pertinentes durante a atividade. | E16 confirma a estrutura geral; custo de navegação ou erro de preenchimento não foi relatado. |
| Fechamento documental | Conversão/entrega | Excel é convertido posteriormente em PDF. | Etapa adicional e dependência de ferramenta/tempo. | E03/E13; esforço e prazo não quantificados. |
| Conectividade | Aplicativo alternativo anterior | Síntese do grupo relata que o app dependia de internet e falhava em locais sem cobertura adequada. | Captura alternativa não funcionava sem conexão contínua. | E04; não reproduzido no trecho direto de conversa; não atribuir a falha ao Excel. |
| Qualidade/rastreabilidade e atraso | Registros/OS/relatório | Apresentações do grupo apontam incompletude, anexos dispersos, retrabalho e atraso. | Possível necessidade de padronização e revisão. | H07–H09; não comprovado nos relatos aqui citados nem medido. |

Não se conclui que o workbook produza registros incompletos, que a quantidade de abas cause lentidão, ou que haja atraso/retrabalho recorrente. Esses mecanismos exigem evidência própria.

## 7. Limites e próxima validação de detalhe

A validação da análise foi concluída pelo grupo e a descrição das abas foi incorporada. Isso não elimina lacunas que não foram respondidas na informação fornecida: papéis de programação/atribuição/encerramento, revisão dos relatórios, vínculo da OS com sistemas, recorrência de retrabalho/atraso, responsável pelo PDF, conteúdo completo dos checklists e regras internas. As perguntas Q01–Q04 e a rastreabilidade das respostas estão em [evidências e hipóteses](evidencia-e-hipoteses.md) e [validação e auditoria](validacao-e-auditoria.md).

Ver [BPMN editável](diagramas/green4t-manutencao-as-is.bpmn), [SVG](diagramas/green4t-manutencao-as-is.svg), [tarefas](catalogo-tarefas.md) e [atores/papéis](atores-papeis.md).
