# Livro diário do projeto

Projeto final de PCS3869, Sistemas de Informação para Engenharia (2026), do grupo formado por Gustavo Hess, Igor Pontes Tresolavy, Mariana Dutra e Vinicius Viana. O tema é a documentação técnica das manutenções da green4T em data centers, tratada como uma proposta de consultoria em SIG. O grupo apresentou o projeto em aula em 17/11/2026 e entrega os documentos impressos em 01/12/2026. O projeto vale 30% da média, com 0,2 para o texto e 0,1 para a apresentação.

Versão v12, de 30/11/2026.

O diário registra o que o grupo fez, quando fez e o que decidiu. As primeiras entradas foram escritas depois dos fatos, a partir das apresentações, dos documentos e do histórico de commits, e por isso algumas datas aparecem como intervalo; a partir de D12 o registro acompanha o trabalho mais de perto.

## Como ler

A tabela da linha do tempo resume cada entrada com a data do fato, quando a atividade aconteceu, e a do commit, quando o material entrou no GitHub. As duas nem sempre coincidem, e boa parte do material de outubro e do começo de novembro só foi versionada em 08/11. O relato completo de cada entrada, com participantes, evidências e decisões, está em [entradas detalhadas](livro-diario-entradas.md).

As datas das aulas vêm do cronograma oficial da disciplina (`Cronograma.pdf`, que não está no repositório), e os códigos E, H, Q e P remetem à tabela de [evidências e hipóteses](evidencia-e-hipoteses.md). Informantes externos aparecem só como "ex-colaborador" ou "funcionário", e o diário não registra nomes, contatos, clientes nem dados operacionais (DEC-10).

## Linha do tempo

| ID | Data do fato | Commit | Atividade |
|---|---|---|---|
| [D01](livro-diario-entradas.md#d01) | 20/10/2026 | 08/11 (`ef9dbc2`) | Relatos de ex-colaboradores sobre o registro das manutenções |
| [D02](livro-diario-entradas.md#d02) | 20/10/2026 | 08/11 (`ef9dbc2`) | Pré-projeto revisado e orientações da entrega |
| [D03](livro-diario-entradas.md#d03) | 27/10/2026 | 08/11 (`ef9dbc2`) | Apresentação preliminar (Aula 9) |
| [D04](livro-diario-entradas.md#d04) | 27/10/2026 | 27/10 (`787f488`, `866dbe7`) | Criação do repositório e processo preliminar do grupo |
| [D05](livro-diario-entradas.md#d05) | entre 01/11 e 08/11 | 08/11 (`ef9dbc2`) | Apresentação "Proposta de Consultoria SIG" |
| [D06](livro-diario-entradas.md#d06) | 03/11/2026 | 08/11 (`ef9dbc2`) | Revisão documental com Codex |
| [D07](livro-diario-entradas.md#d07) | 04/11/2026 | 08/11 (`ef9dbc2`) | Conversa com funcionário sobre a planilha |
| [D08](livro-diario-entradas.md#d08) | até 08/11 | 08/11 (`ef9dbc2`) | Análise AS-IS e documentos de apoio |
| [D09](livro-diario-entradas.md#d09) | até 08/11 | 08/11 (`c9c9412`) | Análise TO-BE e comparação AS-IS × TO-BE |
| [D10](livro-diario-entradas.md#d10) | até 08/11 | 08/11 (`645a570`) | Diagramas TO-BE |
| [D11](livro-diario-entradas.md#d11) | 15/11/2026 | 15/11 (`700b91e`, `70b634a`) | Revisão do repositório e livro diário v2 |
| [D12](livro-diario-entradas.md#d12) | até 16/11 | 16/11 (`0b561b4`) | Rascunho da proposta, BPMNs refeitos e análise de risco |
| [D13](livro-diario-entradas.md#d13) | até 17/11 | 17/11 (`4deb0f5`) | Cronograma de desenvolvimento da solução |
| [D14](livro-diario-entradas.md#d14) | 21/11/2026 | 21/11 (`9a9f407`) | Conferência do repositório e livro diário v3 |
| [D15](livro-diario-entradas.md#d15) | 29/11/2026 | 29/11 (`a281851` a `7c6ea9d`) | Aviso, arquitetura, seção 7 e diagrama de Laudon |
| [D16](livro-diario-entradas.md#d16) | 29 e 30/11/2026 | 30/11 (`46cf114`, `b83d854`, branch) | Seção 6 e proposta organizada por gestão, organização e tecnologia |
| [D17](livro-diario-entradas.md#d17) | 30/11/2026 | 30/11 (`8318362`, `6ab1a4b`, branch) | Documento de processo, atores e papéis e BPMN do grupo redesenhado |
| [D18](livro-diario-entradas.md#d18) | 30/11/2026 | 30/11 (`e8be147`, branch) | Revisão do livro diário para a entrega |
| [D19](livro-diario-entradas.md#d19) | 30/11/2026 | 30/11 (`b229012`, branch) | Auditoria externa com o Gemini e correções |
| [D20](livro-diario-entradas.md#d20) | 30/11/2026 | 30/11 (`5b16cb7`, `44308d4`, branch) | Revisão geral para a impressão |
| [D21](livro-diario-entradas.md#d21) | 30/11/2026 | 30/11 (`4afc6bc`, `2ebbef9`, branch) | Ajuste do diagrama de Laudon e identificação do modelo usado na seção 7 |
| [D22](livro-diario-entradas.md#d22) | 30/11/2026 | 30/11 (`205d800`, branch) | Cronograma da consultoria em sete semanas |
| [D23](livro-diario-entradas.md#d23) | 30/11/2026 | 30/11 (`9f8707c`, branch) | Revisão de Vinicius, conferência dos custos e diário em dois arquivos |
| [D24](livro-diario-entradas.md#d24) | 17/11/2026 | 30/11 (branch) | Apresentação do projeto em aula, registrada em 30/11 |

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
| DEC-29 | 30/11/2026 | Trocar a avaliação de alternativas de duas semanas por um ponto de decisão no fim de S3, sem pesquisa extensa de fornecedores, cotações ou prova de conceito, e reduzir a consultoria para sete semanas | A avaliação tomava tempo demais no cronograma, e a pesquisa de mercado detalhada fica para depois da escolha da alternativa | D22 |
| DEC-30 | 30/11/2026 | Deixar no diário a tabela das entradas, as decisões, o uso de IA, as fontes e as pendências e passar o relato de cada entrada para um segundo arquivo, sem a linha do tempo em Mermaid | Pedido de Vinicius na revisão, porque o diário estava longo e o Mermaid ficava ilegível | D23 |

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
| 30/11/2026 | Codex | Atualização dos valores da proposta e da planilha de custo depois da mudança de cronograma | D22 |
| 30/11/2026 | Claude (Anthropic), via Claude Code | Conferência dos custos recalculados, separação do diário em dois arquivos, correção das datas de apresentação e entrega e v11 e v12 deste diário | D23, D24 |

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

### Entrega, em 01/12

- Concluir a revisão do grupo sobre a proposta, o [documento de processo, atores e papéis](../../process_docs/processo.pdf), este diário e a [classificação dos achados da auditoria](auditoria-externa.md). Vinicius revisou o material em 30/11 (D23), e Mariana concordou com a mudança de cronograma (D22).
- Fazer o merge do branch `documento-processo`, que reúne todo o trabalho, na `main`.
- Dar ao professor acesso ao repositório, que é privado.

### Diário

- Confirmar a data de D03, o dia de D05, quem participou de D07 e quem produziu o conteúdo de D08 a D10 e D12.

### Levantamento, ainda sem resposta

- Q01 a Q04: quem programa, atribui e encerra a visita, se e como os relatórios são revisados, se a OS tem vínculo com algum sistema e se retrabalho e atraso são frequentes.
- Estrutura das abas e dos checklists, caso haja acesso autorizado à planilha.
- Conferir em fonte primária as informações públicas sobre PGI, DCIM/COR, Salesforce e os números de porte da empresa.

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
| v9 | 30/11/2026 | Gustavo Hess (`44308d4`) | Resultado da leitura independente final em D20 e ajuste da descrição dos papéis no documento de processo |
| v10 | 30/11/2026 | Mariana Dutra (`2ebbef9`) | Entrada D21 (ajuste do diagrama de Laudon e modelo usado na seção 7), tabela de uso de IA atualizada e duas pendências resolvidas |
| v11 | 30/11/2026 | Gustavo Hess (`9f8707c`) | Entradas D22 (cronograma em sete semanas) e D23 (revisão de Vinicius, conferência dos custos e diário em dois arquivos), decisões DEC-29 e DEC-30, relato das entradas movido para `livro-diario-entradas.md`, linha do tempo em Mermaid retirada, datas de apresentação retiradas da abertura e pendências atualizadas |
| v12 | 30/11/2026 | Gustavo Hess | Abertura com a apresentação em 17/11 e a entrega dos documentos impressos em 01/12, entrada D24 e ajustes correspondentes no documento de processo |
