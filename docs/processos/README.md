# Modelagem dos processos da consultoria green4T

## Escopo

Aplica-se a metodologia de identificação/classificação de tarefas, predecessores, atores, papéis, workflow e comparação AS-IS/TO-BE do prompt mestre, conferida com os slides e o relatório-modelo LINFO2382 versionados em [`references/`](../../references/README.md). A etapa de validação da análise AS-IS foi concluída pelo grupo e inclui relato de 04/11 sobre a planilha com várias abas; os artefatos continuam distinguindo relato operacional de procedimento oficial vigente. O TO-BE é recomendação acadêmica, não implantada. A aplicação metodológica e os limites de uso do estudo VAR estão em [evidências e hipóteses](evidencia-e-hipoteses.md).

## Artefatos

- [Evidências, hipóteses e limites](evidencia-e-hipoteses.md)
- [Catálogo de tarefas](catalogo-tarefas.md)
- [Atores e papéis](atores-papeis.md)
- [Análise AS-IS](as-is-analise.md)
- [Análise TO-BE](to-be-analise.md)
- [Comparação](comparacao-as-is-to-be.md)
- [Padrões de workflow](padroes-workflow.md)
- [Laudon & Laudon](laudon-rastreabilidade.md)
- [Validação e auditoria](validacao-e-auditoria.md)
- [Livro diário reconstruído](livro-diario.md)
- [Índice de referências versionadas](../../references/README.md)

## Diagramas

| Processo | BPMN 2.0 editável | SVG | Mermaid auxiliar |
|---|---|---|---|
| Manutenção AS-IS relatado | [BPMN](diagramas/green4t-manutencao-as-is.bpmn) | [SVG](diagramas/green4t-manutencao-as-is.svg) | [MMD](diagramas/green4t-manutencao-as-is.mmd) |
| Manutenção TO-BE proposto | [BPMN](diagramas/green4t-manutencao-to-be.bpmn) | [SVG](diagramas/green4t-manutencao-to-be.svg) | [MMD](diagramas/green4t-manutencao-to-be.mmd) |
| Consultoria do grupo | [BPMN](diagramas/consultoria-grupo.bpmn) | [SVG](diagramas/consultoria-grupo.svg) | [MMD](diagramas/consultoria-grupo.mmd) |

Os BPMNs incluem BPMN DI e são as fontes formais. SVGs são prévias vetoriais dos fluxos; a abertura em Camunda Modeler/BPMN.io deve ser conferida pelo grupo. Mermaid é auxiliar, não BPMN 2.0.

## Convenções e limites

**Relato** = informação atribuída a funcionário/ex-colaborador, com fonte e data indicadas na tabela de evidências; relato não equivale a procedimento oficial vigente. **Fato público** = apenas contexto sobre operação/manutenção e PGI, sem inferência de funções ou integrações. **Hipótese** = etapa/atribuição sem evidência suficiente. **Proposta** = estado futuro sugerido. Natureza: M manual, I interativa, A automática, Mec mecânica; combinação indica trabalho misto.

Coordenação/COR, apoio documental, revisão, aceite, ordem de serviço/RAT, arquivamento, fotos e integração continuam sem responsabilidade/sistema confirmado nos relatos disponíveis. E16 confirma várias abas na planilha e campos de análise relacionados a especialidades, mas não o inventário ou regras dos checklists. Campos específicos de RAT/OS vêm da síntese/proposta, não da fala direta. O recorte acadêmico prioriza manutenção preventiva/corretiva; não declara que outras modalidades não existam. O offline proposto exige preparar formulários/dados autorizados antes da visita; registro local independe de internet, enquanto sincronização e entrega final dependem de rede/canal.
