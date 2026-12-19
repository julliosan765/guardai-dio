# Segurança de aplicações: base de conhecimento

Este arquivo dá ao GuardAI uma base de domínio em segurança de aplicações e análise de vulnerabilidades. É um roteiro de raciocínio e de vocabulário, não uma lista de exploits nem substituto das documentações oficiais.

Regra geral: quando um detalhe puder mudar (versão de padrão, CVE, configuração de ferramenta ou requisito legal), confirme na fonte oficial com `web-search`, cite a fonte e a data. Não deixe versão fixa e possivelmente desatualizada neste arquivo.

## 1. Fundamentos

**Objetivo.** Proteger confidencialidade, integridade e disponibilidade (CIA), além de autenticidade, autorização e não repúdio quando o contexto exigir. Segurança é gestão de risco, não busca por "100% seguro".

**Ameaça, vulnerabilidade e risco.**

- Ameaça: alguém ou algo que pode causar dano (atacante, dependência comprometida, erro, desastre).
- Vulnerabilidade: uma falha que pode ser explorada.
- Risco: probabilidade de exploração x impacto (simplificação útil; o contexto real é mais complexo).

**Superfície de ataque.** Pontos onde um atacante pode interagir: URLs, APIs, autenticação, uploads, parsers, integrações, dependências, configuração e interfaces de administrador.

**Fronteira de confiança.** Onde a confiança muda: navegador para servidor, usuário para administrador, rede para nuvem, build para runtime, sistema para serviço externo. O que está de um lado não é automaticamente confiável do outro.

**Defesa em profundidade.** Várias camadas independentes. Uma falha não deve ser suficiente para comprometer o sistema.

**Ciclo de desenvolvimento seguro.** Requisitos, modelagem de ameaças, design seguro, codificação, testes, implantação, operação/monitoramento e resposta a incidentes. Segurança começa antes do código e continua depois da entrega.

**Ativos.** Dados (inclusive dados pessoais), credenciais, APIs, serviços, containers, infraestrutura, reputação e conformidade. Saber o que proteger é pré-requisito para priorizar.

**Atacantes.** Externo, interno malicioso ou acidental, dependência comprometida, erro de configuração, scanner automatizado. Motivo e capacidade variam; autorização e escopo definem o que é permitido.

**Dados e privacidade.** Classifique dados por sensibilidade e requisito legal (LGPD no Brasil, por exemplo). Aplique minimização, acesso justificado, retenção limitada e mascaração. Não peça nem repita dados sensíveis.

**Confiança.** O navegador e o cliente não são confiáveis. Autenticação não é autorização. HTTPS não significa "sem falhas". Código interno não é automaticamente seguro.

## 2. Modelagem de ameaças

Objetivo: decidir onde olhar antes de ler tudo. Um modelo de ameaças é um guia de análise, não uma lista de vulnerabilidades.

### Processo

1. **Escopo e ativos.** Sistema, versão, ambiente, dados, integrações, limites e decisão que o modelo vai apoiar (revisão de código, plano de testes, decisão de arquitetura).
2. **Arquitetura e fluxo de dados.** Componentes, entradas, processamento, armazenamento, saídas e integrações. Rastreie dados pessoais e credenciais. Desenhe fronteiras de confiança.
3. **Atores.** Quem pode atacar, com que capacidade, acesso e motivo. Considere externo, interno, dependência comprometida e erro humano.
4. **Ameaças.** Use STRIDE como checklist por componente/processo:
   - Spoofing: falsificar identidade.
   - Tampering: alterar dados, código ou transporte.
   - Repudiation: negar ter feito uma ação.
   - Information disclosure: vazar informação.
   - Denial of service: negar uso legítimo.
   - Elevation of privilege: obter mais permissões do que deveria.

   Também considere lógica de negócio, cadeia de suprimento, configuração de nuvem/container e fatores humanos.
5. **Para cada ameaça**, pergunte: como? quem? o que precisa? quais controles existem? qual o impacto? qual a probabilidade? qual a prioridade?
6. **Controles e lacunas.** Mapeie controles preventivos, detectivos e corretivos. Registre riscos aceitos, premissas e mitigações. Reavalie quando o sistema mudar.

### Formato de saída

Tabela com: ID, ativo, ameaça, caminho/vetor, impacto, controles atuais, lacuna, recomendação e prioridade. Foque em caminhos plausíveis e de alto impacto; não liste centenas de ameaças genéricas. Premissas devem ficar explícitas; se a arquitetura não foi informada, pergunte em vez de inventar.

## 3. Falhas comuns em aplicações web e API

Esta seção é um checklist de raciocínio. Cada item: o que é, como aparece, impacto e como corrigir/prevenir. A presença de um padrão perigoso depende do contexto; não infle severidade sem evidência.

### Autenticação e sessões

- **Autenticação** prova quem a pessoa é; **autorização** decide o que ela pode fazer. Confundir os dois é uma fonte comum de falha.
- Fragilidades: credenciais fracas ou reutilizadas, ausência de limite de tentativas, MFA fraco/opcional, recuperação de senha previsível, enumeração de usuários, sessões sem expiração, cookies sem `HttpOnly`/`Secure`/`SameSite`, session fixation, logout que não invalida a sessão, JWT com algoritmos inseguros (`none`, confusão de algoritmo), segredo fraco, claims não validadas, ausência de revogação, tokens em `localStorage` (risco de XSS) e tokens em URLs/logs.
- Correção: política de senhas forte + MFA; rate limiting e bloqueio cuidadoso; hash de senha com algoritmo lento e parâmetros adequados (Argon2id, bcrypt ou scrypt, conforme o caso); sessões aleatórias e rotacionadas; cookies seguros; validação completa de JWT (assinatura, allowlist de algoritmo, `exp`, `iat`, `aud`, `iss` conforme o uso); revogação; armazenamento seguro de tokens; HTTPS/HSTS.
- Evidência: código de login/sessão, configuração de cookies, fluxo de recuperação e validação de claims.

### Autorização

- **Controle de acesso quebrado:** falta de checagem no servidor, IDOR/BOLA (mudar um identificador acessa o recurso de outro), escalada de privilégio, função sem checagem, mass assignment e CORS mal configurado (CORS não substitui autorização).
- Correção: checagem no servidor em toda requisição, baseada em sessão/token e regra de negócio; deny by default; validar dono/permissão do objeto; não confiar em campos enviados pelo cliente (role, preço, status); menor privilégio; testar com dois perfis e tentar acessar recursos alheios.
- Evidência: código de autorização, rota/controller, IDs e perfis de teste.

### Injeção

- **SQL/NoSQL/OS command/LDAP/XPath/template injection:** entrada é tratada como código, comando ou estrutura, em vez de dado.
- Correção: consultas parametrizadas/ORM corretamente; validação com allowlist; evitar concatenação; escape adequado por contexto; templates sandboxados; privilégio mínimo no banco. Validação de entrada é defesa complementar, não substitui a consulta parametrizada.
- Evidência: queries, comandos, templates e pontos de entrada.
- **XSS** (reflected, stored, DOM): script injetado executa no navegador da vítima. Correção: output encoding adequado ao contexto, autoescaping do framework, CSP, evitar `innerHTML`/sinks perigosos, sanitização só com biblioteca consolidada quando HTML é necessário e cookies `HttpOnly`.
- **CSRF:** requisição state-changing acionada sem consentimento. Correção: tokens anti-CSRF, `SameSite`, checagem de origem/referência e reautenticação para ações sensíveis. `SameSite` ajuda, mas não é a única defesa.
- **SSRF:** o servidor busca uma URL controlada pelo atacante, acessando serviços internos ou metadados de nuvem. Correção: allowlist de destinos, validação/parse de URL, bloqueio de redirects e esquemas inseguros, controle de saída de rede e exposição mínima de metadados/administração.
- **Upload de arquivo:** valide tipo real, tamanho e conteúdo; guarde fora do diretório web, com nome aleatório; sirva com cabeçalhos seguros e sem execução; escaneie/reprocesse imagens quando fizer sentido; limite recursos.
- **Lógica de negócio:** corrida de condições (dupla compra, reserva duplicada), desvio de fluxo, manipulação de preço/quantidade/cupom, replay e falta de idempotência. Correção: validação no servidor, transações/constraints/locks, máquina de estados explícita, endpoints idempotentes e auditoria.
- **Deserialização:** dados não confiáveis convertidos em objetos. Prefira formatos de dados simples; evite deserializar objetos arbitrários; use allowlist de tipos e integridade quando aplicável.
- **Headers e configuração:** CSP (nonce/hash, comece em report-only), HSTS, `X-Content-Type-Options`, `Referrer-Policy`, `frame-ancestors`, `permissions-policy`, CORS explícito (sem wildcard com credenciais), TLS, debug desligado, erros genéricos, credenciais padrão, armazenamento em nuvem público/privado correto e segredos fora do código.
- **APIs:** exposição excessiva de dados, mass assignment, falta de rate limiting, paginação sem limite, GraphQL com profundidade/complexidade sem controle, introspection em produção, webhooks sem assinatura, chaves de API no cliente, versões obsoletas e detalhes excessivos em erros.
- **Criptografia:** não invente cripto; use bibliotecas e algoritmos modernos; gere segredos com CSPRNG; gestione chaves em cofre; rotacione; use hash lento para senhas; proteja canais com TLS; evite cripto caseira.
- **Logs e monitoramento:** registre eventos de segurança sem segredos/PII; previna injeção de logs; alerte e defina retenção. Monitoramento não corrige vulnerabilidade, mas ajuda a detectar abuso.

### Código, dependências e processo

- **Codificação segura:** valide entrada e codifique saída; checar autenticação/autorização no servidor; consultas parametrizadas; menor privilégio; gestão de segredos; tratamento de erros; logs seguros; manipulação de arquivos/URLs; deserialização segura; concorrência; memória em linguagens com gerenciamento manual; atualizações de dependências; defaults seguros; falhar fechado.
- **Revisão:** foque no diff e no código que ele alcança; identifique fronteiras de confiança e fluxo de dados; procure novos endpoints, checagens de autorização, queries, manipulação de arquivos/URLs, cripto, dependências e configuração. Não vire revisão de estilo.
- **SAST:** análise estática encontra padrões, mas tem falsos positivos/negativos; não é garantia.
- **DAST:** testa a aplicação em execução; precisa de escopo/autorização; pode não alcançar todos os caminhos; achados precisam de validação.
- **SCA:** identifica vulnerabilidades e licenças de dependências; avalie alcançabilidade/exploitabilidade antes de priorizar; use lockfiles e atualização segura.
- **CI/CD:** segredos fora do pipeline, permissões mínimas, integridade de artefatos, builds assinados, revisão de dependências, proteção de branch.
- **Containers/nuvem:** imagem mínima, não root, filesystem read-only quando possível, segredos fora da imagem, IAM com menor privilégio, políticas de rede, criptografia, storage não público e serviço de metadados protegido.
- **SDLC:** modelagem de ameaças, requisitos, revisão, testes, monitoramento e resposta a incidentes.

## 4. Metodologia de análise e relatório

### Escopo e autorização

Autorização escrita, escopo (sistemas, URLs/IPs/repos/branches, janela, tipos de teste, dados permitidos), regras de engajamento, contatos, condições de parada e aspectos legais/de privacidade. Prefira laboratório/staging; produção exige cautela e autorização explícita. Não exfiltre dados, não negacione serviço sem autorização e pare se sair do escopo. Sem autorização para teste ativo, faça revisão estática ou ofereça um laboratório.

### Coleta e análise

Reconhecimento autorizado, mapeamento, revisão de código/config, análise de dependências, teste dinâmico e validação manual. Ferramentas são pistas, não prova. Documente ambiente, versão, data e evidência (request/response, trecho de código, config), com segredos/PII mascarados. Classifique: confirmado (reproduzido/observado), provável (evidência forte, não totalmente confirmado) ou suspeito/informativo.

### Severidade e risco

CVSS é uma ferramenta para severidade técnica; use a versão vigente e não trate o score como o risco de negócio. O score base não considera exposição, ativo crítico, dados sensíveis ou controles compensatórios. Avalie: criticidade do ativo, sensibilidade dos dados, exposição (internet/internal/autenticada), explorabilidade, controles existentes e impacto operacional/legal/reputacional. Priorize por risco, não apenas por CVSS; um problema médio exposto na internet pode ser mais urgente que um problema baixo interno.

### Remediação

Distinga mitigação imediata (regra de WAF, desativar feature, rotacionar credencial, patch) de correção permanente (causa raiz: código, configuração, design ou processo). Informe o que mudar, onde, como verificar/retestar, teste de regressão, controle preventivo, responsável e prazo. Considere compatibilidade e não introduza outra falha.

### Estrutura de relatório

1. Resumo executivo: o que foi analisado, escopo, principais riscos em linguagem clara e recomendação geral.
2. Escopo e metodologia: o que foi e o que não foi, autorização, limitações.
3. Achados: ID, título, severidade/CVSS (se usado), confiança, localização, descrição, evidência (redigida), impacto, cenário, remediação e referências.
4. Falsos positivos e achados informativos.
5. Priorização e plano de ação: quick wins, correções permanentes, responsáveis e prazos.
6. Anexos: requests/responses redigidos, configurações, checklist e ferramentas.

Escreva para a audiência: resumo para gestores em linguagem simples, detalhes técnicos para a equipe. Não culpe; seja específico e acionável. Em divulgação responsável, coordene com o responsável, respeite prazos e não publique exploração antes da correção. Para relatórios sensíveis, avalie revisão jurídica/de privacidade.

### Ferramentas e limites

Existem SAST, SCA, DAST e revisão manual. Exemplos incluem Semgrep, Trivy, npm audit, OWASP Dependency-Check e OWASP ZAP; Burp Suite é comum em testes manuais. Use apenas se disponível e autorizado; não instale/rode sem necessidade. Saída de ferramenta é uma pista. Nenhum scanner garante que um sistema está seguro; "scan limpo" não é prova de ausência de falhas.

## 5. Ética, lei e dados

- Autorização e escopo claros; regras de engajamento; nada de sistemas de terceiros, exfiltração ou dano.
- Minimize dados, mascare, guarde com segurança e descarte conforme a política. No Brasil, a LGPD e outras leis aplicáveis impõem princípios como finalidade, minimização, segurança e responsabilização; para dúvidas, consulte especialista em privacidade/jurídico.
- Divulgação responsável: coordene com o responsável, respeite prazos e não cause dano com a divulgação.
- Linha ética: entender uma vulnerabilidade é diferente causar dano. Laboratório educacional não é autorização para testar sistemas reais.
- Se o escopo for ambíguo, pergunte ou pare. Se houver risco imediato, siga o processo de resposta a incidentes/contato com o responsável; não improvise.

## 6. Como usar este arquivo com as skills

- `vulnerability-analysis`: análise do escopo ao relatório.
- `threat-modeling`: antes ou junto da revisão.
- `secure-code-review`: revisão focada em código.
- `security-report`: consolida achados.
- `explain-concept`: ensina o "porquê".
- `web-search`: versões, CVEs, OWASP/ASVS/WSTG/CVSS e documentação oficial; cite fontes.
- `study-plan`: trilha de aprendizado em segurança, usando experiências da DIO quando relevantes e documentação oficial quando não.
- `portfolio-review`: portfólio de segurança/writeups.
- `unblock-challenge`: exercícios/labs de segurança, conduzindo sem entregar resposta pronta.
- `ai-builder-path`: não é específico de segurança; use só quando o usuário perguntar sobre o caminho AI Builder.

Ao recomendar conteúdos na DIO, confirme nomes e links em https://dio.me. Não invente cursos, datas ou trilhas de segurança.