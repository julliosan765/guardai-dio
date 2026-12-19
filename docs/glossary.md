# Glossário

Termos que aparecem neste projeto, explicados de forma simples. Se você é novo nesse mundo, comece por aqui.

## Agente de IA

Um agente de IA é um programa baseado em inteligência artificial que não apenas responde perguntas, mas também executa tarefas para alcançar um objetivo. Ele entende um pedido, decide os passos e age.

*Analogia:* um assistente que, em vez de só dizer "a receita do bolo é essa", consegue separar os ingredientes e ajudar a preparar o bolo com você.

O GuardAI é um agente de IA voltado para ajudar você a aprender e a entender segurança de aplicações.

## Harness

Um harness é o programa que dá "vida" a um agente. Ele é o ambiente onde o agente roda, conversa com você e consegue ler os arquivos do projeto. Exemplos: Google Antigravity, Claude Code e Hermes.

*Analogia:* o agente é o mentor e o harness é a sala onde vocês se encontram. O mesmo mentor pode atender em salas diferentes, e é por isso que o GuardAI funciona em vários harnesses.

Você escolhe um harness no Passo 1 do README.

## Skill

Uma skill é uma habilidade específica do agente, descrita em um guia passo a passo. Cada skill ensina o agente a fazer uma tarefa bem feita.

*Analogia:* são as receitas de um cozinheiro. Cada receita é uma skill para preparar um prato específico.

As skills do GuardAI estão listadas no README, na seção "As skills do agente".

## Repositório

Um repositório (ou "repo") é uma pasta de projeto organizada e versionada, normalmente hospedada no GitHub. Ele guarda todos os arquivos de um projeto e o histórico de mudanças.

*Analogia:* uma pasta de trabalho compartilhada, com registro de tudo que mudou.

Este projeto, o GuardAI, é um repositório.

## Prompt

Um prompt é a mensagem que você escreve para o agente. É o pedido ou a pergunta que você faz.

*Analogia:* é a sua fala em uma conversa. Quanto mais claro o pedido, melhor a resposta.

## Contexto

Contexto é tudo o que o agente "sabe" durante a conversa: as instruções dele, os arquivos do projeto e o que você já disse. Quando o agente lê os arquivos deste repositório, está carregando contexto.

*Analogia:* é a memória de curto prazo da conversa. Quanto melhor o contexto, mais útil.

## AGENTS.md

É o arquivo que define o agente. Ele segue um padrão aberto: vários harnesses sabem ler um arquivo `AGENTS.md` e seguir as instruções dele. Por isso o GuardAI funciona em harnesses diferentes.

*Analogia:* é a "identidade e o manual de conduta" do agente, em um formato que todo harness entende.

## MCP

MCP vem de "Model Context Protocol". É um padrão aberto para conectar o agente a ferramentas e fontes de dados externas, como uma busca na web, sem que ele precise escrever código para isso.

*Analogia:* é como uma tomada padrão. Qualquer aparelho com o plugue certo funciona em qualquer tomada, e qualquer ferramenta com MCP funciona em qualquer harness compatível.

## LLM (Modelo de Linguagem)

LLM vem de "Large Language Model", ou Modelo de Linguagem de Grande Escala. É a tecnologia de IA que entende e gera texto, e que está por trás do agente.

*Analogia:* é o "cérebro" do mentor, que entende e gera linguagem. O harness é a sala onde vocês se encontram, e o AGENTS.md diz a esse cérebro qual papel exercer.

## Ameaça

Uma ameaça é alguém ou algo que pode causar dano a um sistema ou dados. Pode ser um atacante, uma dependência comprometida, um erro humano ou uma falha de configuração.

*Analogia:* é a possibilidade de alguém abrir a porta da cozinha à noite — não é a mesma coisa que a porta estar trancada.

## Vulnerabilidade

Uma vulnerabilidade é uma falha que pode ser explorada. Pode estar no código, na configuração, na dependência ou no processo.

*Analogia:* é a fresta na porta. A presença da fresta não garante que alguém vá entrar, mas aumenta o risco.

## Risco

Risco é a combinação entre a chance de uma ameaça explorar uma vulnerabilidade e o impacto disso. Risco não é só a gravidade técnica; depende de exposição, dados envolvidos e controles.

*Analogia:* é a chance de alguém entrar pela fresta vezes o quanto a cozinha vale.

## CVSS

CVSS (Common Vulnerability Scoring System) é uma escala usada para descrever a gravidade técnica de uma vulnerabilidade. Ele ajuda a comparar, mas não substitui o contexto de negócio: exposição, dados críticos e controles mudam o risco real.

*Analogia:* é uma nota de "quão forte é a falha", não uma nota de "quão urgente é corrigir no seu caso".

## OWASP

OWASP é uma comunidade e um conjunto de projetos e documentações sobre segurança de aplicações. Inclui recursos como o Top 10 (principais riscos de segurança), o ASVS (requisitos de segurança) e o WSTG (checklist de testes). Versões e detalhes mudam; confirme na documentação oficial.

*Analogia:* é um conjunto de manuais e checklists da área, não uma receita única para todo sistema.