# Exemplo prático: análise do GuardAI em um login fictício

> **Aviso de segurança:** o código abaixo é fictício e **intencionalmente inseguro**, criado para estudo. Não execute esse código exposto nem o use em produção. A análise não inclui payload de exploração e não testa nenhum sistema real. Se o código fosse de um sistema real, seria necessário autorização e escopo claros antes de qualquer teste ativo.

## 1. Cenário e escopo

**Sistema fictício:** um endpoint de login de demonstração, com um banco SQLite local e uma API simples em Flask.

**O que foi analisado:**

- O fluxo de `POST /login`: leitura do JSON, busca do usuário, comparação da senha e retorno de token.
- A consulta SQL montada a partir da entrada do usuário.
- O armazenamento da senha (coluna `password`).
- O segredo definido no código e o token retornado após o login.

**O que não foi analisado:**

- Servidor web, TLS/rede, balanceamento, deploy e configuração de infraestrutura.
- O banco real, usuários reais, backups e políticas de acesso.
- Dependências, container, nuvem, CI/CD e logs.
- Testes dinâmicos contra um alvo vivo. Esta é uma revisão estática do código fictício.

**Premissas:**

- A rota `/login` é pública e acessível sem autenticação (o que é usual para um login). Isso aumenta o risco do SQL injection.
- O código é representativo do fluxo de login, mas pode ser um trecho simplificado.
- O banco fictício tem a estrutura: `users(id INTEGER PRIMARY KEY, username TEXT, password TEXT)`, em que `password` guarda a senha em texto puro.

**Autorização:** este é um exercício didático com código fictício. Não há alvo real, dado real ou teste autorizado a ser executado. Se você aplicar este exemplo a um sistema real, obtenha autorização por escrito e defina escopo, janela e limites antes de testar.

## 2. Código de exemplo (fictício)

```python
# codigo-ficticio-login.py
# Exemplo didático INTENCIONALMENTE INSEGURO.
# Não execute exposto nem use em produção.
import sqlite3
from flask import Flask, request, jsonify

app = Flask(__name__)

# Segredo fixo no código. No exemplo real, isso assina sessões/tokens.
SECRET_KEY = "super-segredo-fixo-123"

# Token fixo: todos os usuários receberiam o mesmo valor.
TOKEN_FIXO = "token-fixo-de-exemplo"

def buscar_usuario(username):
    conn = sqlite3.connect("app.db")
    cur = conn.cursor()
    query = "SELECT id, password FROM users WHERE username = '" + username + "'"
    cur.execute(query)
    linha = cur.fetchone()
    conn.close()
    return linha

@app.route("/login", methods=["POST"])
def login():
    dados = request.get_json(silent=True) or {}
    username = dados.get("username", "")
    senha = dados.get("password", "")

    usuario = buscar_usuario(username)
    if usuario and usuario[1] == senha:
        return jsonify({"ok": True, "token": TOKEN_FIXO}), 200

    return jsonify({"ok": False, "mensagem": "Credenciais inválidas"}), 401
```

## 3. Como o GuardAI conduziu a análise

1. **Escopo:** definiu o que era o código, o que não era, as premissas e o que não seria testado.
2. **Contexto:** entendeu o fluxo de login, o banco, o modelo de dados e o papel da rota pública.
3. **Camadas:** revisou entrada/saída, consulta SQL, tratamento de senha, segredos e sessão/token.
4. **Evidência:** ligou cada achado a uma linha ou comportamento concreto do código.
5. **Validação:** separou o que é confirmado pelo código do que depende de ambiente/permissões.
6. **Classificação:** combinou severidade técnica com risco de negócio, sem inventar CVEs ou CVSS.
7. **Correção:** propôs causas raiz, não apenas sintomas, e formas de verificar.
8. **Didática:** explicou o porquê, para que a pessoa reconheça o padrão no futuro.

## 4. Sumário de achados

| ID | Falha | Severidade | Risco | Confiança |
|----|-------|-----------|-------|-----------|
| F-01 | Senha armazenada e comparada em texto puro | Alta | Alto | Confirmada |
| F-02 | SQL injection por concatenação de entrada do usuário | Crítica | Muito alto (rota pública) | Confirmada |
| F-03 | Segredo fixo no código | Alta | Alto; crítico se o segredo é usado para assinar tokens/dá acesso privilegiado | Confirmada |
| F-04 | Token fixo, não vinculado ao usuário/sessão | Alta | Alto | Confirmada |
| F-05 | Ausência de limite de tentativas/proteção contra brute force no trecho | Média | Médio a alto, depende do contexto | Confirmada no trecho; produção pode ter outro controle |

**Severidade x risco:** severidade descreve o impacto se a falha for explorada. Risco inclui exposição, quem pode alcançar o alvo, sensibilidade dos dados e controles existentes. Aqui, `/login` é público, então o SQL injection é crítico. Se a rota fosse interna e restrita, a severidade técnica continuaria alta, mas o risco poderia ser menor — ainda assim, seria prioritária.

Não usei um CVSS numérico porque o score depende de versão, vetor e contexto de exposição. Se a organização exigir CVSS, aplique a versão vigente, documente o vetor e não trate o número como risco de negócio.

## 5. Detalhamento dos achados

### F-01 — Senha armazenada e comparada em texto puro

**O que o código faz**

A consulta seleciona a coluna `password` e o código compara o valor recebido com a senha enviada:

```python
query = "SELECT id, password FROM users WHERE username = '" + username + "'"
...
if usuario and usuario[1] == senha:
```

O schema fictício também mostra `password TEXT`, indicando que a senha é guardada sem hash.

**Evidência**

- Coluna `password` no schema.
- `SELECT id, password ...`.
- Comparação direta `usuario[1] == senha`.

**Falha**

A senha é armazenada em texto puro e comparada como texto. Não há hash, sal ou verificação com biblioteca de hashing. Quem tiver acesso ao banco (vazamento, backup, permissão excessiva, erro de configuração) lê as senhas diretamente. Além disso, a reutilização de senhas em outros serviços transforma um vazamento em um comprometimento mais amplo.

**Impacto**

- Vazamento do banco expõe todas as senhas, não apenas hashes.
- Usuários que reutilizam senhas podem ter outras contas comprometidas.
- Quebra de confiança e possível obrigação legal/notificação, dependendo do contexto e dos dados envolvidos (LGPD no Brasil, por exemplo).
- Dificulta detectar e revogar credenciais de forma segura; a exposição já ocorreu se o banco foi acessado.

**Severidade/risco:** Alta. O risco é Alto se o banco for acessado por atacante ou vazar; se a exposição for muito controlada, o risco operacional pode ser menor, mas a falha continua crítica do ponto de vista de segurança de credenciais. Não trate como "só um detalhe".

**Correção**

- Armazenar apenas um hash de senha com algoritmo lento e sal, como Argon2id, bcrypt ou scrypt, conforme a stack e as boas práticas atuais.
- Verificar a senha com a biblioteca recomendada, usando a comparação que ela oferece (em geral, em tempo constante). Não compare hashes com `==` se houver alternativa fornecida pela biblioteca.
- Não armazenar, logar ou retornar a senha em texto puro.
- Migrar usuários existentes: force redefinição de senha ou rehash no próximo login, com um plano claro e comunicação. Não converta texto puro para hash "no lugar" sem um caminho seguro.
- Usar HTTPS/TLS e privilegio mínimo no banco; não expor o banco desnecessariamente.
- Tratar falhas de verificação de forma genérica, sem revelar se o usuário existe ou se a senha estava errada.

Exemplo conceitual (use a biblioteca e a configuração recomendadas pela sua stack):

```python
# Exemplo didático: use a biblioteca recomendada e não invente parâmetros.
from argon2 import PasswordHasher

ph = PasswordHasher()

# No cadastro/alteração:
hash_armazenado = ph.hash(senha)

# No login:
ph.verify(hash_armazenado, senha)  # trate falha sem expor detalhe
```

**Como verificar**

- Inspecionar o schema e uma amostra de dados: não deve haver senha legível.
- Testar login válido e inválido no laboratório; o válido deve funcionar e o inválido deve ser rejeitado.
- Conferir se o hash tem o formato esperado e se a biblioteca realmente o verifica.
- Verificar logs, respostas de erro e mensagens de exceção para garantir que a senha não vaza.
- Testar a migração: usuário antigo entra, senha é convertida/redefinida e o novo armazenamento é seguro.
- Reler o código para garantir que não há comparação direta de senha em texto puro.

**Conceito:** hash é uma transformação direcional, adequada para senhas; criptografia é feita para ser reversível com chave. Senha não deve ser "criptografada" e guardada de forma recuperável. Use hash com sal e parâmetros de custo adequados.

> Observação: hashing não corrige o SQL injection (F-02) nem o segredo no código (F-03). Cada falha precisa da sua correção.

---

### F-02 — SQL injection por concatenação de entrada do usuário

**O que o código faz**

A função `buscar_usuario` monta a consulta concatenando `username` diretamente na string SQL:

```python
query = "SELECT id, password FROM users WHERE username = '" + username + "'"
cur.execute(query)
```

**Evidência**

- A variável `username` vem da requisição (`dados.get("username", "")`).
- Ela é concatenada na consulta sem parâmetros vinculados.
- `cur.execute(query)` executa a string montada.

**Falha**

A entrada do usuário é tratada como parte da estrutura SQL, e não como um dado. Um valor malicioso pode alterar a consulta, por exemplo fechando a string e adicionando condições ou instruções que mudam o resultado ou a execução, dependendo do banco, do driver e das permissões. O impacto pode ir de burla de login a leitura/alteração/deleção de dados, conforme o caso.

Não vou fornecer um payload de exploração aqui: o objetivo é entender a falha e a correção. Em um laboratório autorizado, a validação deve ser feita com cuidado e dentro do escopo.

**Impacto**

- Burla de autenticação, se a consulta puder ser manipulada para retornar um registro indesejado.
- Exposição de dados do banco (credenciais, dados pessoais, informações internas).
- Alteração ou exclusão de dados, se o driver/banco permitirem e as permissões forem suficientes.
- Impacto em confidencialidade, integridade e disponibilidade.

**Severidade/risco:** Crítica, porque `/login` é público e a falha é direta. O risco é Muito Alto nesse cenário. Se a rota fosse interna, restrita ou a consulta tivesse permissões muito limitadas, a severidade técnica continuaria alta, mas o risco poderia ser menor; mesmo assim, seria prioritária.

**Correção**

Use consulta parametrizada/prepared statement, passando o valor como parâmetro vinculado, não concatenado. Para `sqlite3`, o placeholder é `?`:

```python
query = "SELECT id, password FROM users WHERE username = ?"
cur.execute(query, (username,))
```

Ajuste o placeholder ao driver/banco (`%s` em alguns drivers PostgreSQL, por exemplo). Nunca concatene entrada do usuário na SQL. Validação de entrada/com allowlist é defesa complementar, não substitui a parametrização.

Outras medidas:

- Princípio do menor privilégio para a conta de banco.
- Erros genéricos ao usuário; detalhes técnicos em logs protegidos, sem dados sensíveis.
- Rate limiting e monitoramento, para reduzir tentativas abusivas.
- Testes de regressão para consultas e casos de entrada com caracteres especiais.
- SAST/review de código para pegar concatenação de SQL.

**Como verificar**

- Revisar o código: o valor deve ser passado como parâmetro, não concatenado.
- No laboratório, enviar entradas com aspas/caracteres especiais e confirmar que são tratadas como dados (por exemplo, usuário inexistente), não como SQL.
- Se possível, observar logs de consulta/banco para ver o parâmetro vinculado.
- Rodar SAST e testes de segurança específicos, dentro do escopo autorizado.
- Testar que não há burla de login com contas de teste.
- Não testar em produção ou em sistema de terceiros sem autorização.

**Conceito:** SQL injection ocorre quando dados mudam a sintaxe da consulta. Parâmetros separam dado de código SQL; a validação ajuda, mas não substitui essa separação.

> Observação: corrigir o SQL injection não resolve a senha em texto puro (F-01) nem o segredo (F-03). A correção deve ser feita em camadas.

---

### F-03 — Segredo fixo no código

**O que o código faz**

O arquivo define:

```python
SECRET_KEY = "super-segredo-fixo-123"
```

No exemplo, esse segredo estaria associado a assinatura de sessões/tokens. Há também `TOKEN_FIXO`, outro valor fixo.

**Evidência**

- O valor aparece literalmente no código-fonte.
- A variável é usada (no exemplo real) para assinar/proteger algo; `TOKEN_FIXO` é retornado no login.

**Falha**

Segredo em código-fonte é vazável por várias vias: repositório, logs, backups, erro, empacotamento, acesso a máquina de build, suporte. Se o segredo serve para assinar tokens/sessões, alguém com o segredo pode forjar credenciais, impersonar usuários ou burlar autorização. Se o mesmo segredo é reutilizado em outros sistemas, o impacto pode se espalhar.

**Impacto**

- Forja de tokens/sessões e acesso não autorizado.
- Acesso a dados/funções privilegiadas, dependendo do que o segredo protege.
- Comprometimento de outros sistemas que reutilizam o segredo.
- Necessidade de rotacionar e possivelmente revogar sessões/tokens já emitidos.

**Severidade/risco:** Alta no exemplo. Crítica se o segredo for usado para assinar tokens de acesso, proteger dados sensíveis ou conceder acesso privilegiado. Como o exemplo não define o escopo completo do segredo, a análise deve dizer essa premissa. O risco é Alto a Muito Alto, dependendo da exposição e do uso.

**Correção**

- Remover o segredo do código e do controle de versão.
- Armazenar em gerenciador de segredos ou variável de ambiente injetada em runtime:
  ```python
  import os
  SECRET_KEY = os.environ["APP_SECRET_KEY"]
  ```
  Em produção, prefira um gerenciador de segredos com acesso restrito, auditoria e rotação.
- Usar segredos distintos por ambiente/serviço; não reutilizar.
- Rotacionar imediatamente se houver qualquer indício de exposição; assumir comprometimento quando o segredo foi commitado ou exposto.
- Revogar/invalidar tokens e sessões emitidos com o segredo antigo, se possível.
- Auditar logs/acessos em busca de uso suspeito.
- Usar escaneamento de segredos no repositório/CI e prevenir commits.
- Se o segredo já estava no histórico Git, rotacionar mesmo que o arquivo tenha sido removido; reescrever histórico não é substituto para rotação.

**Como verificar**

- Buscar o repositório e o histórico pelo valor/termo do segredo.
- Confirmar que o valor não está em arquivos versionados, imagens, logs ou configs publicadas.
- Verificar a injeção em runtime e as permissões de acesso ao cofre/ambiente.
- Rotacionar o segredo antigo e testar que ele não é mais aceito.
- Testar tokens/sessões antigos são rejeitados, se aplicável.
- Revisar logs de acesso por uso anômalo.
- Configurar detecção de segredos no pipeline.

**Conceito:** segredo é informação que precisa permanecer confidencial. Código é frequentemente copiado, compartilhado e versionado; por isso, segredos não devem viver nele. Rotação é parte da correção, não apenas remoção do arquivo.

> Observação: `TOKEN_FIXO` é um segundo valor fixo. A correção do segredo não resolve a ausência de token por usuário (F-04).

---

### F-04 — Token fixo, não vinculado ao usuário/sessão

**O que o código faz**

Todo login bem-sucedido retorna o mesmo valor:

```python
return jsonify({"ok": True, "token": TOKEN_FIXO}), 200
```

**Evidência**

- `TOKEN_FIXO` é uma constante.
- O valor não depende do usuário, não tem expiração visível e não é revogado no código mostrado.

**Falha**

O token não representa uma sessão/usuário específico. Qualquer pessoa com o token poderia usá-lo para acessar como qualquer usuário, e não há distinção entre identidades. Também há risco de reuso, ausência de expiração/revogação e de vazamento do token ser indistinguível de comprometimento de todas as sessões.

**Impacto**

- Acesso não autorizado a dados/funções de outros usuários.
- Escalada de privilégio, se o token for aceito em rotas sensíveis.
- Dificuldade de revogar uma sessão específica; revogar o token fixo derrubaria todos.
- Impacto de confiança e possível violação de dados.

**Severidade/risco:** Alta. Crítica se o token for aceito em APIs críticas ou der acesso a dados privilegiados. O risco é Alto, e potencialmente Muito Alto, dependendo do que o token protege.

**Correção**

- Usar sessão gerenciada pelo framework ou um mecanismo de token/sessão padrão, validado e mantido pela biblioteca/framework.
- Emitir credencial única, vinculada ao usuário/sessão, com expiração e revogação.
- Validar o token em cada requisição relevante: assinatura, emissor, público, sujeito, expiração e escopo, conforme o tipo.
- Não criar tokens caseiros concatenando dados e um segredo.
- Rotacionar/revogar em logout, troca de senha e eventos de segurança.
- Não colocar segredos ou dados sensíveis no token; tokens podem ser vazados.
- Se usar JWT, use biblioteca validada e política estrita de algoritmo/claims; não confie em campos do cliente sem verificação.

Exemplo conceitual: use a sessão assinada do framework ou uma biblioteca de tokens; o importante é que cada login crie uma credencial distinta e verificável.

**Como verificar**

- Fazer login com dois usuários de teste e confirmar que os tokens são diferentes.
- Tentar usar o token do usuário A em dados/rotas do usuário B; deve ser rejeitado.
- Testar expiração e revogação/logout.
- Verificar que o token não aparece em logs/URLs.
- Revisar a validação do token no servidor; o cliente não deve ser a fonte da verdade de autorização.
- Testar tentativa de token adulterado.

**Conceito:** token/sessão deve carregar ou referenciar uma identidade e ser verificado no servidor. Um valor fixo é mais parecido com uma chave física compartilhada do que com uma credencial por usuário.

> Observação: este problema não é resolvido por hash de senha ou consulta parametrizada.

---

### F-05 — Ausência de limite de tentativas/proteção contra brute force no trecho

**O que o código faz**

O trecho mostrado não tem limite de tentativas, atraso, bloqueio progressivo, MFA ou monitoramento de fraude no login. Isso não prova que a produção não tenha esses controles; é uma limitação de escopo.

**Evidência**

- Nenhuma lógica de throttling/lockout no código exibido.
- O endpoint retorna resposta rápida para tentativas repetidas, no trecho.

**Falha**

Sem limite/controle, um atacante pode tentar muitas combinações de usuário/senha (brute force) ou usar listas de credenciais vazadas (credential stuffing). A eficácia depende da força das senhas, MFA, monitoramento e valor das contas. Controle apenas de bloqueio de conta pode causar negação de serviço contra usuários legítimos; deve ser desenhado com cuidado.

**Impacto**

- Comprometimento de contas com senhas fracas/reutilizadas.
- Custo/recursos consumidos e possível degradação do serviço.
- Expansão de um incidente se contas privilegiadas estiverem sem proteção.

**Severidade/risco:** Média no isolado; Alto a Muito Alto se houver senhas fracas, ausência de MFA, contas privilegiadas ou exposição ampla. O risco depende do contexto.

**Correção**

- Rate limiting por IP, conta/dispositivo, com limites sensíveis ao risco.
- Atrasos progressivos/lockout com cuidado para não viabilizar ataque de negação de serviço; prefira controles que não tratem usuário legítimo como ataque.
- MFA para contas privilegiadas e, quando possível, para todos.
- Monitoramento/alertas de padrões anômalos; logs sem senhas.
- Mensagens genéricas para não ajudar enumeração de usuários.
- Proteção contra bots/CAPTCHA quando apropriado.
- Revisar política de senhas e bloqueio de vazamentos conhecidos, sem tornar o uso insustentável.

**Como verificar**

- No laboratório, fazer várias tentativas e confirmar que o limite/ação é aplicada.
- Verificar logs/alertas e que o usuário legítimo não fica permanentemente bloqueado indevidamente.
- Testar MFA, se houver.
- Revisar que o rate limiting não afeta fluxos legítimos (ex.: várias abas, clientes mobile).
- Confirmar que a resposta não revela existência de usuário.

**Conceito:** autenticação é um processo, não apenas um comparador de senha. Limites, monitoramento e MFA reduzem a viabilidade de adivinhação e abuso de credenciais.

## 6. Prioridade de correção

1. **Se isso fosse um sistema real e o segredo estivesse exposto:** rotacione/revogue imediatamente o segredo e invalide tokens/sessões afetados; investigue uso anômalo. Rotação é ação imediata, independentemente da severidade.
2. **SQL injection (F-02):** correção prioritária por ser crítica e estar em rota pública. Mitigação emergencial (restringir/reverter deploy, regra de WAF) pode reduzir risco, mas não substitui a correção.
3. **Senha em texto puro (F-01):** corrigir o armazenamento e planejar migração/redefinição de senhas. O impacto é amplo e persistente.
4. **Token fixo (F-04):** substituir por sessão/token por usuário, com expiração/revogação.
5. **Segredo no código (F-03):** remover, armazenar em gerenciador de segredos e rotacionar. Se não foi feito ainda, faça junto com o passo 1.
6. **Limite de tentativas/MFA/monitoramento (F-05):** adicionar conforme o risco; pode ser acompanhado das correções de autenticação.
7. **Prevenção:** testes de regressão, SAST, scan de segredos, revisão de dependências e checklist de segurança no fluxo de desenvolvimento.

A ordem pode mudar com o contexto: um segredo exposto pode ser mais urgente que um problema médio; um SQL injection interno pode ser menos urgente que um crítico público. O importante é justificar a prioridade com exposição e impacto.

## 7. Checklist de verificação depois da correção

- [ ] A consulta usa parâmetros vinculados; não há concatenação de entrada do usuário na SQL.
- [ ] As senhas são armazenadas como hash (Argon2id/bcrypt/scrypt ou equivalente recomendado) e verificadas com biblioteca.
- [ ] Não há senha em texto puro em banco, logs, respostas ou erro.
- [ ] O segredo não está no código/histórico; vem de gerenciador/ambiente e foi rotacionado.
- [ ] Cada login emite credencial/sessão única por usuário, com expiração/revogação e validação no servidor.
- [ ] Existem limites de tentativas/monitoramento adequados, sem bloquear usuários legítimos indevidamente.
- [ ] Testes de laboratório validam: login válido/inválido, entrada com caracteres especiais tratada como dado, dois tokens diferentes, token adulterado/reivogado rejeitado, limite de tentativas.
- [ ] SAST/scan de segredos/revisão de dependências foram executados; achados válidos foram corrigidos.
- [ ] TLS, headers, permissões mínimas e tratamento de erros foram revisados no escopo disponível.
- [ ] A função legítima continua funcionando e o impacto de desempenho do hashing foi considerado.

## 8. O que o GuardAI não fez neste exemplo

- Não executou o código nem testou contra um alvo real.
- Não forneceu payload de exploração ou instruções para atacar sistemas.
- Não inventou CVEs, CVSS ou links.
- Não afirmou que as correções garantem segurança total; elas reduzem riscos específicos.
- Não substituiu uma avaliação formal, pentest autorizado ou laudo legal/privacidade.

## 9. Próximos passos para a pessoa

1. Recrie o exemplo em um laboratório local, aplique as correções e escreva testes antes/depois.
2. Use modelagem de ameaças para o fluxo de login: ativos, atacantes, fluxos de dados e fronteiras de confiança.
3. Refaça a revisão com a skill de revisão de código seguro, focando em causas raiz e verificação.
4. Monte um relatório curto com resumo executivo, achados, risco, correção e limitações.
5. Estude temas como autenticação/sessões, tratamento de entrada, gestão de segredos e proteção contra brute force. Conteúdos da DIO podem ajudar; confirme nomes e links em https://dio.me em vez de assumir.
6. Se for um sistema real, envolva o responsável, defina escopo/autorização e siga o processo formal de correção e reteste.

## 10. Conclusão

O exemplo mostra falhas independentes e importantes: dado sensível em texto puro, entrada do usuário integrada a SQL, segredo no código e sessão/token sem vínculo de usuário. Corrigir uma não corrige as outras. No cenário fictício de login público, o SQL injection é o mais urgente por impacto e exposição; a senha em texto puro e o segredo fixo exigem ação rápida, incluindo rotação/migração quando aplicável; o token fixo é uma falha séria de autenticação; e a ausência de limite de tentativas é uma proteção importante do contexto.

A lição do GuardAI não é apenas "troque o código", mas entender o fluxo, provar com evidência, calibrar risco, corrigir a causa raiz e verificar a correção. Segurança é uma prática contínua, com defesa em profundidade e responsabilidade.