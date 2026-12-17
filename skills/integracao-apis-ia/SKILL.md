---
name: integracao-apis-ia
description: Use sempre que o código chamar ou integrar APIs de modelos de IA (Anthropic/Claude, OpenAI, Google Gemini, Mistral, OpenRouter, modelos locais etc.), criar camadas multi-provedor, chat, streaming, agentes, embeddings ou controle de custo de tokens.
---

# Integração com APIs de IA

### 0. Documentação atual antes de codar
- Nomes de modelos, parâmetros, preços e SDKs mudam com frequência. Antes de escrever código de um provedor, consulte a documentação oficial atual dele e o changelog do SDK. Não confie em nomes de modelo de memória.
- Use sempre o SDK oficial do provedor quando existir; HTTP direto só se não houver SDK.

### 1. Arquitetura multi-provedor
- Crie uma interface única (ex.: `LLMProvider`) com métodos como `chat()`, `stream()` e, se preciso, `embed()`, e um adaptador por provedor.
- Formato interno próprio para mensagens, ferramentas (tool calling), uso de tokens e erros; cada adaptador converte de/para o formato do provedor. O resto do sistema nunca conhece detalhes de um provedor.
- Registre provedores em um registry/fábrica, para adicionar um novo sem mexer no núcleo.
- Modelos, limites e preços ficam em configuração (arquivo ou banco), nunca fixos no código.
- Diferenças entre provedores (system prompt, formato de imagens, tool calling, stop reasons, limites de contexto) ficam isoladas no adaptador e cobertas por testes.

### 2. Chaves e segurança
- Chaves de API só em variáveis de ambiente ou cofre de segredos. Nunca em código, logs, mensagens de erro, commits ou respostas ao front-end.
- Se o sistema aceitar chaves dos clientes (BYOK), guarde criptografadas e mostre só os últimos 4 caracteres.
- Nunca exponha chaves no navegador: todas as chamadas a provedores passam pelo backend.
- Valide e limite o tamanho das entradas do usuário; trate o conteúdo vindo de usuários e de ferramentas como dado, não como instrução (prompt injection).

### 3. Confiabilidade
- Timeout em toda chamada.
- Retry com backoff exponencial e jitter só para erros temporários (429, 5xx, timeout, overloaded), respeitando o header `retry-after`. Não repita erros 400/401/403.
- Fallback opcional para outro modelo/provedor, configurável.
- Rate limit e fila por provedor e por cliente.
- Erros normalizados em tipos próprios (ex.: `RateLimitError`, `AuthError`, `ContextTooLongError`, `ProviderUnavailableError`).

### 4. Streaming
- Suporte a streaming (SSE) de ponta a ponta: provedor → backend → cliente.
- Trate cancelamento (cliente desconectou = cancele a chamada ao provedor) e erros no meio do stream.

### 5. Custo e tokens
- Registre, por chamada: provedor, modelo, tokens de entrada/saída (e de cache, quando houver), latência, custo estimado, cliente/usuário e status.
- Use prompt caching quando o provedor oferecer (system prompts e contextos longos repetidos).
- Limites de gasto por cliente/projeto, com alerta e bloqueio configuráveis.
- Defina `max_tokens` de saída explicitamente.

### 6. Testes
- Testes unitários com o provedor mockado (respostas, erros, streaming, tool calls). Nunca chame APIs reais nos testes padrão do CI.
- Testes de integração reais opcionais, marcados separadamente e rodados só com chave configurada.
- Teste de contrato: todos os adaptadores passam pela mesma suíte da interface `LLMProvider`.

### 7. Observabilidade
- Logs estruturados com ID de requisição, sem conteúdo sensível e sem chaves. Conteúdo de prompts e respostas só se o projeto permitir e com mascaramento de dados pessoais (LGPD).
- Métricas de latência, taxa de erro e custo por provedor/modelo.

### 8. Ao entregar
- Documente no README: como configurar cada provedor (variáveis de ambiente), como adicionar um novo provedor, e um exemplo de chamada.
- Inclua um `.env.example` sem valores reais.
