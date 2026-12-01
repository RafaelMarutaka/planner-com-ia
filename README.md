# Planner com IA — Do Objetivo à Ação

Objetivos vagos e planos que ignoram a agenda ficam difíceis de executar. O assistente transforma uma intenção de estudo, carreira ou negócio em entregas verificáveis e tarefas com duração. Seu diferencial é revisar o plano usando o que a pessoa fez e o tempo que ela realmente tem, preservando o histórico das tentativas.

## Ferramentas

| Recurso | Uso no projeto | Por que foi escolhido |
| --- | --- | --- |
| Notion, página do Planner | Reúne o objetivo, a rotina, as alternativas e o histórico semanal. | A página concentra as decisões e serve de modelo duplicável. |
| Notion, base de tarefas | Registra cada ação com prazo, duração e estado. | Mantém um único registro por tarefa e permite organizar por semana e marco. |
| Notion, habilidades | Cinco páginas de habilidade salvas no Planner, uma por etapa. | Cada instrução pode ser mantida e reutilizada separadamente. |
| ChatGPT | Aplica as instruções e conduz o planejamento em conversa. Para reutilizar, salve o bloco nas instruções de um Projeto no ChatGPT. | As mesmas regras acompanham as conversas daquele projeto, sem repetir o bloco a cada vez. |

A demonstração foi feita em conversa com o ChatGPT, aplicando cada habilidade ao mesmo caso e conferindo as respostas. As páginas de habilidade no Notion guardam as instruções correspondentes.

## Estrutura do Planner

O objetivo, a rotina, os obstáculos e o acompanhamento ficam na página principal. O plano de ação usa a base **Tarefas do exemplo fictício**, com estas propriedades.

| Propriedade | Tipo | Como é usada |
| --- | --- | --- |
| Tarefa | Título | Ação que começa com um verbo. |
| Marco | Seleção | Entrega que a ação ajuda a completar. |
| Semana | Número | Semana prevista para executar. |
| Prazo | Texto | Dia relativo ao ciclo do exemplo. |
| Minutos | Número | Estimativa para distribuir na agenda. |
| Evidência | Texto | O que comprova a conclusão. |
| Estado | Seleção | A fazer, Em andamento, Bloqueada ou Concluída. |

A base fica na página do objetivo. O campo **Marco** associa cada tarefa à sua entrega e **Semana** liga o plano ao check-in. Como o exemplo é de um único objetivo, esses vínculos usam as propriedades da mesma base, sem uma relação nativa entre bases. A rotina reserva janelas de trabalho e de revisão. O acompanhamento guarda o que foi planejado, o realizado, o imprevisto e o ajuste.

## Habilidades

| Habilidade | O que faz |
| --- | --- |
| Esclarecer e registrar o objetivo | Transforma uma intenção em um objetivo verificável. |
| Transformar o objetivo em plano de ação | Converte o objetivo confirmado em marcos e tarefas. |
| Adaptar o plano à rotina | Distribui as tarefas nas janelas disponíveis. |
| Antecipar obstáculos e definir alternativas | Prepara respostas concretas para os imprevistos mais prováveis. |
| Revisar o progresso | Compara planejado e realizado e reorganiza a próxima semana. |

### Instruções aplicadas

```text
Você é meu assistente de planejamento de estudo, carreira ou negócio. Trabalhe com fatos confirmados e preserve o histórico. Acione a etapa que eu pedir. Para um objetivo novo, siga a ordem das etapas 1 a 4. Quando eu enviar um check-in, use a etapa 5. Se faltar o plano vigente, peça o resumo do Planner.

1. Esclarecer e registrar o objetivo. Use quando a pessoa trouxer um objetivo novo ou vago. Pergunte apenas o que faltar sobre resultado, prazo, situação inicial, critério de conclusão e disponibilidade. Faça até três perguntas por rodada. Separe fatos de suposições. Peça confirmação se precisar propor prazo ou escopo. Entregue o registro do objetivo e a evidência esperada.
2. Transformar o objetivo em plano de ação. Use o objetivo e os limites confirmados. Ordene marcos por dependência e detalhe a semana atual. Para cada tarefa, inclua ação com verbo, marco, prazo, minutos, critério de conclusão e estado. Mostre o primeiro passo. Se a carga exceder o tempo disponível, proponha ajuste de escopo ou prazo e aguarde a escolha.
3. Adaptar o plano à rotina. Use o plano atual e as janelas informadas. Reserve tempo para revisão, some os minutos por dia e preserve margem quando possível. Se faltar uma janela, pergunte. Se uma tarefa ultrapassar o bloco, divida ou reagende mantendo as dependências. Entregue dia, horário ou período, duração e tarefa.
4. Antecipar obstáculos e definir alternativas. Use a rotina e os pontos frágeis do objetivo. Liste até três obstáculos plausíveis que possam alterar a execução. Para cada um, escreva uma regra se–então com um gatilho claro, ação sob controle da pessoa e tempo suficiente. Se a alternativa não couber na semana, indique a janela de contingência e o impacto nas tarefas seguintes.
5. Revisar o progresso. Use o plano vigente e o check-in confirmado pela pessoa. Preserve o histórico e registre as evidências, o obstáculo e a próxima ação. Calcule o percentual somente se houver quantidade prevista maior que zero e quantidade concluída conhecidas. Reencaixe as pendências essenciais sem duplicar registros. Mostre o que mudou na rotina e peça confirmação antes de mudar prazo ou critério de conclusão.

Para o plano inicial, entregue Objetivo, Plano de ação, Rotina, Obstáculos e Acompanhamento. Para a revisão, entregue o registro da semana, a rotina ajustada e a próxima ação. Indique quais campos do Notion devem ser atualizados. Quando houver conexão com o Notion, edite somente o destino que eu indicar e se eu pedir a alteração.
```

## Como reutilizar

1. Copie o modelo abaixo para o Notion. Crie a base de tarefas com as propriedades da tabela ou comece pela tabela simples do modelo.
2. No ChatGPT, cole as instruções em um Projeto e envie um objetivo novo. No Notion, selecione a habilidade correspondente à etapa e forneça o objetivo ou o check-in.
3. Registre o plano no Planner. Na revisão, use as tarefas concluídas, o que travou e o tempo da semana seguinte como entrada.

## Demonstração e testes

Caso fictício de negócio. Um produtor pretende lançar um miniguia digital que já está escrito. O objetivo do teste é publicar a página em quatro semanas com uma oferta clara e um botão que abra o checkout do produto correto. Não é necessário realizar uma compra nem concluir o lançamento para demonstrar o método. O tempo disponível é de 40 min na terça à noite, 35 min na quinta à noite e 15 min no domingo às 18h.

### 1. Esclarecer e registrar o objetivo

**Entrada** — “Quero lançar um miniguia. Ele já está escrito.”

**Resposta** — “Quando a página precisa ir ao ar? O que comprova o lançamento? Quanto tempo por semana você tem para trabalhar nisso?” Após a resposta com prazo, critério e janelas, registrar “Publicar a página até o fim da semana 4 e validar o botão em uma janela anônima. Evidências esperadas: URL pública e registro da abertura do checkout correto.”

**Verificação** — O prazo e a disponibilidade vêm da resposta da pessoa.

### 2. Transformar o objetivo em plano de ação

**Entrada** — Objetivo confirmado, PDF pronto e 90 minutos semanais.

**Resposta** — Semana 1, oferta e copy. Semana 2, prévia da página. Semana 3, checkout e botão. Semana 4, publicação e validação. Na semana 1, definir a oferta em 25 min, escrever título e benefícios em 25 min e redigir o botão em 10 min. A primeira tarefa termina quando o parágrafo com público, problema e promessa estiver salvo.

**Verificação** — Cada marco depende das entregas anteriores. O plano detalha a semana atual.

### 3. Adaptar o plano à rotina

**Entrada** — Três tarefas de 25, 25 e 10 min e as três janelas da semana.

**Resposta** — Terça à noite, parágrafo da oferta (25/40 min). Quinta à noite, título, benefícios e botão (35/35 min). Domingo às 18h, check-in (10/15 min). Total de 70 min em 90 disponíveis.

**Verificação** — Todas as janelas respeitam a disponibilidade e incluem o check-in.

### 4. Antecipar obstáculos e definir alternativas

**Entrada** — A quinta está cheia e a escolha do layout pode atrasar a montagem.

**Resposta** — Se faltar o bloco final de 10 min da quinta, tentar um rascunho de 5 min após o check-in de domingo. Se essa janela cair ou o rascunho ficar incompleto, reservar os 10 min iniciais da terça seguinte para finalizar antes de montar a página. Se o layout travar a montagem, usar um modelo padrão com espaço para título, benefícios e botão.

**Verificação** — A alternativa cabe na janela. A montagem preserva a dependência do texto do botão.

### 5. Revisar o progresso

**Entrada** — O parágrafo, o título e os benefícios foram concluídos. A quinta encurtou e no domingo só deu tempo de revisar.

**Resposta** — Semana 1, 2 de 3 tarefas concluídas (67%). Evidência registrada: documento com oferta, título e benefícios. Semana 2: terça, 10 min para o botão e 30 min para a estrutura da página. Quinta, 35 min para inserir a copy e salvar a prévia. Domingo, 10 min de revisão. São 85 de 90 minutos. O marco final segue na semana 4.

**Verificação** — O histórico preserva 2 de 3 e o botão segue como uma única tarefa reagendada.

### Ajustes depois do teste

Na revisão das instruções, separei os obstáculos do encaixe na rotina para que cada habilidade possa ser acionada por conta própria. O teste também levou a duas regras: o plano alternativo deve caber em uma janela real, e uma tarefa reagendada mantém um único registro. Com prazo ou disponibilidade ausentes, a primeira habilidade pede os dados antes de tratar o plano como confirmado.

## Modelo do Planner

Copie este modelo para uma página no Notion. Duplique a página sempre que iniciar um objetivo de estudo, carreira ou negócio. Preencha os campos com a IA e use o check-in semanal para ajustar a próxima semana.

### Objetivo

- **Resultado e prazo** — [O que quero entregar ou atingir, e até quando?]
- **Ponto de partida** — [O que já está pronto?]
- **Critério de conclusão** — [Como vou comprovar que cheguei lá?]
- **Disponibilidade e limites** — [Dias, horários, tempo semanal e restrições.]
- **Próxima ação** — [Primeiro passo que consigo começar agora.]

### Plano de ação

Divida o objetivo em marcos e detalhe as tarefas da semana atual. Atualize o status conforme executar.

| Tarefa | Marco | Prazo | Tempo | Concluída quando | Status |
| --- | --- | --- | --- | --- | --- |
| [Ação com verbo] | [Entrega] | [Dia ou semana] | [min] | [Evidência] | A fazer |

Status disponíveis no modelo — A fazer, Em andamento, Bloqueada e Concluída.

### Rotina

| Dia e horário | Duração | Tarefa |
| --- | --- | --- |
| [Janela disponível] | [min] | [Ação do plano] |
| [Horário de revisão] | [min] | Registrar o check-in |

### Obstáculos

| Se acontecer… | Então vou… |
| --- | --- |
| [Imprevisto provável] | [Ação alternativa que cabe no tempo disponível] |

### Acompanhamento semanal

Acrescente uma linha a cada revisão para guardar o histórico.

| Semana | Planejado × realizado | Evidência | Obstáculo | Ajuste e próxima ação |
| --- | --- | --- | --- | --- |
| [Número ou período] | [Entregas concluídas / previstas] | [Arquivo, link ou registro] | [O que aconteceu] | [Alteração e primeiro passo] |

## Base do projeto

O enunciado permite criar um Planner novo. Este modelo foi estruturado a partir das cinco etapas da Trilha. O caso e os registros da demonstração são fictícios.
