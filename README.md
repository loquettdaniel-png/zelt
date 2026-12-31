<p align="center"><img src="zelt.svg" width="96" alt="Logo da Zelt"></p>

<h1 align="center">Zelt</h1>
<p align="center"><b>Uma linguagem de programação para criar sites, com palavras curtas em português.</b><br>
Criada por <b>Daniel Loquetti</b>.</p>

<p align="center"><a href="https://loquettdaniel-png.github.io/zelt/">🌐 Página da Zelt (teste online)</a> · <a href="https://loquettdaniel-png.github.io/Dia-a-dia/">🎓 Aprenda no StudyCode</a></p>

---

## O que é a Zelt?

A **Zelt** é uma linguagem de programação criada por **Daniel Loquetti** para fazer sites de um jeito fácil.

- As palavras são **curtas e em português**: `tit` (título), `txt` (texto), `bot` (botão), `cor`, `fdo` (fundo)...
- Os estilos e as ações ficam **dentro de chaves `{ }`**, igual às linguagens profissionais.
- Tudo o que você escreve **vira HTML, CSS e JavaScript de verdade**, que qualquer navegador entende.
- Dá para fazer desde um site simples até um **site profissional**: topo com menu, foto de fundo, carrossel, grade, rodapé, botão do WhatsApp e efeitos ao rolar a página.

Os arquivos da Zelt terminam com **`.zelt`**.

## Exemplo

```
site {
    nome "Meu primeiro site"
    fdo claro
}

tit "Olá, mundo! 👋" { cor roxo }
txt "Este é o meu primeiro site feito em Zelt."

cx {
    fdo branco
    esp 16
    brd 12
    som leve
    sub "Sobre mim"
    txt "Eu gosto de programar e jogar."
}

lst {
    item "Jogos"
    item "Programação"
    item "Minecraft"
}
```

Um botão que conta cliques:

```
v pontos = 0

tit "Pontos: [pontos]"

bot "Clique" {
    fdo roxo
    cor branco
    passar { fdo rosa }
    clicar {
        pontos + 1
        se pontos = 10 { msg "Você ganhou!" }
    }
}
```

## Como usar

- **No navegador:** abra a [página da Zelt](https://loquettdaniel-png.github.io/zelt/), escreva o código e aperte **Rodar**.
- **No StudyCode:** a aba **Zelt** tem editor, exemplos, tabela, aulas do básico ao site profissional, e o botão **Link do site** para mandar seu site para os amigos.
- **No seu próprio site:** use o arquivo [`zelt.js`](zelt.js):

```html
<script src="zelt.js"></script>
<script>
  const r = Zelt.compile('tit "Olá" { cor roxo }');
  if (r.ok) document.write(r.html);
  else alert('Erro na linha ' + r.error.line + ': ' + r.error.t);
</script>
```

`Zelt.compile(codigo)` devolve `{ ok: true, html }` com a página pronta, ou `{ ok: false, error: { line, t, x } }` com uma mensagem de erro amigável em português.

## Exemplos

- [Meu primeiro site](exemplos/01-primeiro-site.zelt)
- [Clique rápido](exemplos/02-clique-rapido.zelt)
- [Perguntas](exemplos/03-perguntas.zelt)
- [Meu jogo (3 páginas)](exemplos/04-meu-jogo.zelt)
- [Segredo](exemplos/05-segredo.zelt)
- [Cartão de perfil](exemplos/06-cartao-de-perfil.zelt)
- [Site profissional](exemplos/07-site-profissional.zelt)

## Todas as palavras

### O arquivo
| Zelt | O que faz | No HTML |
|---|---|---|
| `site { }` | configurações do site todo, sempre no começo | `<head>` e `<body>` |
| `nome "..."` | nome na aba do navegador (dentro do `site`) | `<title>` |
| `icone "🔥"` | ícone da aba (dentro do `site`) | `<link rel="icon">` |
| `{ }` | o "dentro" de um elemento | — |
| `;` | separa coisas na mesma linha | — |
| `// texto` | comentário, o programa ignora | `<!-- -->` |
### Elementos
| Zelt | O que é | No HTML |
|---|---|---|
| `tit` | título | `<h1>` |
| `sub` | subtítulo | `<h2>` |
| `txt` | texto | `<p>` |
| `bot` | botão | `<button>` |
| `img "link"` | imagem | `<img>` |
| `lnk` | link (com `ir "endereço"`) | `<a>` |
| `cx { }` | caixa: junta coisas | `<div>` |
| `lin { }` | lado a lado | `display: flex` |
| `lst { }` | lista | `<ul>` |
| `item` | item da lista | `<li>` |
| `pag #nome { }` | uma página do site | `<section>` |
### Nomes e estilos com ponto
| Zelt | O que faz | No HTML/CSS |
|---|---|---|
| `txt "Oi" #ola` | dá um nome ao elemento | `id="ola"` |
| `.roxo { fdo roxo }` | cria um estilo com nome | `.roxo { }` |
| `bot "Oi" .roxo` | usa o estilo | `class="roxo"` |
### Cores
| Zelt | O que faz | No CSS |
|---|---|---|
| `cor` | cor da letra | `color` |
| `fdo` | cor do fundo | `background` |
| `grad roxo azul` | fundo degradê | `linear-gradient` |
| `opa 50` | transparência (0 a 100) | `opacity` |
Cores: `branco` `preto` `cinza` `vermelho` `verde` `azul` `amarelo` `laranja` `roxo` `rosa` `marrom` `ciano` `dourado` `escuro` `claro`, ou um código tipo `#8b5cf6`.
### Texto
| Zelt | O que faz | No CSS |
|---|---|---|
| `tam 30` | tamanho da letra | `font-size` |
| `neg` | negrito | `font-weight: bold` |
| `ita` | itálico | `font-style: italic` |
| `cen` | centraliza | `text-align: center` |
| `fnt divertida` | fonte: `moderna` `classica` `mono` `divertida` `grossa` | `font-family` |
### Tamanho e espaço
| Zelt | O que faz | No CSS |
|---|---|---|
| `lar` | largura | `width` |
| `alt` | altura | `height` |
| `esp` | espaço por dentro | `padding` |
| `mrg` | espaço por fora | `margin` |
| `brd` | cantos arredondados | `border-radius` |
| `bor 2 preto` | borda | `border` |
| `som` | sombra: `leve` `forte` `brilho` `neon` | `box-shadow` |
### Efeitos
| Zelt | O que faz | No CSS |
|---|---|---|
| `passar { }` | muda quando passa o mouse | `:hover` |
| `subir 5` | sobe um pouco | `transform` |
| `anim nome` | animação: `surgir` `pular` `girar` `tremer` `pulsar` `deslizar` `piscar` `zoom` `subir` | `animation` |
### Quando clicar
| Zelt | O que faz | No JavaScript |
|---|---|---|
| `clicar { }` | o que acontece ao clicar | `addEventListener("click")` |
| `msg "Oi"` | mostra uma mensagem | aviso na tela |
| `fdo verde` | dentro do `clicar`: muda o próprio elemento | `style` |
| `#ola esconder` | esconde outro elemento | `display: none` |
| `#ola mostrar` | mostra de novo | `display` |
| `#ola cor azul` | muda o estilo de outro elemento | `style` |
| `ir #pagina` | vai para outra página | — |
| `ir "link"` | abre um site | `window.open` |
### Variáveis
| Zelt | O que faz | No JavaScript |
|---|---|---|
| `v pontos = 0` | variável (pode mudar) | `let` |
| `c meta = 10` | constante (nunca muda) | `const` |
| `"Oi [nome]"` | coloca a variável no texto | `${nome}` |
| `pontos + 1` | soma | `pontos += 1` |
| `pontos - 1` | tira | `pontos -= 1` |
| `pontos = 0` | troca o valor | `pontos = 0` |
| `v nome = perg "..."` | pergunta numa janelinha | `prompt()` |
| `v nome = cmp { }` | campo para digitar | `<input>` |
| `dica "..."` | texto cinza do campo | `placeholder` |
| `tipo numero` | tipo do campo: `texto` `numero` `email` `senha` `data` `cor` | `type` |
### Comparar
| Zelt | O que significa | No JavaScript |
|---|---|---|
| `se pontos = 10 { }` | se for igual | `if (pontos === 10)` |
| `sen { }` | senão | `else` |
| `!=` `>` `<` `>=` `<=` | diferente, maior, menor... | iguais |
| `e` / `ou` | juntar condições | `&&` / `\|\|` |
| `rep 5 { }` | repete 5 vezes | `for` |
### Site profissional
| Zelt | O que faz | No HTML / CSS |
|---|---|---|
| `top { }` | topo que fica grudado lá em cima | `<header>` `position: sticky` |
| `men { }` | menu: no celular vira o botão ☰ | `<nav>` |
| `fdo img "link" escurecer` | foto de fundo, escurecida pra ler o texto | `background-image` |
| `alt tela` | ocupa a tela inteira | `min-height: 100vh` |
| `etq "texto"` | etiqueta pequena (pílula) | `<span>` |
| `"Oi *você*"` + `des cor` | pinta a parte entre `*` | `<span>` colorido |
| `mai` | tudo em maiúscula | `text-transform` |
| `esl 4` | espaço entre as letras | `letter-spacing` |
| `trc cor` | linha colorida embaixo do título | `::after` |
| `car { }` | carrossel de arrastar, com bolinhas | `scroll-snap` |
| `auto` | dentro do `car`: passa sozinho | `setInterval` |
| `gra 3 { }` | grade com 3 colunas (no celular, 1) | `display: grid` |
| `jun` | dentro da `gra` ou `car`: sem espaço | `gap: 0` |
| `rod { }` | rodapé do site | `<footer>` |
| `flu` | botão flutuante no canto | `position: fixed` |
| `ico nome` | ícone: `whatsapp` `carrinho` `menu` `chave` `telefone` `email` `seta` `casa` `estrela` `coracao` `local` `relogio` `usuario` `busca` `play` `fone` `check` `instagram` | `<svg>` |
| `rol surgir` | aparece com efeito quando você rola até ele | `IntersectionObserver` |
| `vid "link do YouTube"` | coloca um vídeo | `<iframe>` |
| `wpp "número" "msg"` | abre o WhatsApp com a mensagem | `wa.me` |
| `amp` | na `img`: clica e a foto abre grande | — |

---

<p align="center">Zelt · criada por <b>Daniel Loquetti</b></p>
