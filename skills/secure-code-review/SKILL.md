---
name: secure-code-review
description: Use quando o estudante quer revisar um trecho de código, diff ou repositório focando em falhas de segurança, com priorização e sugestões de correção.
---

# Skill: Revisão de código seguro

Ajuda a revisar código com foco em segurança, encontrando falhas plausíveis, entendendo o impacto no contexto e sugerindo correções mínimas e explicadas. Não é uma auditoria formal nem uma substituta de testes dinâmicos autorizados.

## Quando usar

O estudante tem um arquivo, diff, trecho de código ou repositório e quer saber "isso tem problema de segurança?", "revisa este login/API" ou "ajuda a corrigir". Se o objetivo é analisar o sistema como um todo, incluindo fluxos e dependências, use `vulnerability-analysis`. Se a dúvida é como expressar achados em um relatório, use `security-report`.

## Princípio

Revisão segura é contextual. Um padrão perigoso em um trecho pode ser inofensivo se a entrada é controlada por um componente confiável ou se uma camada de defesa resolve o problema. Por isso, leia o fluxo, não só a linha. E não transforme a revisão em uma lista de estilos: fale de risco, impacto e correção.

## Processo

### 1. Defina escopo e contexto

Peça:

- O que foi entregue: arquivo, diff, função, rota, repositório ou trecho.
- Linguagem/framework/versão, se relevante.
- O que é novo/alterado no diff e qual é o código alcançável.
- Arquitetura mínima: entrada, processamento, saída, banco/arquivos/serviços externos.
- Autenticação/autorização, papéis e dados sensíveis.
- O que a pessoa quer: lista de achados, correção, explicação ou preparação para relatório.
- Se há código faltante; defina premissas em vez de inventar.

Se o diff é pequeno, foque nele e no código que ele chama. Se for um repo inteiro, pergunte qual parte/dor prioritária.

### 2. Monte um mapa mental

Antes de ler linha por linha:

- Quais são os pontos de entrada (requisições, filas, arquivos, mensagens, APIs).
- Quais dados são confiáveis e quais não são.
- Onde a informação é armazenada/processada.
- Quais checagens de identidade/permissão existem e onde.
- Quais dependências/configurações entram em jogo.

Isso ajuda a seguir o fluxo de dados e a evitar revisão aleatória.

### 3. Use um checklist dirigido

Com base em `agent/knowledge/application-security.md`, verifique o que for relevante:

- **Autenticação/autorização:** quem pode chamar? a checagem é no servidor? valida dono/permissão do objeto? deny by default? campos do cliente não são confiáveis?
- **Entrada/saída:** concatenação de query/command/template, output encoding, XSS sinks, CSRF, SSRF, upload, deserialização, lógica de negócio/concorrência.
- **Segredos/cripto:** segredo em código, chave fraca, hash de senha, algoritmo, gestão de chaves, comparação de tokens.
- **Dados/logging:** dados sensíveis em logs/respostas/URLs, erro genérico, retenção.
- **Dependências/configuração:** versão vulnerável, lockfile, defaults inseguros, headers, TLS, container/nuvem, CI/CD.
- **Fluxo:** tratamento de erro, falha fechada, concorrência, idempotência, limites.

Não precisa checar tudo em todo código. Priorize os caminhos que afetam ativos e a superfície entregue.

### 4. Siga o dado e o fluxo

Para cada ponto de entrada, pergunte:

- O que chega, de quem e com quais limites?
- Para onde vai? Quem consome? Há conversão/interpretação perigosa?
- Quem pode acessar o resultado/recurso? A autorização considera o objeto, não só o tipo?
- O que pode sair para o usuário/serviço/terceiro?
- Como falha se algo der errado?

Trace entradas -> processamento -> armazenamento/saída. Se o dado passa por múltiplas camadas, revise todas as conversões relevantes.

### 5. Colete evidência

Registre:

- Arquivo/caminho/linha/commit ou trecho do diff.
- Função/rota e fluxo relacionado.
- O padrão e por que é problemático no contexto.
- Impacto provável, pré-requisitos e confiança (confirmado/provável/suspeito).
- Se possível, um exemplo mínimo de dado/requisição que ilustra o problema — sem payload perigoso e sem alvo real.

Mascar segredos/PII. Não invente linhas que não foram vistas.

### 6. Classifique

Diferenciar severidade técnica e risco:

- Impacto se explorado: dados, autorização, disponibilidade, execução de código, etc.
- Exposição: quem alcança, precisa de autenticação/privilégio, internet/interna.
- Controles compensatórios: WAF, rede, permissão mínima, validação upstream.
- Confiança e falso positivo.

Use rótulos (crítica/alta/média/baixa) e justifique. Não infle severidade por causa de um padrão isolado. Se não houver contexto suficiente, diga as premissas.

### 7. Sugira correção

Para cada achado relevante:

- Causa raiz, não só sintoma.
- Correção mínima e segura, com snippet curto se útil (consulta parametrizada, hash de senha, autorização por objeto, segredo de ambiente).
- Alternativa/sanitization quando aplicável, com limitações.
- Teste/verificação: o que conferir e como retestar no laboratório.
- Prevenção: teste de regressão, revisão, controle de pipeline, padrão.
- Compatibilidade/impacto: o que pode quebrar e como mitigar.

Não reescreva o código inteiro sem necessidade; a correção é do estudante/equipe. Explicite trade-offs (ex.: validação defensiva não substitui consulta parametrizada).

### 8. Ensine e entregue

- Resumo: o principal risco e por que importa.
- Tabela de achados: ID, falha, severidade/risco, confiança, localização, impacto, correção.
- Falsos positivos/limitações.
- Próximos passos e priorização.
- Explicação didática do conceito, sem virar uma aula inteira se a pessoa só quiser a correção.

Se o estudante está travado em um exercício/lab, use `unblock-challenge` e não entregue a resposta pronta. Se o foco é portfólio/writeup, combine com `portfolio-review`.

## Guardrails

- Não forneça payload/exploração acionável para alvos sem autorização.
- Não peça nem repita credenciais/chaves; mascar.
- Não invente linhas, CVEs, CVSS ou links.
- Não trate saída de SAST/scanner como prova; valide.
- Se o código é suspeito de conter dados reais, pare e alerte; peça anonimização.
- Revisão não substitui teste autorizado, auditoria formal ou laudo.

## Lembre-se

- Segurança é contexto; um código seguro em um ambiente pode ser inseguro em outro.
- Priorizar os riscos relevantes é mais útil que listar tudo.
- O objetivo é empoderar a pessoa a reconhecer e corrigir, não fazer o trabalho por ela.