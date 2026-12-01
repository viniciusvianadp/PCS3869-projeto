# Análise TO-BE proposto

## Objetivo e fluxo

Registrar uma vez os dados técnicos em campo, mesmo sem internet; conservar registros e anexos localmente; sincronizar depois com confirmação; e gerar PDF dos dados. A entrega final depende de sincronização, revisão proposta e canal autorizado.

1. Coordenação importa o atendimento já programado, porque criação, agendamento e atribuição ficam fora do recorte da primeira versão; sistema prepara previamente templates e dados autorizados para uso offline. A proposta de campos inclui identificação do chamado/OS, cliente/local, técnico, horários, tipo de serviço e ativo.
2. Antes de entrar em área sem rede, técnico confirma pacote local. Se faltar, obtém pacote por canal disponível ou segue alternativa autorizada/reagenda.
3. Em campo, execução e registro ocorrem iterativamente por item, equipamento e especialidade: após cada registro persistido, o fluxo verifica se há outro item a tratar ou se pode fechar o checklist.
4. Depois do fechamento local, sistema verifica conexão. Sem internet, preserva fila e aguarda rede restaurada, sem bloquear o técnico.
5. Com rede, transmite dados/mídia, confirma recebimento e só então marca fila sincronizada. Retentativas devem ser idempotentes. Falha temporária retorna à espera; conflito exige resolução explícita, sem sobrescrita silenciosa.
6. Após confirmação, gera PDF final.
7. Revisão, correção e envio são governança proposta. O PDF aprovado é baixado e enviado por canal externo autorizado, sem envio automático nem comprovação de recebimento pela aplicação.

## Exceções e controles

| Condição | Tratamento proposto | Pontos do planejamento para validação |
|---|---|---|
| Pacote não preparado | Obter por canal disponível ou reagendar/seguir procedimento aprovado | Responsável e plano alternativo |
| Sem conexão | Concluir localmente; fila persistente até reconexão | Limite de armazenamento e duração offline |
| Queda no envio | Manter fila até recibo; reenvio idempotente | Chave e confirmação do servidor |
| Conflito de edição | Preservar versões e encaminhar resolução humana | Papéis e regra de prioridade |
| Mídia grande | Armazenar e enviar em lotes sem bloquear registro | Compressão, retenção e limites |
| Relatório devolvido | Corrigir, sincronizar nova versão e regenerar | Revisor, campos e política de versão |

## Critérios de aceitação propostos

Obs.: o agente de IA sugeriu aqui alguns critérios de aceitação na implantação do novo sistema. Por enquanto, isto está mantido aqui porque pode ser útil para a definição da proposta de consultoria.

- Em modo avião, concluir checklist, salvar medições e vincular fotos sem chamada obrigatória de rede.
- Após encerramento inesperado, preservar o que foi confirmado localmente.
- Indicar itens pendentes, sincronizados, falhos ou em conflito.
- Após queda/retorno de rede, sincronizar sem duplicar e manter fila até recibo.
- Gerar PDF final dos dados sincronizados sem conversão manual em Excel.
- Disponibilizar PDF preliminar offline, se aprovado como requisito, identificando que ainda não foi sincronizado nem revisado; validar se essa versão pode ser compartilhada ou deve permanecer apenas no dispositivo.
- Testar formulário representativo com volume realista de campos e muitas imagens em dispositivo de referência; medir abertura, salvamento e uso de memória, sem fixar limites antes de conhecer dispositivos e volumes usuais.
- Testar a estrutura dos checklists com representantes das especialidades e itens aplicáveis/não aplicáveis; derivar o caso de teste do inventário real de abas e campos, sem presumir que cada aba atual seja um formulário separado.
- Medir tempo de documentação e tempo até relatório disponível em piloto; definir metas após linha de base.
- Testar com dados fictícios antes de qualquer piloto com dados operacionais; avaliar acesso, criptografia local, retenção, confidencialidade e treinamento com responsáveis, sem presumir políticas existentes.

Indicadores candidatos: tempo de documentação por OS/visita; tempo administrativo de revisão, formatação e envio; tempo até PDF final disponível; travamentos por 100 sessões; visitas offline concluídas com registros íntegros; campos válidos/completos; sincronizações confirmadas e falhas/conflitos. Medir linha de base antes de definir metas. Não há resultados ou metas validados. Ver [BPMN](diagramas/green4t-manutencao-to-be.bpmn) e [tarefas](catalogo-tarefas.md).
