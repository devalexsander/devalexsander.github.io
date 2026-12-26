---
title: 'Separando os conceitos: LLM, Ollama, harness, agent, Claude Code, MCP, A2A, ACP, Skills e RAG'
description: 'Uma explicação direta sobre o papel de cada peça em sistemas com agentes de IA e sobre como essas peças se relacionam durante uma tarefa de programação.'
pubDate: 'Dec 26 2026'
---

Nos últimos meses, vários termos passaram a aparecer juntos nas discussões sobre agentes de IA. LLM, Ollama, harness, agent, Claude Code, MCP, A2A, ACP, Skills e RAG são mencionados muitas vezes como se ocupassem o mesmo lugar na arquitetura, embora cada um responda a uma pergunta diferente. Separar esses conceitos ajuda a entender onde o modelo termina, onde começa o programa que o controla e quais protocolos entram apenas quando existe a necessidade de conectar sistemas distintos.

## LLM é o modelo

LLM é a sigla de Large Language Model, ou modelo de linguagem de grande porte. Claude, GPT, Gemini, Llama, Qwen e Gemma são exemplos de famílias de modelos, cada uma com versões, tamanhos e capacidades diferentes. O modelo recebe uma sequência de mensagens e produz uma resposta, que pode ser texto comum ou uma solicitação estruturada para usar uma ferramenta.

Essa última parte costuma gerar confusão. Quando um modelo emite uma chamada para ler um arquivo, ele não leu o arquivo por conta própria. Ele apenas produziu uma representação da ação desejada, com o nome da ferramenta e seus argumentos. Outro programa precisa receber essa solicitação, verificar se ela é permitida, executar a operação e devolver o resultado para que o modelo continue a conversa.

## Tool calling é a solicitação de uma ação

Tool calling é o mecanismo pelo qual o modelo solicita que o programa ao seu redor execute uma operação. A resposta do modelo identifica a ferramenta desejada e os argumentos da chamada, como o caminho de um arquivo que deve ser lido ou o comando de teste que deve ser executado. O harness recebe essa solicitação, aplica as regras de permissão, executa a operação quando ela é autorizada e devolve o resultado ao modelo.

Alguns provedores usam o nome function calling para uma ideia semelhante. A diferença de nomenclatura não muda o ponto central da arquitetura, porque a ferramenta continua sendo executada pelo programa cliente, pelo harness ou por um serviço externo, e não pelo modelo isoladamente.

## System prompt, tokens e janela de contexto

O system prompt é o conjunto de instruções iniciais que orienta o comportamento do modelo durante uma sessão. Ele pode definir o papel esperado, as regras de segurança, o formato das respostas e os limites que devem ser respeitados, enquanto as mensagens da pessoa e os resultados das ferramentas entram no contexto ao longo da conversa.

Token é a unidade usada pelo modelo para processar texto e outros conteúdos convertidos para sua entrada. Uma palavra pode corresponder a um token ou ser dividida em vários, conforme o vocabulário do modelo. A janela de contexto é o limite de tokens que pode ser considerado em uma solicitação, incluindo instruções, histórico, arquivos, resultados de ferramentas e a própria resposta que será produzida. Quando esse limite se aproxima, o harness precisa selecionar, resumir ou descartar parte do material para continuar a tarefa.

## Ollama executa modelos localmente

O Ollama é um programa usado para baixar, organizar e executar modelos em uma máquina local, além de expor esses modelos por uma API. Ele pode executar um modelo como Qwen ou Gemma e responder às solicitações enviadas por uma aplicação, mas não decide sozinho como uma tarefa de programação deve ser conduzida.

Essa diferença aparece com clareza em um projeto em C#. A aplicação pode enviar mensagens ao Ollama, receber uma solicitação de ferramenta, validar o caminho de um arquivo, gravar o conteúdo em uma pasta permitida e enviar o resultado de volta ao modelo. Nesse desenho, o Ollama cuida da execução local do modelo, enquanto a aplicação em C# controla o fluxo da tarefa, as permissões e os efeitos produzidos no computador.

## Harness é o programa que envolve o modelo

Harness é o nome dado ao programa que envolve o modelo e transforma respostas isoladas em uma sequência de trabalho. Ele monta o contexto enviado ao modelo, apresenta as ferramentas disponíveis, executa as chamadas solicitadas, devolve os resultados, mantém o estado da sessão e decide quando o ciclo deve continuar ou terminar. Também pode controlar permissões, registrar eventos, limitar custos, compactar contexto e oferecer uma interface para a pessoa acompanhar o trabalho.

Um harness pode ser pequeno, com poucas ferramentas e instruções curtas, ou pode reunir recursos como edição de arquivos, execução de comandos, busca no repositório, subagentes, memória e integração com serviços externos. A diferença entre esses desenhos não está apenas no modelo utilizado, porque o mesmo modelo pode se comportar de maneira bastante distinta conforme as ferramentas, as instruções e os limites oferecidos pelo harness.

## Agent é o sistema que persegue uma tarefa

Agent, ou agente, é o sistema que recebe um objetivo e trabalha em ciclos para alcançá-lo, observando resultados e escolhendo os próximos passos dentro dos limites definidos. Em uma tarefa de programação, esse ciclo pode envolver ler arquivos, formular uma alteração, executar testes, interpretar uma falha e corrigir o código antes de apresentar o resultado.

Na prática, a palavra agent pode se referir ao conjunto formado pelo modelo, pelo harness, pelas ferramentas e pelas instruções. Também pode designar um papel específico dentro de um sistema maior, como um agente revisor ou um agente responsável por testes. Por isso, dizer que um produto é um agente ainda não explica qual modelo ele usa, quais ferramentas pode acessar ou quem controla suas permissões.

## Subagent é um agente chamado para uma parte da tarefa

Subagent, ou subagente, é um agente acionado pelo agente principal para executar uma parte delimitada do trabalho. Ele pode pesquisar o repositório, revisar um conjunto de arquivos ou investigar uma falha, recebendo um objetivo próprio e devolvendo um resultado para que o agente principal continue a tarefa.

O uso de subagentes pode separar contextos e permitir trabalhos em paralelo, mas também cria novas necessidades de coordenação. Alguém precisa definir o escopo de cada chamada, controlar permissões, evitar alterações conflitantes e avaliar se o resultado devolvido realmente resolve a parte que foi delegada.

## Claude Code é um produto que reúne essas peças

Claude é uma família de modelos da Anthropic. Claude Code é um produto de programação que usa esses modelos dentro de um harness próprio, com interface, ferramentas para trabalhar em repositórios, controle de permissões, sessões e recursos de extensão. Quando alguém usa o Claude Code para alterar um projeto, o modelo participa das decisões, mas é o programa ao redor dele que lê arquivos, apresenta pedidos de autorização, executa comandos e mantém a interação.

Essa distinção também vale para outros produtos. Um editor com um agente embutido, uma interface de terminal e uma aplicação construída por uma equipe podem usar o mesmo modelo e ainda assim produzir experiências diferentes, porque cada um define seu próprio harness, suas ferramentas e suas regras de operação.

## MCP conecta o agente a ferramentas e dados

MCP é a sigla de Model Context Protocol. Ele define como uma aplicação de IA se conecta a servidores que expõem ferramentas, recursos e prompts. Uma ferramenta pode consultar um banco de dados ou criar um registro em outro sistema, um recurso pode fornecer o conteúdo de um documento e um prompt pode oferecer um modelo de interação reutilizável.

O MCP não é o agente e também não é o modelo. Ele é um protocolo de integração usado pelo harness ou por outra aplicação cliente para descobrir e utilizar capacidades oferecidas por um servidor. Se um agente precisa consultar o GitHub, acessar uma base interna ou executar uma operação em um sistema da empresa, um servidor MCP pode expor essas operações de forma padronizada.

## A2A conecta agentes independentes

A2A é a sigla de Agent2Agent, um protocolo voltado à comunicação entre agentes ou sistemas agênticos independentes. Nesse caso, um sistema solicita uma tarefa a outro, acompanha seu estado e recebe mensagens ou artefatos produzidos durante a execução. O agente remoto pode ter sido construído por outra equipe, usar outro modelo e manter sua implementação interna fora do alcance de quem fez a solicitação.

Para permitir a descoberta dessas capacidades, o A2A usa um Agent Card, documento que descreve o agente, seu endereço, suas formas de autenticação e as habilidades que ele declara oferecer. A palavra habilidade nesse contexto representa uma capacidade anunciada pelo agente remoto, como revisar contratos ou analisar dados financeiros, e não deve ser confundida com o formato de Skills descrito mais adiante.

## ACP conecta um cliente a um agente de programação

ACP é a sigla de Agent Client Protocol. Ele define a comunicação entre um cliente, normalmente um editor de código ou outra interface, e um agente de programação. O cliente envia prompts, recebe atualizações durante a execução, apresenta chamadas de ferramentas e diffs, responde a pedidos de permissão e controla o acesso ao ambiente de trabalho.

O ACP segue uma ideia semelhante à do LSP, sigla de Language Server Protocol. O LSP separou os editores dos servidores que conhecem as regras de cada linguagem de programação, permitindo que o mesmo servidor seja usado por interfaces diferentes. O ACP aplica uma separação parecida ao trabalho com agentes de programação, permitindo que um cliente converse com agentes distintos por uma interface comum.

A relação entre ACP e MCP pode ser entendida pela posição de cada protocolo no fluxo. O ACP fica entre a interface e o agente, enquanto o MCP fica entre o agente, ou a aplicação que o hospeda, e os servidores de ferramentas e dados. Um mesmo sistema pode usar os dois protocolos ao mesmo tempo, recebendo a tarefa do editor por ACP e consultando um serviço externo por MCP.

## Skills são instruções reutilizáveis

Skills são pacotes de instruções que ensinam um agente a executar um tipo de tarefa de maneira consistente. No formato Agent Skills, uma skill é uma pasta com um arquivo `SKILL.md`, que contém metadados e instruções em Markdown, podendo incluir scripts, referências e outros arquivos de apoio. O nome e a descrição permitem que o harness identifique quando aquela skill pode ser útil, e o conteúdo completo é carregado quando a tarefa corresponde à descrição.

Uma skill pode explicar como revisar um pull request em um projeto específico, como preparar um relatório mensal ou como seguir as convenções de testes de uma equipe. Ela não substitui uma ferramenta, porque apenas orienta o comportamento do agente. Quando a tarefa exige consultar um sistema externo, a skill pode indicar o procedimento, enquanto a operação continua sendo executada por uma ferramenta local ou por um servidor MCP.

## RAG e embeddings tratam da busca por contexto

RAG é a sigla de Retrieval-Augmented Generation, ou geração aumentada por recuperação. Nesse desenho, o sistema procura informações relevantes em uma base de documentos ou dados e coloca os trechos encontrados no contexto enviado ao modelo. O modelo continua gerando a resposta, mas passa a trabalhar com material recuperado durante a tarefa, em vez de depender apenas do que aprendeu durante o treinamento.

Embeddings são representações numéricas usadas para comparar textos e outros conteúdos por proximidade de significado. Um documento e uma pergunta podem ser convertidos em vetores, e o sistema pode procurar os trechos cujos vetores estejam mais próximos do vetor da pergunta. Embeddings são uma das formas de implementar a etapa de recuperação do RAG, embora também existam buscas por palavras-chave e combinações das duas abordagens.

RAG não é treinamento e também não é memória permanente do modelo. Os documentos continuam fora do modelo, podem ser atualizados sem retreiná-lo e só influenciam a resposta quando são recuperados e incluídos no contexto da solicitação.

## Como as peças aparecem em uma tarefa

Considere um pedido para corrigir um erro em um serviço escrito em C#. A pessoa pode fazer esse pedido em um editor conectado ao agente por ACP. O harness monta o contexto com as instruções do projeto, carrega uma skill de revisão ou de testes quando ela é relevante e envia as mensagens ao modelo. O modelo pode solicitar a leitura de arquivos e a execução da suíte de testes, mas quem realiza essas operações é o harness, respeitando as permissões concedidas. Se for necessário consultar uma base de conhecimento externa, o harness pode chamar uma ferramenta exposta por um servidor MCP. Se outra equipe mantiver um agente especializado em análise de segurança, o sistema principal pode delegar parte da tarefa a ele por A2A.

Nesse mesmo exemplo, o modelo poderia estar hospedado por um provedor externo ou executado localmente pelo Ollama. Essa escolha altera onde a inferência acontece, quais modelos estão disponíveis e quais custos e limites precisam ser administrados, mas não elimina a necessidade de um harness para conduzir a tarefa e controlar os efeitos das ações solicitadas.

A tabela abaixo resume a posição de cada conceito.

| Conceito | Papel principal |
| --- | --- |
| LLM | Modelo que interpreta o contexto e produz respostas ou solicitações de ferramentas |
| Ollama | Programa que baixa, organiza e executa modelos localmente |
| Harness | Programa que envolve o modelo, mantém o ciclo de trabalho e controla ferramentas e permissões |
| Agent | Sistema que usa modelo, harness, ferramentas e instruções para perseguir uma tarefa |
| Claude Code | Produto de programação que combina modelos Claude com um harness e ferramentas próprias |
| MCP | Protocolo entre uma aplicação de IA e servidores de ferramentas, recursos e prompts |
| A2A | Protocolo para delegar tarefas entre agentes ou sistemas agênticos independentes |
| ACP | Protocolo entre um cliente, como um editor, e um agente de programação |
| Skills | Instruções reutilizáveis que orientam o agente em tipos específicos de tarefa |
| Tool calling | Mecanismo pelo qual o modelo solicita que outro programa execute uma operação |
| System prompt | Instruções iniciais que orientam o comportamento do modelo na sessão |
| Token | Unidade usada pelo modelo para processar a entrada e produzir a saída |
| Janela de contexto | Limite de tokens considerado em uma solicitação ao modelo |
| Subagent | Agente chamado para executar uma parte delimitada de uma tarefa maior |
| LSP | Protocolo entre editores e servidores de linguagem, usado como referência para a separação proposta pelo ACP |
| RAG | Busca de informações externas e inclusão dos trechos relevantes no contexto do modelo |
| Embeddings | Representações numéricas usadas para comparar conteúdos por proximidade de significado |

Com essa separação, as perguntas de arquitetura ficam mais concretas. É possível discutir qual modelo será usado, onde ele será executado, quem controlará as ferramentas e permissões, quais integrações serão expostas por MCP, se haverá delegação para agentes externos por A2A, como o editor conversará com o agente por ACP e quais procedimentos recorrentes merecem ser registrados como Skills e quais informações precisam ser recuperadas por RAG. Cada decisão continua importante, mas nenhuma delas precisa carregar o significado de todas as outras.

## Referências

- [Model Context Protocol](https://modelcontextprotocol.io/docs/2024-11-05/learn/architecture)
- [Agent2Agent Protocol](https://a2a-protocol.org/latest/topics/key-concepts/)
- [Agent Client Protocol](https://agentclientprotocol.com/get-started/related-protocols)
- [Agent Skills](https://agentskills.io/specification)
