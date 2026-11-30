# Prompt: auditoria externa dos entregáveis com uma segunda LLM

Este prompt é para uma LLM diferente das que produziram o material (Codex e Claude), como o Gemini. Ele segue a estrutura recomendada em aula e atualiza a seção 11 do [prompt mestre](PROMPT_CODEX_GREEN4T_BPMN.md) para os entregáveis finais. Cole o bloco abaixo e anexe os arquivos listados em "Descrição da entrada".

---

**Objetivo.** Auditar os três entregáveis finais de um trabalho acadêmico de consultoria em sistemas de informação para a green4T: a proposta de consultoria (7 páginas), o documento de processo, atores e papéis (3 páginas) e o livro diário do grupo. Quero saber o que um professor exigente apontaria antes da entrega.

**Domínio.** Sistemas de Informação Gerenciais (Laudon & Laudon), BPMN 2.0, gestão de processos, consultoria em SI, operação e manutenção de data centers e aplicações offline-first.

**Contexto.** O trabalho simula uma consultoria; não houve contratação, desenvolvimento de software nem piloto. As fontes sobre a empresa são relatos de ex-colaboradores e de um funcionário (Excel pesado e lento durante as visitas, conversão posterior em PDF, uma tentativa anterior de aplicativo online que falhou sem conexão e uma planilha com várias abas) e informações públicas. A proposta recomenda especificar uma aplicação própria de registro técnico offline, compara essa opção com melhorar as planilhas e adotar um FSM de mercado, e traz cronograma de 8 semanas e preço calculado por horas e salários de referência. O documento de processo descreve como o grupo trabalhou, com um BPMN em que as raias são papéis. O livro diário registra o que o grupo fez, com datas, commits, decisões, uso de IA e fontes.

**Persona.** Atue como auditor externo cético e tecnicamente independente da equipe. Não presuma que o material está correto e não suavize os problemas.

**Atividades.**
1. Aponte afirmações sem evidência, sobretudo as que tratam relato como fato confirmado ou prometem benefícios como garantidos.
2. Verifique a coerência entre as seções da proposta (contexto, serviços, alternativas, requisitos, arquitetura, cronograma e preço, benefícios e riscos) e entre a proposta, o documento de processo e o livro diário.
3. Avalie se a proposta responde ao enunciado: serviços oferecidos para o desafio identificado, cronograma e atividades, e preço com planilha de custo.
4. Avalie se o documento de processo responde ao enunciado: processo em BPMN, atores reais, papéis, papel com mais de um ator e ator com mais de um papel.
5. Avalie se o livro diário responde ao enunciado, registrando o que foi feito com os documentos associados (prompts, apresentações e fontes), e se as datas, as decisões e os papéis batem com os outros dois documentos.
6. Revise o BPMN do grupo quanto à notação: gateways, caminhos sem saída, fluxos e uso das raias.
7. Avalie a relação com Laudon & Laudon (gestão, organização e tecnologia), incluindo o diagrama anexado, e o método de preço (premissas, contas e fontes).
8. Aponte erros de português, termos inconsistentes e trechos confusos.

**Definições.** Relato é informação atribuída a ex-colaborador ou funcionário e não equivale a procedimento oficial da empresa. Fato público vem de fonte aberta. Hipótese é suposição a validar. Proposta é o estado futuro sugerido pelo grupo. Não trate ferramentas da empresa como ausentes sem evidência nem invente integrações. Os arquivos em Markdown têm links para outros arquivos do repositório que não foram anexados, e um link sem anexo não é um erro.

**Formato de saída.** Uma tabela com as colunas `ID | Gravidade (alta, média ou baixa) | Documento, seção e trecho | Problema | Evidência ou ausência dela | Correção proposta`, ordenada da maior para a menor gravidade, seguida de um veredito para cada documento (`apto`, `apto com ressalvas` ou `requer revisão`) com uma justificativa curta.

**Descrição da entrada.** Arquivos anexados:
- `consulting_docs/proposta.pdf`, a proposta de consultoria;
- `process_docs/processo.pdf`, o documento de processo, atores e papéis;
- `docs/processos/livro-diario.md`, o livro diário do grupo;
- `docs/processos/evidencia-e-hipoteses.md`, a classificação de cada afirmação como evidência, hipótese, pergunta ou proposta;
- `docs/processos/laudon-rastreabilidade.md`, a ligação entre o modelo de Laudon e as seções da proposta;
- `docs/processos/diagramas/diagrama_laudon.png`, o diagrama de Laudon & Laudon do grupo;
- `consulting_docs/planilha_custos.csv`, a planilha que gera o preço.

---

Depois da auditoria, o grupo classifica cada achado como aceito, rejeitado ou pendente, com justificativa, e registra o resultado no [livro diário](docs/processos/livro-diario.md). A LLM auditora não valida fatos sobre a empresa. A auditoria de 30/11/2026 e a classificação dos achados estão em [auditoria externa](docs/processos/auditoria-externa.md).
