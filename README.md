# PCS3869 - Projeto final

# Processo preliminar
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
