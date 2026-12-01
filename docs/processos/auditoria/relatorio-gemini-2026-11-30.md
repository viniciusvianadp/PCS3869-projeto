# Relatório de Auditoria Externa e Independente
**Projeto:** Consultoria em Sistemas de Informação Gerenciais (SIG) para green4T  
**Disciplina:** PCS3869 — Sistemas de Informação para Engenharia (2026)  
**Entregáveis Auditados:** Proposta de Consultoria (`proposta.pdf`), Documento de Processo, Atores e Papéis (`processo.pdf`), Livro Diário (`livro-diario.md`), Diagrama de Laudon (`diagrama_laudon.png`) e Planilha de Custos (`planilha_custos.csv`).  
**Data:** 30 de novembro de 2026  

---

## 1. Visão Geral da Auditoria

Esta auditoria foi realizada sob a perspectiva de um **auditor externo cético e tecnicamente independente**. O objetivo é identificar fragilidades metodológicas, contradições entre entregáveis, erros de notação formal (BPMN), problemas de precificação e lacunas de evidência antes da submissão final do trabalho.

### Resumo dos Achados
- **Total de problemas apontados:** 12
- **Gravidade Alta:** 4 (circularidade na escolha da solução, erro semântico de paralelismo/loop no BPMN, falhas de legibilidade/associação no BPMN, e encerramento precoce da validação do AS-IS).
- **Gravidade Média:** 6 (método tributário/premissas de custo, assimetria no escopo de serviços vs. cobrança, desalignmento gráfico na tabela de requisitos, divergências de datas/evolução de papéis, reconstrução retrospectiva do diário, e extrapolações no Diagrama de Laudon).
- **Gravidade Baixa:** 2 (erros gramaticais/pontuação e caractere grego em título BPMN).

---

## 2. Tabela Integrada de Problemas e Recomendações

| ID | Gravidade | Documento, Seção e Trecho | Problema Detectado | Evidência ou Ausência Dela | Correção Proposta |
|---|---|---|---|---|---|
| **AUD-01** | **Alta** | `proposta.pdf`<br>Seção 2.2 e 3.1 | **Circularidade argumentativa na escolha da alternativa.** A proposta recomenda a Aplicação Própria, mas a Seção 2.2 admite que a comparação serve para "justificar a escolha" e a Seção 3.1 reconhece que a opção "não demonstra superioridade comercial ou técnica sobre produtos existentes". | Não há cotação/análise de FSMs de mercado, nem medição de custo de migração ou gargalos reais das planilhas. Fontes resumem-se a relatos pontuais (`E01`–`E04`, `E13`, `E16`). | Apresentar a aplicação própria como uma *hipótese de trabalho/direção a aprofundar* no estudo de consultoria, e não como uma escolha conclusiva já justificada antes do levantamento detalhado. |
| **AUD-02** | **Alta** | `processo.pdf`<br>Seção 1.4 (BPMN, p. 2) | **Erro semântico de BPMN 2.0 (Gateway Paralelo com Loop).** O gateway convergente `+` recebe 3 fluxos: os 2 ramos paralelos e o fluxo de retorno de exceção (`AS-IS validado? = não`). Em BPMN 2.0, um gateway `+` trava aguardando todos os ramos. | Notação BPMN 2.0 oficial. A mistura de paralelismo com fluxo de desvio/loop invalida a execução lógica do processo. | Redirecionar o fluxo de retorno do desvio `não` para um ponto anterior ao gateway divergente `+` ou diretamente para a tarefa de validação, sem passar pelo losango de junção paralela. |
| **AUD-03** | **Alta** | `processo.pdf`<br>Seção 1.4 (BPMN, p. 2) | **Associações de dados sem semântica e duplicação gráfica.** O elemento `DataStore` (Repositório GitHub) conecta tarefas por linhas pontilhadas sem direção de fluxo de dados (entrada/saída). Há rótulos e elementos sobrepostos no PDF. | Especificação BPMN 2.0. O repositório armazena código e documentos (`D04`, `D08`, `D17`), mas o diagrama não especifica os artefatos de entrada/saída. | Adicionar setas direcionadas nas associações de dados especificando quais artefatos entram/saem, e refazer o export do PDF limpando elementos gráficos duplicados. |
| **AUD-04** | **Alta** | `livro-diario.md`<br>Entradas `D07`, `DEC-06` e Pendências | **Contradição no encerramento do AS-IS.** O livro diário afirma que a validação do AS-IS foi encerrada em 04/11 (`DEC-06`), mas o próprio diário e a `proposta.pdf` (Seção 1) admitem que `Q01` a `Q04`, regras e checklists continuam sem resposta. | Tabela de evidências (`evidencia-e-hipoteses.md`, `E16`, `Q01`–`Q04`). A conversa de 04/11 foi genérica e não confirmou o fluxo nem os campos. | Reclassificar `DEC-06` como "conclusão da etapa de diagnóstico preliminar", ressaltando que o mapeamento detalhado do AS-IS é a primeira entrega da consultoria contratada. |
| **AUD-05** | **Média** | `proposta.pdf` (Seção 6.1) e `planilha_custos.csv` | **Mecanismo de tributação e premissas arbitrárias de preço.** O cálculo de tributos de 15% usa fórmula "por dentro" (`gross-up`), resultando em R$ 10.448,19 (diferente de 15% direto sobre serviços = R$ 8.880,96), sem aviso no texto. O divisor de 182 h/mês e o CBO idêntico para papéis distintos carecem de nota explicativa. | `planilha_custos.csv` e Portal Salário (nov/2026). As taxas e margens são premissas de simulação acadêmica. | Explicitar no texto da Seção 6.1 que os 15% de impostos são calculados sobre o faturamento bruto (*gross-up*), e sinalizar que a jornada de 182 h/mês é uma convenção adhoc do projeto. |
| **AUD-06** | **Média** | `proposta.pdf`<br>Seções 2 e 6 | **Incoerência no catálogo de serviços cobrados.** A Seção 2 especifica 4 serviços de consultoria, mas a tabela de custos da Seção 6 fatura 36 horas (R$ 6.028,00) para "Abertura, acompanhamento e revisão", que não consta como serviço na Seção 2. | Leitura comparativa entre as Seções 2, 6 e a `planilha_custos.csv`. | Incluir a "Governança e Acompanhamento do Projeto" explicitamente na Seção 2 como atividade transversal ou ajustar a Seção 6 para distribuir essas horas entre os 4 serviços. |
| **AUD-07** | **Média** | `proposta.pdf`<br>Seção 4.1 (Tabela RF01–RF06) | **Erros de formatação e omissão em requisitos.** As linhas dos requisitos `RF02`, `RF03` e `RF04` apresentam células desalinhadas na tabela, e o texto do `RF03` omite a palavra "tratamento" ("sincronizar com recibo... e explícito de conflitos"). | `proposta.pdf`, Seção 4.1. Problema de compilação/diagramação em LaTeX. | Ajustar o código `.tex` para alinhar as colunas da tabela de requisitos e incluir a palavra "tratamento" no `RF03`. |
| **AUD-08** | **Média** | `processo.pdf`<br>Seção 1.1 e Seção 2.2 | **Contradição histórica de datas e estabilidade de papéis.** A Seção 1.1 traz um erro de digitação no período ("a 01/12 / 30/11"). A Seção 2.2 afirma que os papéis se mantiveram fixos desde 27/10, o que contradiz a tabela de evolução do livro diário. | `livro-diario.md` (seção "Evolução dos papéis do grupo", `D03`, `D04`, `D12`, `D17`). | Corrigir a tabela de datas na Seção 1.1 e ajustar a Seção 2.2 para mencionar que os papéis evoluíram a partir das definições iniciais de 27/10. |
| **AUD-09** | **Média** | `livro-diario.md`<br>Entradas `D06`, `D15`–`D18` e Tabela de IA | **Reconstrução prospectiva e lacuna em registro de IA.** O diário é uma reconstrução histórica posterior e cita `D19` (futura) no presente. A tabela de uso de IA traz a ferramenta da Seção 7 como "Não identificada no arquivo". | `livro-diario.md` (histórico de commits e notas de rodapé). | Remover referências a `D19` mantendo apenas fatos já ocorridos, e tentar identificar a LLM usada na Seção 7 ou classificar formalmente como "LLM não identificada no versionamento". |
| **AUD-10** | **Média** | `diagrama_laudon.png` e `laudon-rastreabilidade.md` | **Afirmações não evidenciadas no Diagrama de Laudon.** A imagem traz 3 frases que extrapolam as evidências: "várias abas por especialidade", "tentativas anteriores de migração" e "fim dos travamentos". | Documento `laudon-rastreabilidade.md` e `evidencia-e-hipoteses.md` (`E02`, `E04`, `E16`). | Atualizar a imagem PNG (e o SVG) do Diagrama de Laudon removendo as frases identificadas como extrapolações e reexportando em resolução mais alta. |
| **AUD-11** | **Baixa** | `proposta.pdf`<br>Seções 1.2, 4.2 e 6.1 | **Inconsistências de pontuação e estilo.** Falta pontuação após notas de rodapé (`Laudon e Laudon¹`), e há repetição de conectivos pontuados no início de frases na Seção 4.2 ("E então... A partir deste momento..."). | Leitura direta do texto compilado da `proposta.pdf`. | Revisar pontuação de notas de rodapé e reescrever conectivos para fluidez do texto acadêmico. |
| **AUD-12** | **Baixa** | `processo.pdf`<br>Seção 1.4 | **Uso de caractere grego em título BPMN.** O título da seção 1.4 utiliza os caracteres gregos `ΡΜ` em vez de latinos em `BΡΜΝ`. | `processo.pdf`, página 2. | Corrigir a codificação da string no documento fonte para garantir caracteres latinos `BPMN`. |

---

## 3. Avaliação Detalhada por Documento

### 3.1 Proposta de Consultoria (`proposta.pdf`)
* **Aderência ao Enunciado:** Excelente estrutura em 7 páginas. Aborda os 4 serviços, o cronograma de 8 semanas, a planilha de custos fundamentada em dados do CBO/Novo CAGED e a divisão nas dimensões de Laudon & Laudon.
* **Pontos Críticos:** Circularidade na justificativa da escolha tecnológica (AUD-01), desalinhamento visual na tabela de requisitos RF01–RF06 (AUD-07) e omissão da governança no rol de serviços da Seção 2 (AUD-06).
* **Veredito:** **APTO COM RESSALVAS**

### 3.2 Documento de Processo, Atores e Papéis (`processo.pdf`)
* **Aderência ao Enunciado:** Responde rigorosamente aos requisitos de extensão (3 páginas), presença de notação BPMN, mapeamento de atores reais, definição de papéis e matriz n:m (ator x papel).
* **Pontos Críticos:** Erro formal de notação BPMN 2.0 no tratamento do loop de retorno de validação em gateway paralelo (AUD-02), falta de direcionamento claro nas associações do repositório GitHub (AUD-03) e divergência histórica sobre a estabilidade dos papéis (AUD-08).
* **Veredito:** **REQUER REVISÃO**

### 3.3 Livro Diário (`livro-diario.md`)
* **Aderência ao Enunciado:** Registro extremamente detalhado, com excelente rastreabilidade entre datas de fatos, commits do GitHub, decisões arquiteturais (`DEC-01` a `DEC-25`), prompts e ferramentas de IA.
* **Pontos Críticos:** Declaração de encerramento da validação do AS-IS em 04/11 enquanto lacunas fundamentais continuam abertas (AUD-04) e projeções prospectivas de entradas não ocorridas (AUD-09).
* **Veredito:** **APTO COM RESSALVAS**

---

## 4. Parecer Final e Recomendações Prioritárias

O trabalho do grupo apresenta uma **qualidade metodológica e acadêmica destacada**, com forte rigor na separação entre relatos, fatos públicos, hipóteses e propostas. A fundamentação de custos com base em fontes oficiais (CBO e Novo CAGED) eleva a maturidade do entregável.

Para garantir nota máxima perante uma banca ou professor exigente, as seguintes ações corretivas devem ser tomadas imediatamente antes da entrega final:

1. **Redesenhar o BPMN do grupo (`processo.pdf`, p. 2):** Desconectar o fluxo de retorno de desaprovação do AS-IS do gateway paralelo `+`, evitando o travamento semântico do modelo.
2. **Ajustar o discurso de escolha da aplicação (`proposta.pdf`, Seção 3):** Requadrar a Aplicação Própria como uma hipótese técnica fundamentada a ser validada pela consultoria, eliminando a premissa circular de superioridade a priori.
3. **Revisar o alinhamento gráfico de `proposta.pdf`:** Corrigir as células da tabela da Seção 4.1 e alinhar o escopo da Seção 2 com a planilha de custos da Seção 6.

---
*Fim do Relatório de Auditoria.*