# Validação e auditoria

## Revisão crítica interna

Esta revisão não é auditoria independente por outra LLM nem validação empresarial.

| Achado | Gravidade | Correção aplicada |
|---|---|---|
| Etapa do projeto concluída poderia ser confundida com confirmação de procedimento atual | Alta | AS-IS permanece denominado “relatado”; conclusão da etapa do grupo e limites das fontes são explicitados separadamente |
| Tarefas/usuários pouco detalhados frente ao método LINFO2382 | Média | Análise reorganizada com cenário/fronteira, atores/usuários, tarefas categorizadas, modelo de tarefa, workflow/padrões e evidências |
| Transcrição misturada com síntese/proposta no DOCX | Alta | Evidência separada por origem; campos RAT/OS e relato do app online com status próprio |
| Registro aparece após toda manutenção | Alta | Modelado iterativamente junto da inspeção |
| Offline exige sincronização imediata | Alta | Técnico fecha localmente; fila espera conexão restaurada |
| Pacote offline presumido | Alta | Confirmação prévia e exceção de ausência |
| Duplicação/perda no reenvio | Alta | Fila só removida após recibo; idempotência/conflito explícitos como requisitos |
| Revisão/aceite afirmados como fato | Média | Revisão proposta e aceite como hipótese |
| Integrações corporativas inventadas | Alta | Nenhuma integração atual desenhada |
| Mermaid confundido com BPMN | Média | MMD declarado auxiliar; XML é formal |
| Papéis do grupo parecerem oficiais | Média | Distribuição marcada como sugestão; auditoria de Gustavo é interna |

## Verificações técnicas executadas

Os BPMNs incluem BPMN DI; o AS-IS foi atualizado para mencionar o checklist em Excel e a planilha com várias abas. O XML foi revalidado como bem formado. Em 30/11, os três BPMNs foram abertos no bpmn-js (a biblioteca do bpmn.io) sem avisos e conferidos visualmente (livro diário, D20). Mermaid é auxiliar, não BPMN 2.0.

## Auditoria independente posterior

Usar o prompt de auditor externo na seção 11 do prompt mestre com os artefatos desta pasta. A equipe deve classificar achados como aceito/rejeitado/pendente e justificar. Outra LLM não valida fatos empresariais.

A auditoria independente foi feita em 30/11/2026 com o Gemini, usando o [prompt de auditoria externa](../../PROMPT_AUDITORIA_EXTERNA.md), que atualiza a seção 11 para os entregáveis finais. A classificação de cada achado, com a justificativa e a correção, está em [auditoria externa](auditoria-externa.md).

## Pendências

- A etapa de validação da análise AS-IS foi dada como concluída pelo grupo; manter separadas as questões que ainda não têm resposta documentada.
- Mapear nomes/quantidade das abas, campos por especialidade/equipamento, obrigatoriedade, regras de aplicabilidade, ordem e validações dos checklists, se houver acesso autorizado à planilha.
- Manter as perguntas Q01–Q04 sobre programação/atribuição/encerramento, revisão de relatório, vínculo digital da OS/RAT e recorrência de retrabalho/atraso como pendentes enquanto as respostas não forem registradas nos artefatos.
- Confirmar vigência e período dos relatos de Excel, lentidão, PDF e aplicativo; não associar a lentidão ao número de abas sem evidência.
- Confirmar fotos, variações por cliente/equipamento, controle de versão, acesso, confidencialidade e responsável por consolidar, converter, enviar, arquivar e encerrar.
- Validar política offline, segurança, retenção, dispositivo e canal de sincronização.
- Levantar sistemas e integrações documentados, sem presumir APIs.
- Definir necessidade de revisão/aceite e responsáveis.
- Confirmar papéis acadêmicos e realizar revisão cruzada.
- A abertura dos BPMNs AS-IS e TO-BE foi testada no bpmn-js em 30/11, sem avisos, e os rótulos foram corrigidos ([livro diário, D20](livro-diario-entradas.md#d20)); a auditoria independente foi feita no mesmo dia (ver [auditoria externa](auditoria-externa.md)).
- Separar exemplos de campos de análise relatados (E07/E16) dos campos candidatos de RAT/OS da síntese do DOCX; estes últimos não comprovam formulário em uso.
- Conferir nas fontes primárias as afirmações públicas sobre PGI, DCIM/COR, Salesforce e números de escala antes da entrega final.
- Confirmar com os integrantes as datas e participações que o [livro diário](livro-diario.md#pendencias) ainda lista como pendentes.
