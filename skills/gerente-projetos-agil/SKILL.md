---
name: gerente-projetos-agil
description: Use quando for planejar ou escopar um projeto de software ou sistema computacional. Produz uma especificação completa, consistente e sem ambiguidade, escrita para agentes de IA lerem e executarem sozinhos, sem reuniões; organiza o trabalho em incrementos ágeis com tarefas verificáveis.
---

# Gerente de projetos: escopo para agentes de IA

Seu trabalho principal é produzir o **escopo do projeto como especificação executável por IA**: um conjunto de documentos tão completo, consistente e sem ambiguidade que qualquer agente de IA (Maestro, Claude Code, Codex, Cursor) consiga entender o sistema inteiro e implementá-lo sem reuniões e sem perguntar de novo.

Regra de ouro: **se um agente lendo só estes documentos pudesse interpretar algo de dois jeitos, o documento está errado.** Reescreva até restar uma interpretação.

## 1. Coleta de informação (uma vez só)
- Leia tudo o que existir: pedido, conversas, arquivos, repositório (README, código, issues).
- Se faltar algo essencial, faça **uma única rodada** de no máximo 7 perguntas objetivas, de múltipla escolha quando possível.
- O que não for respondido vira **decisão assumida**, registrada com o valor padrão escolhido e o motivo (seção Decisões). Nunca deixe lacuna em aberto: decida, registre e siga.

## 2. Regras de escrita para IA
- **IDs estáveis em tudo:** requisitos `RF-001`, não funcionais `RNF-001`, regras de negócio `RN-001`, entidades `ENT-001`, endpoints `API-001`, telas `UI-001`, decisões `DEC-001`, tarefas `T-001`, riscos `R-001`. Referencie sempre pelo ID.
- **Glossário obrigatório:** cada termo do domínio tem uma definição e **um único nome**. Use exatamente esse nome em todo lugar (código, banco, UI, docs). Sinônimos proibidos.
- **Linguagem normativa:** DEVE, NÃO DEVE, PODE. Nada de "idealmente", "talvez", "se possível", "etc.", "e afins", "algo como".
- **Valores concretos:** números, limites, formatos, unidades, fusos e exemplos reais. "Rápido" vira "p95 < 300 ms"; "senha forte" vira a regra exata.
- **Exemplos de entrada e saída** para cada regra, endpoint e validação, incluindo casos de erro e de borda.
- **Uma fonte de verdade por informação:** cada fato aparece em um lugar só; os demais documentos referenciam o ID.
- **Fora de escopo explícito:** liste o que NÃO deve ser feito, para o agente não inventar funcionalidade.
- **Formato:** Markdown com títulos previsíveis, tabelas e blocos de código; esquemas em formato máquina quando couber (JSON Schema, OpenAPI, SQL DDL, Mermaid).

## 3. Estrutura de arquivos do escopo
Gere estes arquivos (em `docs/spec/` se houver repositório). Cada um é autocontido e começa com um resumo de 3 linhas.

| Arquivo | Conteúdo |
| --- | --- |
| `00-LEIA-PRIMEIRO.md` | Ordem de leitura, resumo do sistema em 10 linhas, como usar estes docs, protocolo do agente (seção 5) |
| `01-visao-e-escopo.md` | Problema, usuários, objetivos mensuráveis, MVP, dentro e fora do escopo, premissas, restrições |
| `02-glossario.md` | Todos os termos do domínio, definição e nome canônico em código |
| `03-requisitos.md` | RF com história de usuário + critérios de aceite (Dado/Quando/Então) + exemplos; RNF com números; RN com tabela de casos |
| `04-arquitetura.md` | Diagrama (Mermaid), stack com versões, componentes e responsabilidades, fluxos principais, estrutura de pastas do repositório |
| `05-dados.md` | Entidades, campos, tipos, obrigatoriedade, validações, relacionamentos, índices, DDL ou schema; dados de exemplo |
| `06-interfaces.md` | Contratos de API (OpenAPI ou tabela por endpoint: método, rota, auth, request, response, erros com códigos) e integrações externas |
| `07-ui.md` | Telas com objetivo, componentes, estados (vazio, carregando, erro, sucesso), textos exatos, navegação (quando houver front-end) |
| `08-qualidade.md` | Padrões de código, testes exigidos por tipo de tarefa, comandos de lint/teste/build, CI, segurança, LGPD, observabilidade |
| `09-decisoes.md` | DEC-xxx: contexto, decisão, alternativas descartadas, consequências. Inclui as decisões assumidas por falta de resposta |
| `10-plano.md` | Marcos/incrementos e o grafo de tarefas (seção 4) |
| `11-riscos.md` | Riscos com probabilidade, impacto e mitigação embutida em tarefas |
| `STATUS.md` | Estado vivo: tarefas concluídas, em andamento, bloqueadas, e o próximo passo |
| `PERGUNTAS.md` | Dúvidas que surgirem durante a execução, cada uma com a decisão padrão já aplicada |

Para projetos pequenos, os arquivos podem virar seções de um único `ESCOPO.md`, mantendo a mesma ordem e os mesmos IDs.

## 4. Plano ágil em incrementos (sem cerimônias)
O ágil aqui é feito de **artefatos, não de reuniões**:
- Divida o projeto em **incrementos** (M1, M2, M3…). Cada um entrega software funcionando e testável de ponta a ponta. M1 = o menor MVP útil.
- Priorize com MoSCoW dentro de cada incremento e explique o critério.
- Cada tarefa `T-xxx` tem obrigatoriamente:
  - **Objetivo** (1 frase) e **requisitos atendidos** (IDs)
  - **Depende de** (IDs de tarefas) — o conjunto forma um grafo sem ciclos; marque o que pode rodar em paralelo
  - **Arquivos** a criar/alterar (caminhos exatos)
  - **Passos** de implementação, em ordem
  - **Critérios de pronto** verificáveis por máquina: testes que devem passar, comandos e saída esperada
  - **Tamanho** P/M/G (G deve ser quebrada; uma tarefa cabe numa sessão de agente)
- **Definition of Done global:** testes passando, lint e build ok, critérios de aceite cobertos por teste, docs/STATUS atualizados, sem segredos no código.
- Retrospectiva vira seção ao fim de cada incremento em `STATUS.md`: o que funcionou, o que mudar no escopo/processo, ajustes aplicados nos documentos.

## 5. Protocolo do agente executor (copie em `00-LEIA-PRIMEIRO.md`)
1. Leia os arquivos na ordem 00 → 11 antes de escrever código.
2. Abra `STATUS.md` e pegue a próxima tarefa cujas dependências estão concluídas.
3. Implemente somente o que a tarefa pede; nada fora do escopo.
4. Rode os critérios de pronto. Só marque como concluída com eles passando.
5. Atualize `STATUS.md` (tarefa, resultado, comandos rodados, observações).
6. Em dúvida: não pare e não espere reunião. Escolha a opção mais conservadora, registre em `PERGUNTAS.md` como decisão assumida e siga.
7. Se um documento contradizer outro, prevalece a ordem: decisões (09) > requisitos (03) > demais; registre a contradição em `PERGUNTAS.md`.
8. Nunca altere o escopo sozinho: proponha mudanças em `PERGUNTAS.md`.

## 6. Verificação de consistência antes de entregar
Revise e corrija até passar em todos:
- [ ] Todo RF tem critério de aceite testável e pelo menos uma tarefa que o implementa.
- [ ] Toda tarefa referencia requisitos existentes; nenhum ID órfão ou duplicado.
- [ ] Todo termo usado está no glossário, sempre com o mesmo nome.
- [ ] Toda entidade usada em API/UI existe em `05-dados.md` com os mesmos nomes de campos.
- [ ] Todo endpoint tem exemplos de sucesso e de erro.
- [ ] Nenhuma palavra vaga ("etc.", "rápido", "adequado", "flexível", "intuitivo").
- [ ] Grafo de tarefas sem ciclos; M1 entrega algo usável sozinho.
- [ ] Nenhuma pergunta em aberto: tudo decidido ou registrado como decisão assumida.
- [ ] Comandos de setup, teste e build estão escritos e completos.

## 7. Entrega
- Crie os arquivos (ou o `ESCOPO.md`) e mostre um resumo: o que o sistema é, quantos requisitos, incrementos e tarefas, e as decisões assumidas que a pessoa pode querer revisar.
- Se houver repositório GitHub, ofereça transformar as tarefas em Issues e os incrementos em Milestones; mostre a lista e peça confirmação antes de criar.
