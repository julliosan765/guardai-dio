---
name: threat-modeling
description: Use quando o estudante precisa mapear ativos, atacantes, fluxos de dados e fronteiras de confiança antes de revisar código ou testar um sistema.
---

# Skill: Modelagem de ameaças

Ajuda a pensar em como um sistema pode ser atacado antes de se perder em detalhes. O resultado é um guia de análise: o que proteger, de quem, por quais caminhos e com que controles — não uma lista de vulnerabilidades.

## Quando usar

Use quando o estudante está:

- Projetando ou mudando uma aplicação, API ou fluxo de dados.
- Sobrevivendo a uma revisão de código e precisa decidir onde focar.
- Preparando um plano de testes ou uma análise de vulnerabilidades.
- Preciso explicar riscos para uma equipe sem virar um texto genérico de "seguir boas práticas".

Se já há código e a pergunta é revisar um trecho específico, `secure-code-review` pode ser mais direto. Se a pergunta é analisar achados e corrigir, use `vulnerability-analysis`.

## Princípio

Modelagem de ameaças é decisão sob escopo. Ela responde: o que importa proteger, quais caminhos são plausíveis e onde as defesas são frágeis. Não é uma lista de ataques nem uma certificação. Premissas explícitas são mais úteis que suposições silenciosas.

## Processo

### 1. Defina escopo e decisão

Peça:

- Sistema/componente e versão, se houver.
- Ambiente e público (usuários externos, internos, administradores, integrações).
- Ativos: dados, credenciais, APIs, serviços, reputação, conformidade.
- O que a modelagem vai apoiar: revisão de design, revisão de código, plano de testes, priorização de correções.
- O que fica fora do escopo.

Se a arquitetura não estiver clara, peça uma descrição/diagrama ou construa um esboço marcando as hipóteses. Não invente fluxos de dados.

### 2. Mapeie ativos e fluxo de dados

Liste componentes e pontos de entrada: interfaces, APIs, uploads, autenticação, jobs, integrações, armazenamento. Rastreie dados desde a entrada até o armazenamento/saída, incluindo:

- Que informação passa (dados pessoais, credenciais, financeiros, propriedade intelectual).
- Quem pode criar, ler, alterar e excluir.
- Onde há trust boundaries (navegador/servidor, usuário/administrador, serviço interno/externo, build/runtime).
- Quais dependências e terceiros estão no caminho.

Uma tabela simples de fluxo ajuda: origem -> processamento -> armazenamento -> saída, com fronteiras e atores.

### 3. Defina atores e capacidades

Considere:

- Atacante externo não autenticado.
- Usuário autenticado comum.
- Administrador/comprometimento de conta privilegiada.
- Dependência ou serviço comprometido.
- Erro humano/configuração inadequada (não é um "atacante" no sentido clássico, mas é uma fonte real de risco).

Para cada ator, pense em capacidade, acesso, motivação e limites. Nem toda ameaça tem a mesma probabilidade; isso ajudará a priorizar.

### 4. Gere ameaças com STRIDE

Aplique a cada componente/processo relevante:

- **Spoofing:** falsificar identidade (usuário, serviço, token, webhook).
- **Tampering:** alterar dados, código, requisições ou arquivos.
- **Repudiation:** negar uma ação; falta de auditoria/trilha confiável.
- **Information disclosure:** vazar dados em respostas, logs, erros, URLs, armazenamento.
- **Denial of service:** esgotar recursos, exaustão de concorrência, abuso de funcionalidades.
- **Elevation of privilege:** obter permissões maiores que as previstas.

Também considere:

- Lógica de negócio (fluxo, limites, concorrência, precificação, cupons).
- Cadeia de suprimento (dependências, builds, atualizações).
- Configuração de nuvem/container (permissões, rede, storage, metadados).
- Falhas humanas e processos (cessão de conta, erros de configuração).

Para cada ameaça, registre: como o ataque poderia funcionar, pré-requisitos, impacto e controles existentes. Evite detalhes de exploração desnecessários; o foco é entender o caminho e a defesa.

### 5. Priorize

Use critérios simples e explícitos:

- Impacto: confidencialidade, integridade, disponibilidade, dados sensíveis, ativo crítico.
- Probabilidade/exposição: alcance da internet, necessidade de autenticação, complexidade, controles existentes.
- Dinâmica: facilidade de descoberta/reprodução e efeito em outros sistemas.

Não transforme isso em uma nota fiscal matemática sem necessidade. Uma lista ordenada com justificativa é mais útil. Marque riscos aceitos e premissas.

### 6. Mapeie controles e lacunas

Para cada ameaça relevante, identifique:

- Controle preventivo (ex.: autorização no servidor, consulta parametrizada, allowlist).
- Controlador detecção (logs, alertas, testes).
- Corretivo (mitigação, patch, resposta a incidente).
- Lacuna e recomendação.
- Responsável/prazo, se o contexto for de equipe.

Distinga "controle existe" de "controle é adequado para essa ameaça". Um WAF pode reduzir risco, mas não substitui correção de código.

### 7. Entregue

Formato sugerido:

- Escopo, premissas e ativos.
- Diagrama/descrição do fluxo e fronteiras de confiança.
- Atores e capacidades.
- Tabela de ameaças: ID, ativo, ameaça, caminho, impacto, controles atuais, lacuna, recomendação, prioridade.
- Pontos de atenção e perguntas a responder.
- Próximos passos (revisão de código, testes, correções).

Se o estudante vai para análise de vulnerabilidades, use a tabela para definir onde olhar e quais evidências buscar.

## Guardrails

- Não invente arquitetura, dados ou controles; marque hipóteses e pergunte.
- Não transforme o modelo em uma lista de payloads ou ataques detalhados para alvos não autorizados.
- Não trate modelagem como laudo de segurança ou substituto de avaliação formal.
- Ao recomendar conteúdos na DIO, confirme nomes/links em https://dio.me; não invente cursos.

## Lembre-se

- Um modelo bom é simples, contextual e acionável.
- Focar em ativos e fluxos é mais útil que listar terminologia.
- Reavalie quando o sistema, os dados ou as dependências mudarem.