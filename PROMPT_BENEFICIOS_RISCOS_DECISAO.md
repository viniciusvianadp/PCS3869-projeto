# Prompt: seção 7 da proposta (benefícios, risco do projeto e decisão)

Este prompt foi enviado ao modelo Claude Opus 5.5. Ele segue a estrutura recomendada em aula e tem como objetivo atualizar a seção 7 da proposta de consultoria, adicionando a tabela de benefícios e a análise de risco do projeto.

---

## Objetivo

Redigir a seção **"Benefícios, risco do projeto e decisão"** de `consulting_docs/proposta.tex`, hoje vazia, em **no máximo uma página** (a página 7). A seção deve levar o cliente a considerar a proposta uma boa decisão porque ela é concreta, honesta sobre o que não se sabe e prudente quanto ao compromisso pedido.

## Domínio

Sistemas de Informação Gerenciais (Laudon & Laudon), análise de portfólio de sistemas, risco de projetos de SI, Field Service Management (FSM) e aplicações *offline-first*.

## Persona

Consultor(a) sênior de SI escrevendo para quem decide na green4T: gestão de operações e TI. Leitor ocupado, tecnicamente competente e cético com promessas. A equipe autora é um grupo de estudantes; não atribua a ela experiência, casos anteriores ou credenciais.

## Contexto

A proposta é um exercício didático (ver o aviso na primeira página). Ela oferece **quatro serviços de consultoria** (diagnóstico e requisitos; avaliação de alternativas; desenho da solução e do processo futuro; planejamento do piloto) e recomenda especificar uma aplicação própria, de escopo limitado, para registro técnico offline, sincronização e PDF. A consultoria não inclui desenvolver a aplicação nem executar o piloto.

## Descrição de entrada

Leia antes de escrever, nesta ordem:

1. `consulting_docs/proposta.tex` (texto integral; a seção deve ser coerente com as seções 1 a 5 e com o que a seção 6 contiver).
2. `docs/processos/riscos-e-decisao.md` (**base principal**: matriz de portfólio, controles e recomendação).
3. `docs/processos/evidencia-e-hipoteses.md` (status de cada afirmação: E, H, P, Q).
4. `docs/processos/as-is-analise.md`, `to-be-analise.md` e `comparacao-as-is-to-be.md` (dores, exceções, critérios de aceitação, indicadores).
5. `PROMPT_CODEX_GREEN4T_BPMN.md`, seções 8.4 a 8.7 (decisões de escopo confirmadas pelo grupo).
6. `docs/processos/livro-diario.md` (decisões DEC-11 a DEC-16, pendências, edição do Laudon: 17ª, 2022).
7. `consulting_docs/cronograma_desenvolvimento_solucao.png` (12 semanas para **desenvolver a solução**; não é o cronograma da consultoria).
8. `references/` (relatos e apresentações; no `Green4t.docx`, separe fala relatada de síntese do grupo).

Em caso de divergência, valem o status dado em `evidencia-e-hipoteses.md` e as decisões mais recentes.

## Raciocínio que a seção precisa respeitar

Estes pontos são onde um texto genérico erraria.

1. **Duas decisões diferentes.** Agora o cliente decide **contratar a consultoria**. Implantar a aplicação é uma decisão **posterior**, condicionada ao que a consultoria e o piloto mostrarem. Separe benefícios, riscos e pedido de aprovação segundo essa distinção.
2. **Benefícios de dois tipos.** (a) Da consultoria: entregas verificáveis, úteis mesmo que a avaliação conclua por melhorar as planilhas ou adotar um FSM (confirme essa utilidade entrega por entrega, sem exagerá-la). (b) Da futura solução: expectativas a verificar.
3. **Offline não é ganho sobre o Excel.** O relato não indica que as planilhas dependam de internet. O requisito offline evita repetir a falha relatada do aplicativo online. Não apresente "passar a registrar sem rede" como melhoria sobre o processo atual.
4. **Causa da lentidão é desconhecida.** O relato menciona planilha pesada e um computador que "não ajudava muito". Não atribua a causa ao número de abas, ao Excel ou ao equipamento, nem prometa eliminá-la. Melhorar as planilhas continua sendo uma alternativa legítima.
5. **A revisão humana é proposta.** Não se sabe se há revisão hoje. Ela melhora o controle, mas pode acrescentar tempo até o relatório; reconheça esse custo ao falar de agilidade.
6. **A solução cria riscos novos:** perda de registros apenas locais se o tablet falhar ou for perdido, conflitos de sincronização, acesso offline a dados de clientes, dependência do serviço central para o PDF final e sustentação de software próprio.
7. **Relatos são antigos e qualitativos.** Não há frequência, tempo gasto, volume, custo ou linha de base. Não há cálculo de retorno.

## Atividade

Produza três blocos, nesta ordem.

### 7.1 Benefícios esperados

- De 3 a 5 benefícios, cada um com a cadeia **dor relatada → mudança proposta (RF01–RF06) → benefício esperado → como medir**.
- Indicadores qualitativamente definidos (por exemplo, tempo da conclusão em campo até o PDF aprovado; visitas offline concluídas com registros íntegros; travamentos por sessão), com linha de base a medir antes de fixar metas.
- Distinga o que se verifica já na consultoria do que só se verifica no piloto.
- Prefira uma tabela compacta.

### 7.2 Risco do projeto

- Use como referência a **matriz de portfólio (Figura 14.2 de Laudon & Laudon: benefícios potenciais × risco do projeto)**, em texto curto; só desenhe a matriz se couber sem sacrificar conteúdo. Não a confunda com matriz de probabilidade × impacto.
- Sustente o nível de risco com três fatores: **tamanho do projeto, grau de estruturação (clareza dos requisitos) e experiência com a tecnologia**. Para cada um, dê uma leitura preliminar com a evidência e o que a mudaria. Exemplos de partida a conferir: escopo inicial restrito a uma área e um checklist (reduz tamanho); campos, regras e interfaces desconhecidos (reduz estruturação); experiência da equipe que desenvolveria e sustentaria a solução não levantada.
- **Não fixe um quadrante definitivo** (decisão DEC-14). Diga de forma afirmativa o que falta para classificar e em qual etapa isso será obtido.
- Apresente de 5 a 6 riscos prioritários, incluindo pelo menos um da própria consultoria (por exemplo, falta de acesso a amostras ou de tempo dos técnicos) e um de adoção. Para cada um: consequência concreta, controle, verificação ou condição de avanço e papel proposto responsável. Funda riscos parecidos da tabela de controles em vez de copiá-la.
- Declare a limitação que o controle não resolve quando ela existir.
- Sem probabilidades, notas ou percentuais inventados.
- Informe o que leva a **avançar, ajustar ou interromper**. Regra já definida: não expandir enquanto houver perda ou corrupção de dados sem recuperação.

### 7.3 Decisão

Um único parágrafo, de 90 a 130 palavras, que:

- peça uma decisão clara: aprovar a consultoria nos termos das seções 2 e 6;
- diga o que o cliente recebe e o que **não** está assumindo (desenvolvimento, expansão, fornecedor);
- convença pela baixa exposição relativa desta etapa, pelas condições explícitas de revisão e por atacar dores relatadas;
- reconheça a principal incerteza em uma frase;
- indique o próximo passo concreto (acesso autorizado a amostras de planilhas, participação de técnicos e responsáveis, definição de interlocutor).

Persuasão permitida: clareza, relevância, prudência e próximo passo fácil. Proibido: garantias, superlativos, urgência artificial, medo e comparações com concorrentes sem evidência.

## Linguagem e modelo da proposta

A seção deve parecer escrita junto com as seções 1 a 5. Leia-as por inteiro antes de redigir; onde este prompt e o documento divergirem em estilo, siga o documento.

**Linguagem**

- Registro formal e impessoal: "A proposta oferece", "Recomenda-se, neste documento", "propõe-se". Evite "nós", "você" e tom de peça de venda.
- Futuro e condicional para o que não existe: "a solução deverá preservar", "pode reduzir".
- Afirmação seguida do seu limite, como em "justifica aprofundar a alternativa, mas não demonstra superioridade".
- Conectivos usuais do texto ("Nesse sentido", "Além disso", "Por sua vez", "Finalmente"), sem repeti-los em parágrafos seguidos.
- Mesmo vocabulário: "relatos", "registro técnico", "pacote offline", "sincronização", "ambiente central", "coordenação", "técnico", "revisor", "piloto", "aplicação específica", "green4T"; estrangeirismos como no original (\textit{data centers}).

**Modelo**

- Abertura de uma ou duas frases situando a seção, como na seção 2.
- Subseções numeradas com `\subsection` e títulos curtos e descritivos.
- Parágrafos curtos; rótulo em negrito quando útil, como em `\textbf{Entrega:}`.
- Tabelas no formato das seções 3 e 4: `\small`, `tabularx` na largura do texto, `\toprule`, `\midrule`, `\bottomrule`, sem linhas verticais, cores ou cabeçalho em negrito.
- Sem listas com marcadores, caixas ou elementos gráficos que o restante da proposta não usa.

Não imite os deslizes do texto atual (erros de digitação, concordância ou aspas retas coladas à palavra seguinte); registre-os entre as inconsistências reportadas.

## Definições e restrições

- **Relato, fato público, hipótese e proposta** não se misturam. Benefício é sempre "esperado"; controle e teste são "propostos" ou "planejados".
- Não invente números, preços, ROI, economia, prazos, entrevistas, clientes, integrações, APIs ou políticas internas.
- Não afirme que a aplicação própria é superior às alternativas.
- Não cite nomes de informantes nem dados de clientes. Não use os números de porte da empresa (E10, não conferidos).
- Se a seção 6 ainda estiver vazia, não afirme que o custo é baixo ou compensa; referencie preço e prazo sem valores e avise na resposta final que o parágrafo de decisão precisa ser revisto depois.
- O texto vai para o cliente: sem códigos internos (E01, H03, DEC-14), caminhos de arquivo, menções a LLM ou à disciplina. Os IDs RF01–RF06 podem ser usados.
- Não repita em toda frase que algo precisa ser validado. Concentre as ressalvas onde mudam a decisão.

## Pesquisa externa (opcional e limitada)

O repositório basta. Use a web só para conferir um ponto específico, com no máximo 3 ou 4 fontes primárias, sem ampliar o escopo. Fontes localizadas por busca, **ainda não lidas na íntegra**: abra antes de usar.

| Fonte | Para que serve |
|---|---|
| https://cacm.acm.org/research/top-management-toolbox-for-managing-corporate-it | Dimensões de risco de projeto (tamanho, experiência, estrutura), atribuídas a McFarlan |
| https://developer.android.com/topic/architecture/data-layer/offline-first | Persistência local e sincronização em apps offline-first |
| https://learn.microsoft.com/en-us/office/vba/excel/concepts/excel-performance/excel-tips-for-optimizing-performance-obstructions | Causas conhecidas de lentidão no Excel; não diagnostica o caso |
| https://learn.microsoft.com/en-us/dynamics365/field-service/mobile-power-app-system-offline | Exemplo de FSM de mercado com modo offline; contrapeso à preferência por app próprio |

Confira no livro ou em material da disciplina a formulação de Laudon & Laudon antes de atribuir a ele os três fatores; fontes secundárias não substituem o texto. Fonte externa não comprova nada sobre a green4T. Avise especificamente caso utilize alguma fonte externa na construção do texto.

## Verificação antes de entregar

- [ ] Cada benefício liga-se a uma dor relatada ou está marcado como expectativa, e tem forma de medir.
- [ ] Nenhuma frase trata o offline como ganho sobre o Excel nem explica a causa da lentidão.
- [ ] Consultoria e futura implantação estão separadas.
- [ ] Cada risco tem consequência, controle, condição de verificação e papel.
- [ ] Há critérios para avançar, ajustar e interromper.
- [ ] Não há números, garantias ou fatos sem fonte.
- [ ] O parágrafo de decisão pede algo específico e continua verdadeiro mesmo que a avaliação não recomende a aplicação própria.
- [ ] Linguagem, vocabulário e formato de tabelas seguem as seções 1 a 5.
- [ ] Uma página.
