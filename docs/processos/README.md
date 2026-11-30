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
- [Benefícios, risco do projeto e decisão de investimento](riscos-e-decisao.md)
- [Validação e auditoria](validacao-e-auditoria.md)
- [Auditoria externa com o Gemini](auditoria-externa.md)
- [Livro diário](livro-diario.md) e [entradas detalhadas](livro-diario-entradas.md)
- [Índice de referências versionadas](../../references/README.md)

## Diagramas

| Processo | BPMN 2.0 editável | Prévia |
|---|---|---|
| Manutenção AS-IS relatado | [BPMN](diagramas/green4t-manutencao-as-is.bpmn) | [Mermaid](diagramas/green4t-manutencao-as-is.mmd) |
| Manutenção TO-BE proposto | [BPMN](diagramas/green4t-manutencao-to-be.bpmn) | [Mermaid](diagramas/green4t-manutencao-to-be.mmd) |
| Processo do grupo | [BPMN](diagramas/consultoria-grupo.bpmn) | [SVG](diagramas/consultoria-grupo.svg) |

Os BPMNs incluem BPMN DI e são as fontes formais.

### Atores e apresentação visual

Os três arquivos BPMN representam os responsáveis por raias nomeadas, com formas gráficas BPMN DI para raias e pools. No processo do grupo, cada raia é um papel, e os integrantes que exercem cada papel estão no [documento de processo, atores e papéis](../../process_docs/processo.pdf). No AS-IS, atribuições hipotéticas ou não confirmadas aparecem explicitamente nos nomes das raias. O cliente é um participante externo em pool próprio nos processos operacionais, sem raia vazia dentro da empresa.

Cores suaves reforçam a distinção das raias e de seus elementos, mas são apenas uma convenção visual auxiliar: o nome e a posição na raia identificam o responsável, inclusive em impressão monocromática. Os arquivos registram cores nos namespaces OMG color e bpmn.io; a exibição depende do suporte do editor. O ícone de pessoa mantém o significado de tarefa de usuário; a execução física de manutenção usa tarefa manual. A integração ao editor e a legibilidade final devem ser conferidas na ferramenta de apresentação.

No TO-BE, o atendimento é importado já programado. O download do PDF aprovado e o envio por canal externo estão identificados na tarefa final; o fluxo não representa envio automático ou comprovação de recebimento pela aplicação. A distribuição de papéis é proposta e deverá ser revisada pelo grupo.

## Convenções e limites

**Relato** = informação atribuída a funcionário/ex-colaborador, com fonte e data indicadas na tabela de evidências; relato não equivale a procedimento oficial vigente. **Fato público** = apenas contexto sobre operação/manutenção e PGI, sem inferência de funções ou integrações. **Hipótese** = etapa/atribuição sem evidência suficiente. **Proposta** = estado futuro sugerido. Natureza: M manual, I interativa, A automática, Mec mecânica; combinação indica trabalho misto.

Coordenação/COR, apoio documental, revisão, aceite, ordem de serviço/RAT, arquivamento, fotos e integração continuam sem responsabilidade/sistema confirmado nos relatos disponíveis. E16 confirma várias abas na planilha e campos de análise relacionados a especialidades, mas não o inventário ou regras dos checklists. Campos específicos de RAT/OS vêm da síntese/proposta, não da fala direta. O recorte acadêmico prioriza manutenção preventiva/corretiva; não declara que outras modalidades não existam. O offline proposto exige preparar formulários/dados autorizados antes da visita; registro local independe de internet, enquanto sincronização e entrega final dependem de rede/canal.
