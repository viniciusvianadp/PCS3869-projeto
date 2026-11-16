# Benefícios, risco do projeto e decisão de investimento

## Referencial e limites

A referência é a imagem da Figura 14.2, “Portfólio de sistemas”, de Laudon & Laudon, fornecida pelo grupo. A edição e a página ainda precisam ser identificadas. Este documento aplica a matriz apresentada na imagem, sem alegar cobertura de todo o capítulo do livro.

| Benefícios potenciais para a empresa | Risco do projeto alto | Risco do projeto baixo |
|---|---|---|
| Altos | Análise cuidadosa | Identificação e desenvolvimento |
| Baixos | Evitar | Projetos de rotina |

A matriz apoia a decisão de selecionar e conduzir o investimento em SI. Risco do projeto e benefícios potenciais não correspondem aos eixos de uma matriz de incidentes por probabilidade e impacto. A divisão anterior entre riscos técnicos e organizacionais é mantida somente como apoio à identificação de fatores que podem comprometer o investimento, sem ser apresentada como a classificação de portfólio do livro.

## Aplicação à proposta

**Benefícios potenciais:** menor esforço no registro e preparação documental, registro viável sem conexão e disponibilização mais ágil do relatório. Excel, lentidão e conversão posterior em PDF têm base qualitativa; benefícios, frequência e ganhos ainda não foram medidos. Não há cálculo validado de retorno financeiro.

**Risco do projeto:** requisitos e formulários incompletamente conhecidos; integração ao fluxo e dados externos a levantar; adesão e treinamento; complexidade de persistência/sincronização offline; capacidade de desenvolver e sustentar a aplicação; custos simulados e infraestrutura não dimensionada.

**Classificação:** não há base suficiente para fixar benefícios ou risco como altos/baixos. Não se posiciona o projeto definitivamente em um quadrante.

**Recomendação do grupo:** avançar com levantamento e especificação; planejar implantação gradual. Em execução futura, definir requisitos, responsáveis, recursos e critérios antes do piloto; expandir somente após avaliar benefícios observados, custos revistos e controles. Benefício insuficiente ou custo desproporcional exige revisão da alternativa ou interrupção; problema corrigível exige ajuste e reavaliação. A recomendação não é uma classificação implícita no quadrante “análise cuidadosa”. Na disciplina não haverá execução ou resultado de piloto.

## Controles e limitações que sustentam a decisão

Todos os responsáveis abaixo são papéis propostos e todos os testes são planejados. Probabilidades e risco residual quantitativo dependem de levantamento.

| Fator | Controle/verificação futura | Papel proposto | Limitação ou pendência |
|---|---|---|---|
| Requisitos e integração inadequados | Validar checklist, campos, identificadores e importação/exportação; testar duplicidades | Análise e operação | Interfaces e requisitos ainda desconhecidos |
| Perda do tablet ou remoção prematura | Proteção local; limpeza somente após recibo de dados e anexos e retenção definida | TI e técnico | Registros exclusivamente locais podem ser perdidos |
| Falha, duplicação ou conflito no envio | Fila, confirmação, idempotência, preservação de versões e testes de interrupção | Equipe técnica | Tratamento de conflitos e exceções deve ser especificado |
| Acesso offline indevido ou bloqueado | Preparação prévia, validade de acesso e tratamento de revogação; testar expiração | TI e operação | Revogação pode não ter efeito imediato sem rede |
| Indisponibilidade central | Registro preparado localmente; monitoramento, backup e testes de restauração | TI/operação central | Sincronização, revisão e PDF final aguardam; objetivos de recuperação a definir |
| Exposição ou relatório incorreto | Permissões, proteção e aprovação vinculada à versão | TI e revisor | Envio externo exige responsável; download não comprova entrega |
| Desempenho ruim ou baixa adesão | Testar no tablet com formulário representativo, observar uso e planejar treinamento | Produto e operação | Ganho e usabilidade não demonstrados |
| Custo ou sustentação subestimados | Rever esforço, manutenção, recursos e mudanças de escopo | Coordenação e TI | Estimativas acadêmicas não equivalem a cotações |

## Evidências para reavaliar

Comparar tempo de documentação e tempo até PDF aprovado com linha de base; verificar integridade, sincronizações, conflitos e uso pelos técnicos. Definir metas antes de executar testes. Decidir expansão com benefícios observados, custo revisado e controles satisfatórios; impedir expansão enquanto houver perda ou corrupção sem recuperação. Resultados operacionais não estão disponíveis nesta entrega acadêmica.
