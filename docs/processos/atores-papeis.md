# Atores, papéis e responsabilidades

Os papéis operacionais são analíticos, não cargos/unidades oficiais confirmados. RACI: R executa; A responde pelo resultado; C consultado; I informado. Atribuições com `*` são presumidas/propostas.

## Organização conceitual

| Papel | Escopo | Situação |
|---|---|---|
| Coordenação/COR | Programar, atribuir e acompanhar visita | Nome/fronteira a confirmar |
| Técnico de campo | Executar inspeção/manutenção e registrar em Excel durante a visita, consultando várias abas/campos (A03–A04) | Execução e registro atribuídos a técnicos nos relatos; divisão por função interna não detalhada (E01/E13/E16) |
| Apoio documental | Consolidar/converter/enviar | Responsável desconhecido |
| Aplicativo FSM | Persistir, validar, sincronizar e gerar PDF | Sistema futuro, não atual confirmado |
| Revisor/gestor | Revisar/devolver/aprovar | Hipótese/proposta, não prática confirmada |
| Cliente | Receber; eventual aceite | Recebimento relatado; aceite formal hipótese |

## Unidades, papéis funcionais e usuários

Unidade organizacional, papel e usuário do sistema são conceitos distintos. As fontes não permitem desenhar o organograma da Green4T; as unidades abaixo são apenas fronteiras analíticas do processo. A planilha com várias abas é um artefato de trabalho, não um ator.

| Grupo/papel | Relação com o processo e informação | Classificação e base |
|---|---|---|
| Técnico de campo | Executa a manutenção e interage com a planilha Excel durante a visita; nela consulta/registra campos analisados em várias abas. | Usuário operacional direto e principal ator observado (E01/E13/E16). |
| Capacidades por especialidade | Elétrica, automação, climatização e edificação orientam tipos de manutenção e itens analisados. | Categorias de conhecimento/escopo, não unidades nem cargos confirmados; nenhuma regra de habilitação ou atribuição foi relatada (E05/E07/E16). |
| Apoio documental | Poderia consolidar, converter ou enviar o PDF. | Papel analítico possível; uso da planilha e responsabilidade por etapa não confirmados (H02/E03). |
| Coordenação/COR | Poderia programar/atribuir a visita. | Papel analítico hipotético; sem unidade oficial ou regra de atribuição confirmada (H01/H05). |
| Cliente | Recebe o PDF disponibilizado. | Participante externo/recipiente do resultado; acesso direto à planilha ou interação com sistema não confirmados (E03). |

O vínculo tarefa × papel da matriz RACI abaixo aplica a modelagem de jobs/users apenas no nível sustentado pelas fontes: A03/A04 ficam com o técnico; tarefas documentais permanecem sem responsável identificado. As colunas de revisão, coordenação e FSM futuro são propostas ou hipóteses, não a descrição de usuários reais do processo atual.

## RACI operacional proposto

| Tarefa | Coord. | Técnico | Apoio | FSM futuro | Revisor | Cliente |
|---|---:|---:|---:|---:|---:|---:|
| A01 Solicitar/programar | A/R* | I | — | — | — | C* |
| A02 Atribuir | A/R* | I | — | — | — | — |
| A03 Executar | I | A/R | — | — | — | C* |
| A04 Registrar Excel | — | A/R | — | — | — | — |
| A05 Tratar lentidão | — | R* | C* | — | — | — |
| A06 Consolidar | — | R* | A/R* | — | — | — |
| A07 Converter PDF | — | C* | A/R* | — | — | — |
| A08 Entregar | A/R* | — | R* | — | — | I |
| A09 Arquivar/encerrar | A* | — | R* | — | — | I* |
| T01 Importar atendimento | A/R | I | — | C | — | — |
| T02 Preparar offline | A | I | — | R | — | — |
| T03 Confirmar pacote | I | A/R | — | C | — | — |
| T04 Resolver ausência | A/R | C | — | C | — | I* |
| T05 Executar | I | A/R | — | — | — | C* |
| T06 Registrar local | — | A/R | — | C | — | — |
| T07 Foto aplicável | — | A/R | — | C | — | — |
| T08 Persistir/validar | — | C | — | A/R | — | — |
| T09 Finalizar checklist | I | A/R | — | C | — | — |
| T10 Prévia opcional | — | I | — | A/R | C* | — |
| T11 Conectividade | — | I | — | A/R | — | — |
| T12 Fila/espera | — | I | — | A/R | — | — |
| T13 Sincronizar | I | I | — | A/R | — | — |
| T14 Falha/conflito | A* | C | — | R | C* | — |
| T15 PDF final | I | — | C | A/R | — | — |
| T16 Revisar | I | C | — | C | A/R* | — |
| T17 Corrigir | I | A/R | — | C | C | — |
| T18 Baixar e enviar PDF | A/R* | — | C* | R* | I | I |
| T19 Encerrar | A* | I | C* | R* | — | I |
