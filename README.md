# PCS3869 - Projeto final

## Documentação de processos green4T

Os artefatos abaixo apresentam o processo operacional de documentação de manutenções como **AS-IS relatado** e um **TO-BE proposto**, além do processo acadêmico de desenvolvimento da consultoria pelo grupo. A etapa de validação da análise AS-IS foi concluída pelo grupo e incorporou o relato de 04/11 sobre a planilha com várias abas; isso não equivale à confirmação de um procedimento empresarial oficial vigente. Evidências, hipóteses e propostas permanecem diferenciadas.

- [Proposta de consultoria (PDF)](consulting_docs/proposta.pdf)
- [Processo utilizado, atores e papéis (PDF)](process_docs/processo.pdf)
- [Índice da documentação de processos](docs/processos/README.md)
- [Evidências, hipóteses e limites](docs/processos/evidencia-e-hipoteses.md)
- [Catálogo de tarefas](docs/processos/catalogo-tarefas.md)
- [Atores, papéis e responsabilidades](docs/processos/atores-papeis.md)
- [Análise AS-IS relatado](docs/processos/as-is-analise.md)
- [Análise TO-BE proposto](docs/processos/to-be-analise.md)
- [Comparação AS-IS versus TO-BE](docs/processos/comparacao-as-is-to-be.md)
- [Padrões de workflow](docs/processos/padroes-workflow.md)
- [Rastreabilidade a Laudon & Laudon](docs/processos/laudon-rastreabilidade.md)
- [Validação, auditoria e pendências](docs/processos/validacao-e-auditoria.md)
- [Auditoria externa com o Gemini e classificação dos achados](docs/processos/auditoria-externa.md)
- [Livro diário do projeto](docs/processos/livro-diario.md) e [entradas detalhadas](docs/processos/livro-diario-entradas.md)
- [Índice dos materiais de referência](references/README.md)
- [Diagramas BPMN 2.0 editáveis e SVG](docs/processos/diagramas/)


# Processo preliminar

Plano de trabalho de 27/10/2026, mantido como registro. O processo realizado, com raias por papel, está no [BPMN do grupo](docs/processos/diagramas/consultoria-grupo.bpmn) e no [documento de processo, atores e papéis](process_docs/processo.pdf).

```mermaid
flowchart TB
    inicio(("Início do projeto"))

    subgraph Gustavo["Gustavo Hess — Coordenação e validação"]
        direction TB
        G1["Definir problema e escopo preliminar"]
        G2{"Problema suficientemente validado?"}
        G3["Consolidar diagnóstico e objetivos"]
        G4["Verificar coerência com Laudon e Laudon"]
    end

    subgraph Igor["Igor Pontes Tresolavy — Requisitos e soluções"]
        direction TB
        I1["Pesquisar sistemas e soluções existentes"]
        I2["Identificar requisitos do FSM"]
        I3["Propor funcionalidades e arquitetura conceitual"]
    end

    subgraph Mariana["Mariana Dutra — Contexto organizacional"]
        direction TB
        M1["Pesquisar empresa e atividades"]
        M2["Identificar sistemas e processos atuais"]
        M3["Relacionar contexto aos desafios de negócio"]
    end

    subgraph Vinicius["Vinicius Viana — Análise de processos"]
        direction TB
        V1["Coletar relatos e evidências operacionais"]
        V2["Descrever processo atual AS-IS"]
        V3["Modelar processo proposto TO-BE"]
    end

    subgraph Equipe["Equipe completa — Integração e entrega"]
        direction TB
        E1["Aplicar diagrama de Laudon e Laudon"]
        E2["Consolidar proposta do FSM offline-first"]
        E3["Redigir documentação e referências"]
        E4["Auditar resultados e revisar fontes"]
        E5{"Projeto atende aos requisitos?"}
        E6["Preparar apresentação e entrega"]
    end

    fim(("Projeto entregue"))

    inicio --> G1
    G1 --> M1
    M1 --> M2 --> M3
    M3 --> V1 --> V2
    V2 --> G2
    G2 -->|"Não"| V1
    G2 -->|"Sim"| G3
    G3 --> I1 --> I2 --> I3
    I3 --> V3
    V3 --> E1 --> E2
    E2 --> G4 --> E3 --> E4 --> E5
    E5 -->|"Não"| E2
    E5 -->|"Sim"| E6 --> fim

    classDef evento fill:#E0F2FE,stroke:#0369A1,color:#075985
    classDef decisao fill:#FEF3C7,stroke:#D97706,color:#92400E
    classDef entrega fill:#DCFCE7,stroke:#15803D,color:#166534

    class inicio,fim evento
    class G2,E5 decisao
    class E1,E2,E6 entrega
```
