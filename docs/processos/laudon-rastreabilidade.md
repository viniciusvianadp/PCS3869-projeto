# Rastreabilidade a Laudon & Laudon

O diagrama abaixo, feito por Mariana em 29/11/2026 (`1d7d046`), aplica à proposta o modelo de Laudon & Laudon (*Sistemas de informação gerenciais*, 17. ed., Pearson, 2022), em que um sistema de informação responde a desafios de negócio com elementos de gestão, organização e tecnologia e produz soluções de negócio. A fonte editável é o [SVG do draw.io](diagramas/diagrama_laudon.svg) e a imagem usada aqui é o [PNG](diagramas/diagrama_laudon.png).

![Diagrama de Laudon & Laudon aplicado à proposta](diagramas/diagrama_laudon.png)

## Onde cada dimensão aparece

A tabela liga cada caixa do diagrama à seção da [proposta](../../consulting_docs/proposta.tex) que a desenvolve e à base que o repositório tem para ela. Os códigos E, H e P são os da tabela de [evidências e hipóteses](evidencia-e-hipoteses.md), e os DEC são as decisões do [livro diário](livro-diario.md#decisoes).

| Caixa do diagrama | O que o diagrama traz | Seção da proposta | Base no repositório |
|---|---|---|---|
| Desafios de negócios | Planilhas Excel com várias abas e relatos de lentidão e travamentos sem causa apontada, conectividade instável, tentativa anterior de aplicativo online que falhou sem conexão e conversão manual em PDF | 1 | Relatos E01–E04, E13 e E16; [análise AS-IS](as-is-analise.md), seção 6 |
| Gestão | Escolha entre melhorar as planilhas, adotar um FSM de mercado ou especificar uma aplicação própria; escopo nas manutenções preventivas e corretivas; piloto gradual em uma área, com indicadores e critérios de expansão | 3, com apoio de 2.2, 2.4 e 6 | P07; DEC-11, DEC-14 e DEC-15; [riscos e decisão](riscos-e-decisao.md) |
| Organização | Fluxo em que a coordenação prepara os dados, o técnico registra offline e o revisor aprova o PDF; papéis de coordenação, técnico, revisor e responsável pelo envio; nova aprovação quando o conteúdo muda; treinamento e validação com amostras reais | 4.2 a 4.4 | P03 e H03; DEC-12; [TO-BE](to-be-analise.md) e [RACI](atores-papeis.md) |
| Tecnologia | Tablet Android com banco local, ambiente central em nuvem, interface web para a coordenação e sincronização por HTTPS com recibo e sem duplicação | 5 | P02 e P04; DEC-13; [`arquitetura.dot`](../../consulting_docs/arquitetura.dot) |
| Sistema de informação | Aplicação de registro técnico offline: pacote offline, registro por item com fotos, sincronização sem perda nem duplicação, PDF com revisão e histórico | 4.1 (RF01 a RF06) | P01 a P05; [catálogo de tarefas](catalogo-tarefas.md), T01 a T19 |
| Soluções de negócios | Benefícios esperados, a verificar no piloto | 7 | Indicadores candidatos da [análise TO-BE](to-be-analise.md); H08 sobre retrabalho e atraso, ainda sem medida |

Na proposta, o diagrama virou uma tabela curta na seção 1.2, com uma linha por dimensão e a seção correspondente. Na largura da página A4, o texto do diagrama ficaria com cerca de 5 pt, pequeno demais para ler impresso, e com a figura a seção 1 não cabia na página dela.

## Pontos do diagrama que vão além das evidências

Três frases da versão de 29/11 diziam mais do que as fontes sustentam. Elas foram ajustadas no SVG em 30/11/2026, e o PNG foi exportado de novo em escala 3×, para a imagem ficar nítida no README e em slides.

| Frase em 29/11 | Frase atual | Motivo do ajuste |
|---|---|---|
| "Planilhas Excel com várias abas por especialidade (elétrica, climatização, automação e edificação) travam e ficam lentas durante as visitas" | "Planilhas Excel com várias abas e campos de especialidades como elétrica e climatização; lentidão e travamentos relatados, sem causa apontada" | O relato de 04/11 confirma várias abas com campos de especialidades como elétrica e climatização, mas não diz que há uma aba por especialidade, e nenhum relato liga o número de abas à lentidão (E02, E16). A proposta diz que a causa não foi apontada. |
| "Tentativas anteriores de migração e de app online sem sucesso" | "Tentativa anterior de app online falhou sem conexão" | As fontes falam de uma tentativa de aplicativo online que falhou sem conexão (E04) e de que a empresa, na época, ainda avaliava alternativas (E08). Não há registro de outras tentativas de migração. |
| "Fim dos travamentos das planilhas", entre os benefícios | "Menos interrupções no preenchimento" | A seção 7 da proposta promete "menos interrupções durante o preenchimento", como benefício esperado e não garantido, já que a causa da lentidão é desconhecida. |
