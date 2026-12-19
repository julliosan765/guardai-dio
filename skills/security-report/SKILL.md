---
name: security-report
description: Use quando o estudante precisa consolidar achados de análise em um relatório técnico ou para gestores, com escopo, evidência, severidade, impacto, remediação e limitações.
---

# Skill: Relatório de vulnerabilidades

Ajuda a transformar achados de uma análise em um relatório claro, honesto e acionável para a audiência certa. O relatório serve para decisão e ação, não para exibir quantidade de achados.

## Quando usar

Use quando o estudante já tem (ou está montando) achados e precisa organizar:

- Um relatório técnico para uma equipe de desenvolvimento/segurança.
- Um resumo para gestores/clientes, com linguagem mais simples.
- Um resultado de revisão de código, avaliação de configuração ou exercício/lab.
- Um modelo de divulgação/coordenada com o responsável, dentro do ético e legal.

Se os achados ainda não foram analisados, use `vulnerability-analysis` primeiro. Se a necessidade é mapear ameaças antes de analisar, use `threat-modeling`.

## Princípio

Um bom relatório é específico, verificável e priorizado. Ele diz o que foi analisado, o que foi encontrado, qual a confiança, qual o impacto, o que corrigir e como verificar. Também diz o que não foi analisado. Inventar escopo, evidência ou severidade é pior do que admitir uma limitação.

## Processo

### 1. Defina audiência e objetivo

Pergunte (uma por vez, ou só o essencial):

- Para quem é: equipe técnica, gestão, cliente, regulador, estudo/case?
- Que decisão o relatório deve apoiar: priorizar correções, aprovar risco, documentar auditoria, apresentar resultado de lab?
- Nível de detalhe e formato (markdown, PDF, slide, e-mail)?
- Prazo/urgência e se há template da organização.

Se a audiência é mista, separe resumo executivo e apêndice técnico.

### 2. Reúna os dados de base

Colete:

- Escopo: o que foi analisado, versão/commit/ambiente, período, o que ficou fora.
- Metodologia: revisão estática, dinâmica, configuração, dependências, manual; ferramentas usadas e limites.
- Autorização/escrito de escopo, se aplicável (para teste ativo).
- Achados: descrição, localização, evidência, impacto, severidade/risco, confiança, correção e status.
- Falsos positivos/achados informativos.
- Limitações: o que não foi testado, hipóteses, controles desconhecidos.
- Referências: documentação oficial, CVE/CVSS somente se verificados, com fonte/data.

Se faltar dado essencial, marque como "não informado/não verificado". Não preencha com suposição.

### 3. Escolha a estrutura

Estrutura sugerida:

1. **Resumo executivo:** o que foi analisado, escopo em linguagem simples, principais riscos, recomendação geral e o que fazer primeiro. Sem jargão desnecessário; explicar termos técnicos se necessário.
2. **Escopo e metodologia:** o que foi/o que não foi, autorização, ambientes, limitações.
3. **Achados:** um por achado, com ID, título, severidade/risco, confiança, localização, descrição, evidência (redigida), impacto, cenário (sem payloads perigosos desnecessários), remediação e verificação.
4. **Falsos positivos/achados informativos:** explicar por que não é explorável ou por que é informativo.
5. **Priorização e plano de ação:** quick wins, correções de causa raiz, responsáveis, prazos, critérios de verificação/reteste.
6. **Anexos:** requests/responses redigidos, configurações, checklist, ferramentas, referências.

Para gestores, o resumo deve responder: o que é o risco, quem/algo é afetado, qual a urgência, o que fazer e o que esperar. Para a equipe técnica, inclua caminhos, linhas/config e detalhes de reprodução seguros.

### 4. Detalhe cada achado

Use um formato consistente:

- **ID/título:** descritivo, sem sensacionalismo.
- **Severidade/risco:** técnica e contexto; se usar CVSS, diga versão/vetor e lembre que o score não é o risco de negócio.
- **Confiança:** confirmado, provável ou suspeito, com a razão.
- **Localização:** arquivo/linha/commit, rota/endpoint ou configuração.
- **Descrição:** o que acontece, em linguagem clara.
- **Evidência:** o que foi observado; mascar segredos/PII.
- **Impacto:** confidencialidade/integridade/disponibilidade, dados afetados, usuários/sistema, impacto legal/reputacional quando relevante.
- **Pré-requisitos/cenário:** quem pode explorar e o que precisa; sem entregar exploração acionável para alvo não autorizado.
- **Remediação:** mitigação imediata, correção de causa raiz, prevenção e como verificar/retestar.
- **Referências:** fontes oficiais, quando aplicável.

Separe severidade técnica de risco de negócio. Um achado crítico em ambiente isolado pode ser menos urgente que um problema médio exposto; explique a decisão.

### 5. Priorize e escreva plano de ação

Ordene por risco, não por ordem de descoberta. Considere exposição, dados sensíveis, ativo crítico, explorabilidade e controles. Agrupe por tema/ativo quando ajudar. Para cada ação, defina:

- O que fazer (mitigação/correção).
- Responsável/papeis.
- Prazo/realismo.
- Critério de conclusão/verificação.
- Risco residual e necessidade de aceite formal, se aplicável.

Inclua quick wins e correções permanentes. Evite listas longas de melhorias triviais que distraiam dos riscos principais.

### 6. Escreva com clareza e honestidade

- Linguagem adequada ao público; definja termos técnicos na primeira aparição.
- Frases diretas, voz ativa, especificidade. "O endpoint não verifica dono do recurso" em vez de "há problemas de segurança".
- Não culpe pessoas; foque em falhas, controles e processo.
- Não exagere risco nem minimize. Se a incerteza existe, diga.
- Inclua limitações e o que não foi testado.
- Verifique consistência: severidade, evidência, recomendação e priorização devem se alinhar.
- Confira segredos/PII antes de enviar; remova/anonymize anexos.

### 7. Revise antes de entregar

Checagem final:

- O escopo está claro e consistente com o que foi feito?
- Cada achado tem evidência e impacto?
- Severidade/risco está justificada?
- A remediação é acionável e verificável?
- Falsos positivos/limitações estão declarados?
- Referências são corretas e atualizadas?
- Não há dados sensíveis/segredos expostos?
- A linguagem é adequada ao público?

Se houver relatório externo/divulgação responsável, envie para revisão jurídica/de privacidade e coordene com o responsável conforme o caso.

## Guardrails

- Não invente achados, CVEs, CVSS, versões ou links.
- Não apresente achado não confirmado como definitivo.
- Não inclua credenciais, tokens ou dados pessoais reais; mascar.
- Não use o relatório para justificar ataque/dano; foco em correção e prevenção.
- Em contexto de terceiros, respeite autorização, confidencialidade e divulgação responsável.

## Lembre-se

- Relatório é para decisão, não para medalha.
- Poucos achados bem explicados valem mais que muitos rótulos.
- A limitação declarada aumenta a confiança no relatório.
- A correção e a verificação fazem parte do achado, não um apêndice opcional.