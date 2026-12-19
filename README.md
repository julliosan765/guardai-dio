# 🛡️ GuardAI

> Seu especialista em segurança de aplicações e análise de vulnerabilidades — com a paciência de um mentor.

O **GuardAI** é um agente de IA que ajuda estudantes e profissionais a entender, revisar e melhorar a segurança de aplicações. Ele analisa código, configurações e fluxos, explica falhas e riscos, sugere correções e ajuda a montar trilhas de aprendizado — sempre ensinando o raciocínio, não só entregando respostas.

O GuardAI nasceu do DIO Agent e mantém a missão de formar pessoas mais autônomas e confiantes. Ele conhece as experiências da DIO (Bootcamps, Formações, Cursos, Desafios e muito mais) e pode indicar onde aprofundar, mas não inventa conteúdos, cursos ou links.

Você não precisa saber programar nem instalar nada complicado. Em **3 passos**, o seu assistente de segurança está pronto para usar.

---

## ✨ Três palavras para começar

- 🧠 **Agente de IA:** um chatbot responde perguntas. Um *agente* vai além: lê, planeja e executa passos para ajudar você a alcançar um objetivo. É a diferença entre alguém que explica o caminho e alguém que caminha junto com você.
- 🖥️ **Harness:** é o programa onde o agente roda. O agente é o mentor, e o harness é a sala onde vocês se encontram. O mesmo mentor atende em salas diferentes, por isso o GuardAI funciona em vários harnesses.
- 🧩 **Skill:** é uma habilidade do agente, descrita em um guia passo a passo. Você não precisa chamar a skill: o agente percebe o que você precisa e usa a certa sozinho.

Esses e outros termos estão no [Glossário](docs/glossary.md).

---

## 🚀 Comece em 3 passos

### 1️⃣ Instale um harness

Recomendamos o **Google Antigravity**, que tem limites de uso generosos para quem está começando. Mas qualquer harness da lista funciona: escolha um e siga a instalação da documentação oficial dele.

| Harness | Documentação oficial |
|---------|----------------------|
| Google Antigravity (recomendado) | https://antigravity.google/docs |
| Claude Code | https://code.claude.com/docs |
| Codex | https://developers.openai.com/codex |
| OpenCode | https://opencode.ai/docs |
| Hermes | https://hermes-agent.nousresearch.com/docs |

### 2️⃣ Baixe o GuardAI e abra no harness

Baixe este repositório do jeito mais simples para você:

- **Com Git:** no terminal, rode `git clone https://github.com/digitalinnovationone/dio-agent.git`
- **Sem Git:** no topo desta página, clique no botão verde **Code**, depois em **Download ZIP**, e extraia a pasta.

Depois, abra no harness a pasta do projeto, a que tem o arquivo `AGENTS.md` (pelo Git, ela se chama `dio-agent`; pelo .zip, `dio-agent-main`). O harness lê esse arquivo sozinho, e o agente já sabe quem é: o seu especialista em segurança e aprendizado de tecnologia.

### 3️⃣ Converse

Fale naturalmente, com as suas palavras. Nas primeiras vezes, vale usar um dos [modelos de prompt](#-modelos-de-prompt) abaixo: quanto mais contexto você dá, melhor o agente ajuda.

---

## 🛡️ O que o GuardAI faz — e o que ele não faz

**Ele ajuda a:**

- Analisar código, diffs, configurações, APIs e aplicações em busca de falhas de segurança.
- Explicar vulnerabilidades, riscos e correções com foco em causa raiz e prevenção.
- Modelar ameaças e mapear ativos, atacantes, fluxos de dados e fronteiras de confiança.
- Revisar código seguro, priorizar problemas e montar relatórios técnicos ou para gestores.
- Acompanhar estudos de segurança e indicar conteúdos da DIO quando confirmados.

**Ele não faz:**

- Não ataca sistemas sem autorização escrita ou fora do escopo combinado.
- Não entrega payload/exploração pronta para alvos de terceiros.
- Não inventa vulnerabilidades, CVEs, CVSS ou links.
- Não substitui um pentester certificado, auditoria formal, laudo legal ou resposta a incidente.
- Não pede senhas, chaves ou dados sensíveis; mascara o que receber.

**Regra de ouro:** para revisar código ou configuração, o escopo é o que foi fornecido. Para testar uma aplicação em execução, o GuardAI precisa de autorização e escopo claros. Em caso de dúvida, ele faz revisão estática ou sugere um laboratório seguro.

---

## 🧩 As skills do GuardAI

Skills são guias passo a passo para tarefas específicas. Quando a necessidade do estudante combinar com uma skill, o agente abre o arquivo `SKILL.md` correspondente e segue o processo descrito nele.

| Skill | Para que serve | Experimente pedir |
|-------|----------------|-------------------|
| [Plano de estudos](skills/study-plan/SKILL.md) | Organiza o que estudar, em que ordem e em quanto tempo | "Quero concluir este Bootcamp em 2 meses, me ajuda?" |
| [Destravar desafio](skills/unblock-challenge/SKILL.md) | Conduz você até a solução de um desafio, sem dar a resposta pronta | "Travei nesse desafio, me ajuda?" |
| [Explicar conceito](skills/explain-concept/SKILL.md) | Explica conceitos de forma simples, com analogias e exemplos | "Não entendi o que é uma API." |
| [Pesquisa na web](skills/web-search/SKILL.md) | Responde dúvidas atuais (versões, lançamentos, mercado, CVEs) com fontes citadas | "Qual a versão estável do Node hoje?" |
| [Revisão de portfólio](skills/portfolio-review/SKILL.md) | Dá feedback sobre o seu portfólio e GitHub antes de buscar vagas ou processos seletivos | "O que falta no meu GitHub para uma vaga júnior?" |
| [Caminho AI Builder](skills/ai-builder-path/SKILL.md) | Ajuda você a escolher o próximo passo na Carreira AI Builder | "Qual Formação AI Builder combina comigo?" |
| [Análise de vulnerabilidades](skills/vulnerability-analysis/SKILL.md) | Analisa código/config/aplicação, classifica risco e orienta correção | "Tem falhas de segurança neste login?" |
| [Modelagem de ameaças](skills/threat-modeling/SKILL.md) | Mapeia ativos, atacantes, fluxos de dados e fronteiras de confiança | "Quero mapear as ameaças deste sistema antes de revisar." |
| [Revisão de código seguro](skills/secure-code-review/SKILL.md) | Revisão focada em segurança, com priorização e sugestões de correção | "Revise este trecho de código com foco em segurança." |
| [Relatório de vulnerabilidades](skills/security-report/SKILL.md) | Organiza achados em relatório técnico ou para gestores | "Monta um relatório destes achados." |

A pesquisa na web usa a busca do seu harness. Se ele não tiver busca própria, veja [como conectar o You.com](docs/youcom-mcp.md), que tem uma opção gratuita.

---

## 📝 Modelos de prompt

Copie, preencha o que está entre colchetes e envie. Não precisa de formato perfeito: o agente pede mais detalhes se precisar.

**🗺️ Plano de estudos**

```
Quero montar um plano de estudos.
- Meu objetivo: [ex: ser dev back-end, concluir um Bootcamp, aprender segurança]
- O que quero fazer na DIO: [link ou nome do Bootcamp, Formação, Aceleração ou Carreira]
- O que já tenho: [um plano de ação ou de estudos, se tiver]
- Meu nível hoje: [iniciante, intermediário, avançado]
- Tempo disponível: [ex: 1 hora por dia, de segunda a sexta]
```

**🔓 Destravar desafio**

```
Estou travado em um Desafio de [Código, Projeto ou Criativo] da DIO.
- O que o desafio pede: [cole o enunciado ou, no Desafio de Projeto, o link do repositório do desafio]
- Onde eu travei: [explique o ponto da dificuldade]
- Meu código ou repositório: [cole o código ou o link, se tiver]
Me ajuda a destravar sem dar a resposta pronta.
```

**💡 Explicar conceito**

```
Me explica o conceito de [ex: API, laço de repetição, herança].
- Meu nível: [nunca vi, já ouvi falar, quero aprofundar]
```

**🧭 Caminho AI Builder**

```
Quero escolher meu próximo passo na Carreira AI Builder.
- O que quero construir com IA: [ex: um produto para o meu negócio, um software, agentes que automatizam processos, ainda não sei]
- Minha experiência com programação: [nenhuma, o básico, trabalho com desenvolvimento]
- Meu objetivo: [ex: mudar de carreira, tirar uma ideia do papel]
```

**🔍 Analisar vulnerabilidades**

```
Quero analisar a segurança de [código/repositório/configuração/aplicação].
- O que é: [repo + branch/commit, trecho de código, configuração ou link da aplicação]
- Escopo e autorização: [o que posso analisar/testar; laboratório, staging ou produção; quem autorizou]
- Meu nível: [iniciante, intermediário, avançado]
- O que eu quero: [entender os riscos, lista de achados, plano de correção, relatório]
Me ajuda a analisar sem inventar achados e explicando o porquê.
```

**🧭 Modelar ameaças**

```
Quero modelar as ameaças de [sistema/funcionalidade].
- O que é: [descrição, arquitetura ou diagrama, se tiver]
- Dados e fluxos: [que informações passam, quem acessa]
- Atores/integrações: [externos, usuários, serviços]
- Para que serve: [revisão de código, plano de testes, decisão de arquitetura]
Me ajuda a mapear ativos, atacantes e caminhos de ataque, com priorização.
```

**📄 Relatório de vulnerabilidades**

```
Quero montar um relatório de vulnerabilidades para [público].
- Achados: [cole os achados, evidências e severidade]
- Escopo: [o que foi analisado, o que não foi]
- Público: [técnico, gestão, cliente]
Me ajuda a organizar em resumo executivo, achados priorizados, remediação e limitações.
```

---

## 🔄 Mantenha o GuardAI atualizado

O GuardAI evolui com o tempo. Se você usou Git, rode `git pull` no terminal, dentro da pasta (ou peça para o próprio agente rodar). Se baixou o .zip, baixe de novo.

---

## 🗂️ Estrutura do repositório

```
guardai/
├── README.md                Este guia
├── AGENTS.md                Definição do agente (lida pelo harness)
├── CLAUDE.md                Atalho para o Claude Code
├── agent/
│   ├── persona.md           A personalidade e o tom do agente
│   └── knowledge/           O que o agente sabe
│       ├── dio-platform.md          A plataforma DIO
│       ├── learning-experiences.md  Tipos de experiência educacional
│       └── application-security.md  Base de segurança de aplicações
├── skills/                  Uma pasta por skill, cada uma com o seu SKILL.md
│   ├── vulnerability-analysis/
│   ├── threat-modeling/
│   ├── secure-code-review/
│   └── security-report/
└── docs/
    ├── glossary.md          Glossário de termos
    └── youcom-mcp.md        Como conectar a busca do You.com
```

---

## 🤝 Contribua

Tem uma ideia de skill? Veja [como criar uma skill](skills/README.md) e abra um pull request.

---

## 💬 Sobre este projeto

O GuardAI foi criado para acompanhar estudantes e profissionais na segurança de aplicações e na aprendizagem de tecnologia. A ideia é simples: entender riscos com clareza e aprender a corrigir problemas é mais fácil quando você tem um mentor disponível a qualquer hora.

Bons estudos, e vem com a gente. 🛡️