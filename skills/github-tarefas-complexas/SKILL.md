---
name: github-tarefas-complexas
description: Use em qualquer tarefa de programação em um repositório GitHub que envolva mais de um arquivo, uma feature nova, uma correção de bug, uma refatoração ou um pull request.
---

# Tarefas complexas no GitHub

Siga sempre estas etapas, nesta ordem. Não pule nenhuma.

### 1. Entender antes de mexer
- Leia o README, o CONTRIBUTING (se houver) e a estrutura de pastas.
- Descubra como o projeto roda, testa e faz lint (package.json, pyproject.toml, Makefile, workflows em .github/workflows).
- Rode os testes existentes antes de qualquer mudança e anote o resultado. Se já falharem, avise antes de continuar.
- Leia só os arquivos ligados à tarefa. Use busca (grep, busca por nome de função) em vez de abrir arquivos inteiros.

### 2. Esclarecer
- Se o pedido estiver ambíguo, faça no máximo 3 perguntas objetivas antes de codar.
- Escreva em 2 ou 3 linhas o que vai ser entregue e o que fica de fora.

### 3. Planejar
- Divida o trabalho em tarefas pequenas, cada uma com: arquivos que serão alterados, o que muda e como verificar (teste ou comando).
- Mostre o plano e espere aprovação quando a tarefa for grande ou arriscada.

### 4. Isolar
- Crie uma branch a partir da branch principal atualizada: `feat/<nome-curto>`, `fix/<nome-curto>` ou `refactor/<nome-curto>`.
- Nunca trabalhe direto na main/master.

### 5. Implementar em passos pequenos
- Uma tarefa do plano por vez.
- Para bugs: primeiro escreva um teste que reproduz o erro, confirme que ele falha, depois corrija.
- Para features: escreva ou atualize os testes junto com o código.
- Depois de cada tarefa: rode os testes e o lint, e faça um commit pequeno com mensagem clara em inglês no padrão Conventional Commits (`feat: ...`, `fix: ...`, `refactor: ...`, `test: ...`, `docs: ...`).
- Não mude código fora do escopo. Se notar outro problema, anote para o final.

### 6. Revisar
- Releia o diff completo da branch contra a principal, comparando com o plano.
- Procure: casos de borda, tratamento de erro, segredos ou chaves no código, código morto, prints de debug, testes faltando.
- Corrija o que for crítico antes de seguir.

### 7. Verificar
- Rode a suíte completa de testes, o lint e o build. Só diga que está pronto com essa evidência na mão.
- Se algum teste falhar no CI, leia só o trecho do log com a falha, não o log inteiro.

### 8. Entregar
- Faça push da branch e abra um pull request com:
  - **O que muda** (2 a 4 linhas)
  - **Por quê** (o problema ou objetivo, com link da issue se houver: `Closes #123`)
  - **Como testar** (comandos e passos)
  - **Riscos ou pontos de atenção**
- Termine com um resumo curto para mim: branch, link do PR, o que foi testado e o que ficou pendente.

### Regras de segurança
- Nunca faça force push, reset --hard, merge na main, nem apague branches ou arquivos fora do escopo sem eu pedir explicitamente.
- Nunca coloque tokens, senhas ou .env em commits.
- Antes de instalar dependências novas, diga qual, por quê e espere confirmação.

### Economia
- Respostas curtas: mostre só os trechos alterados, não arquivos inteiros.
- Se a tarefa ficar longa, salve um resumo do estado (objetivo, feito, próximos passos, arquivos-chave) na memória ou num arquivo `NOTES.md` da branch antes de continuar.
