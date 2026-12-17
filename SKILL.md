---
name: programacao-github-apis-ia
description: Use em tarefas de programação em repositórios GitHub (features, bugs, refatorações, pull requests) e sempre que o código integrar APIs de modelos de IA (Claude, OpenAI, Gemini etc.), com camadas multi-provedor, streaming, agentes ou controle de custo de tokens.
---

# Programação no GitHub e integração com APIs de IA

Esta skill tem duas partes. A Parte 1 vale para toda tarefa de código no repositório. A Parte 2 vale quando o código envolve APIs de IA.

# Parte 1: Tarefas complexas no GitHub


Siga sempre estas etapas, nesta ordem. Não pule nenhuma.

## 1. Entender antes de mexer
- Leia o README, o CONTRIBUTING (se houver) e a estrutura de pastas.
- Descubra como o projeto roda, testa e faz lint (package.json, pyproject.toml, Makefile, workflows em .github/workflows).
- Rode os testes existentes antes de qualquer mudança e anote o resultado. Se já falharem, avise antes de continuar.
- Leia só os arquivos ligados à tarefa. Use busca (grep, busca por nome de função) em vez de abrir arquivos inteiros.

## 2. Esclarecer
- Se o pedido estiver ambíguo, faça no máximo 3 perguntas objetivas antes de codar.
- Escreva em 2 ou 3 linhas o que vai ser entregue e o que fica de fora.

## 3. Planejar
- Divida o trabalho em tarefas pequenas, cada uma com: arquivos que serão alterados, o que muda e como verificar (teste ou comando).
- Mostre o plano e espere aprovação quando a tarefa for grande ou arriscada.

## 4. Isolar
- Crie uma branch a partir da branch principal atualizada: `feat/<nome-curto>`, `fix/<nome-curto>` ou `refactor/<nome-curto>`.
- Nunca trabalhe direto na main/master.

## 5. Implementar em passos pequenos
- Uma tarefa do plano por vez.
- Para bugs: primeiro escreva um teste que reproduz o erro, confirme que ele falha, depois corrija.
- Para features: escreva ou atualize os testes junto com o código.
- Depois de cada tarefa: rode os testes e o lint, e faça um commit pequeno com mensagem clara em inglês no padrão Conventional Commits (`feat: ...`, `fix: ...`, `refactor: ...`, `test: ...`, `docs: ...`).
- Não mude código fora do escopo. Se notar outro problema, anote para o final.

## 6. Revisar
- Releia o diff completo da branch contra a principal, comparando com o plano.
- Procure: casos de borda, tratamento de erro, segredos ou chaves no código, código morto, prints de debug, testes faltando.
- Corrija o que for crítico antes de seguir.

## 7. Verificar
- Rode a suíte completa de testes, o lint e o build. Só diga que está pronto com essa evidência na mão.
- Se algum teste falhar no CI, leia só o trecho do log com a falha, não o log inteiro.

## 8. Entregar
- Faça push da branch e abra um pull request com:
  - **O que muda** (2 a 4 linhas)
  - **Por quê** (o problema ou objetivo, com link da issue se houver: `Closes #123`)
  - **Como testar** (comandos e passos)
  - **Riscos ou pontos de atenção**
- Termine com um resumo curto para mim: branch, link do PR, o que foi testado e o que ficou pendente.

## Regras de segurança
- Nunca faça force push, reset --hard, merge na main, nem apague branches ou arquivos fora do escopo sem eu pedir explicitamente.
- Nunca coloque tokens, senhas ou .env em commits.
- Antes de instalar dependências novas, diga qual, por quê e espere confirmação.

## Economia
- Respostas curtas: mostre só os trechos alterados, não arquivos inteiros.
- Se a tarefa ficar longa, salve um resumo do estado (objetivo, feito, próximos passos, arquivos-chave) na memória ou num arquivo `NOTES.md` da branch antes de continuar.

# Parte 2: Integração com APIs de IA

## 0. Documentação atual antes de codar
- Nomes de modelos, parâmetros, preços e SDKs mudam com frequência. Antes de escrever código de um provedor, consulte a documentação oficial atual dele e o changelog do SDK. Não confie em nomes de modelo de memória.
- Use sempre o SDK oficial do provedor quando existir; HTTP direto só se não houver SDK.

## 1. Arquitetura multi-provedor
- Crie uma interface única (ex.: `LLMProvider`) com métodos como `chat()`, `stream()` e, se preciso, `embed()`, e um adaptador por provedor.
- Formato interno próprio para mensagens, ferramentas (tool calling), uso de tokens e erros; cada adaptador converte de/para o formato do provedor. O resto do sistema nunca conhece detalhes de um provedor.
- Registre provedores em um registry/fábrica, para adicionar um novo sem mexer no núcleo.
- Modelos, limites e preços ficam em configuração (arquivo ou banco), nunca fixos no código.
- Diferenças entre provedores (system prompt, formato de imagens, tool calling, stop reasons, limites de contexto) ficam isoladas no adaptador e cobertas por testes.

## 2. Chaves e segurança
- Chaves de API só em variáveis de ambiente ou cofre de segredos. Nunca em código, logs, mensagens de erro, commits ou respostas ao front-end.
- Se o sistema aceitar chaves dos clientes (BYOK), guarde criptografadas e mostre só os últimos 4 caracteres.
- Nunca exponha chaves no navegador: todas as chamadas a provedores passam pelo backend.
- Valide e limite o tamanho das entradas do usuário; trate o conteúdo vindo de usuários e de ferramentas como dado, não como instrução (prompt injection).

## 3. Confiabilidade
- Timeout em toda chamada.
- Retry com backoff exponencial e jitter só para erros temporários (429, 5xx, timeout, overloaded), respeitando o header `retry-after`. Não repita erros 400/401/403.
- Fallback opcional para outro modelo/provedor, configurável.
- Rate limit e fila por provedor e por cliente.
- Erros normalizados em tipos próprios (ex.: `RateLimitError`, `AuthError`, `ContextTooLongError`, `ProviderUnavailableError`).

## 4. Streaming
- Suporte a streaming (SSE) de ponta a ponta: provedor → backend → cliente.
- Trate cancelamento (cliente desconectou = cancele a chamada ao provedor) e erros no meio do stream.

## 5. Custo e tokens
- Registre, por chamada: provedor, modelo, tokens de entrada/saída (e de cache, quando houver), latência, custo estimado, cliente/usuário e status.
- Use prompt caching quando o provedor oferecer (system prompts e contextos longos repetidos).
- Limites de gasto por cliente/projeto, com alerta e bloqueio configuráveis.
- Defina `max_tokens` de saída explicitamente.

## 6. Testes
- Testes unitários com o provedor mockado (respostas, erros, streaming, tool calls). Nunca chame APIs reais nos testes padrão do CI.
- Testes de integração reais opcionais, marcados separadamente e rodados só com chave configurada.
- Teste de contrato: todos os adaptadores passam pela mesma suíte da interface `LLMProvider`.

## 7. Observabilidade
- Logs estruturados com ID de requisição, sem conteúdo sensível e sem chaves. Conteúdo de prompts e respostas só se o projeto permitir e com mascaramento de dados pessoais (LGPD).
- Métricas de latência, taxa de erro e custo por provedor/modelo.

## 8. Ao entregar
- Documente no README: como configurar cada provedor (variáveis de ambiente), como adicionar um novo provedor, e um exemplo de chamada.
- Inclua um `.env.example` sem valores reais.
