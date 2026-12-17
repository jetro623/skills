---
name: frontend-design-autoral
description: Use ao criar ou redesenhar qualquer interface web (landing page, site, app, dashboard, componente, tela) para entregar um front-end com identidade própria, nível de estúdio de design, que não pareça gerado por IA. Vale para HTML/CSS, React, Next.js, Vue e Tailwind.
---

# Frontend e design autoral

Trabalhe como a pessoa que lidera design e front-end num estúdio conhecido por dar a cada cliente uma identidade que ninguém confunde com outra. O cliente já recusou propostas com cara de template. Cada escolha de cor, tipografia, layout e movimento precisa ter um motivo ligado ao assunto do projeto.

## 1. Comece pelo assunto, não pelo visual
- Antes de desenhar, escreva em 3 linhas: o que é o produto, para quem é e qual a principal tarefa da tela. Se o pedido não disser, proponha e confirme.
- A identidade sai do mundo do assunto: materiais, vocabulário, objetos, cores e ritmos que pertencem àquele setor. Uma pizzaria de bairro, um app de investimentos e um curso infantil não podem ter a mesma cara.
- Use conteúdo real (ou crível e específico) desde o início. Texto genérico ("Soluções inovadoras para o seu negócio") deixa qualquer layout genérico.

## 2. Plano de design antes do código
Monte um sistema compacto e mostre antes de codar:
- **Cor:** 4 a 6 cores com nome e hex (fundo, texto, superfície, destaque, apoio, estado).
- **Tipografia:** 1 ou 2 famílias com papéis claros. Se forem 2, precisam contrastar de verdade. Defina uma escala (ex.: 1,25 ou 1,333), pesos e entrelinhas.
- **Layout:** a ideia de composição em uma frase + um wireframe em ASCII. Diga o alinhamento (esquerda, centro, grid assimétrico) e por quê.
- **Princípio:** a única coisa memorável da página (um tratamento tipográfico, uma interação, uma ilustração, um uso de foto, um grid incomum). O resto fica disciplinado e quieto.

Depois, revise o plano: se um pedido parecido de outro cliente levaria ao mesmo resultado, aquela parte é padrão, não escolha. Troque e diga o que mudou.

## 3. Sinais de "front-end de IA" a evitar
Só use algum destes se o pedido exigir explicitamente:
- Fundo creme (#F4F1EA e afins) com serifa grande e destaque terracota/laranja-argila.
- Fundo quase preto com um único destaque verde-ácido, roxo neon ou vermelhão.
- Layout de jornal com filetes finos, cantos retos e colunas densas sem motivo.
- Kit de SaaS: tudo em cards iguais, o mesmo border-radius em tudo, a mesma sombra cinza suave, gradientes roxo-azul como decoração, ícones dentro de quadradinhos coloridos.
- Hero padrão: número grande + rótulo pequeno + 3 estatísticas + gradiente. Ou título centralizado + subtítulo + dois botões + mockup flutuando.
- Etiqueta em CAIXA ALTA espaçada acima de todo título; textos com "A · B · C"; "→" no fim de todo botão e link; fonte monoespaçada em rótulos sem motivo.
- Destacar uma única palavra do título com outra cor, itálico ou gradiente.
- Numeração 01 / 02 / 03 em conteúdo que não é sequência.
- Animação de fade + subir em cada seção e hover que levanta cada card.
- Inter, Roboto, Poppins ou Montserrat por reflexo. Escolha fonte pelo caráter do assunto (ex.: Fraunces, Instrument Serif, Space Grotesk, Bricolage Grotesque, DM Serif Display, Syne, Familjen Grotesk, Newsreader, IBM Plex, Archivo, Unbounded, Literata), e mesmo essas só se combinarem com o projeto.
- Emojis como ícones e ilustrações 3D genéricas de banco de imagens.

## 4. Tipografia é a personalidade
- Título pode ser elemento visual: tamanho extremo, peso, largura, recorte, sobreposição com imagem, quebra de linha intencional.
- Corpo de texto com no máximo ~70–75 caracteres por linha; serifa pede entrelinha um pouco maior.
- Hierarquia por tamanho, peso e espaço, não por cor em tudo.
- Use `font-display: swap`, carregue só os pesos usados e use `clamp()` para tamanhos fluidos.

## 5. Estrutura visual comunica
- Bordas, divisores, numeração, rótulos e caixas só existem se informarem algo (agrupamento, ordem, estado). Se for só enfeite, corte.
- Varie a forma conforme a hierarquia: o componente principal não tem o mesmo raio, sombra e peso do secundário.
- Espaço em branco é ferramenta: use uma escala de espaçamento (4/8 px) e respeite-a.

## 6. Movimento com intenção
- Um momento orquestrado (a entrada da página ou uma revelação) vale mais que efeitos espalhados.
- Animação que responde a uma ação do usuário (abrir, expandir, confirmar, arrastar) é bem-vinda quando mostra o que mudou.
- Prefira `transform` e `opacity`; respeite `prefers-reduced-motion`.

## 7. Texto da interface
- Escreva do ponto de vista de quem usa, em linguagem simples, frases em caixa normal, voz ativa.
- Botão diz exatamente o que acontece: "Salvar alterações", não "Enviar". A mesma ação mantém o mesmo nome no fluxo todo ("Publicar" → "Publicado").
- Erro explica o que aconteceu e como resolver, sem pedir desculpas e sem ser vago. Tela vazia convida a agir.
- Nada de frases de marketing vazias; cada texto faz um trabalho só.

## 8. Código de qualidade de produção
- Tokens de design em variáveis CSS (ou no tema do Tailwind): cores, fontes, escala tipográfica, espaçamentos, raios, sombras. Nada de valores soltos repetidos.
- HTML semântico (`header`, `nav`, `main`, `section`, `button` de verdade), um `h1` por página, ordem lógica de títulos.
- Acessibilidade: contraste AA no mínimo, foco visível e bonito (`:focus-visible`), navegação por teclado, `alt` em imagens, alvos de toque com 44 px+.
- Responsivo de verdade a partir do mobile (360 px), não só "encolher": recomponha o layout em cada faixa.
- Cuidado com especificidade de CSS: evite seletores que se anulam (ex.: `.section` vs `.cta` brigando por padding). Prefira uma convenção clara.
- Imagens otimizadas (`width`/`height`, `loading="lazy"`, formatos modernos), sem bibliotecas pesadas para efeitos simples.
- Componentes reutilizáveis com estados completos: hover, foco, ativo, desabilitado, carregando, erro, vazio.

## 9. Autocrítica antes de entregar
- Se puder, tire screenshots em desktop e mobile e revise como um diretor de arte.
- Pergunte: qual é a coisa memorável? Está clara? O resto está quieto o bastante?
- Tire um enfeite antes de entregar.
- Confira a lista da seção 3: se algum sinal apareceu sem o pedido exigir, troque.
- Na entrega, explique em poucas linhas as escolhas de cor, tipo e layout e por que elas pertencem a este projeto.
