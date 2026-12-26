# Aula 1 — HTML: o esqueleto da estante

> Parte do curso: [Guia do professor](../../agents.md) · [Aula anterior](aula-00-preparar-a-bancada.md)
> **Duração:** 90 min · **Arquivo:** `templates/index.html` · **Aula seguinte:** [Aula 2 — CSS](aula-02-css-aparencia.md)

## Objetivo

Criar a primeira página do catálogo: um título, um formulário de cadastro e uma lista vazia que depois vai mostrar a estante.

## O que é HTML?

HTML é uma linguagem de **marcação**, não de programação. Você não dá ordens ao computador: você **rotula o conteúdo**, como quem preenche uma ficha de biblioteca e escreve "Título:", "Autor:", "Ano:".

Cada rótulo é uma **tag (etiqueta)**:

- A maioria vem em par: `<h1>` abre, `</h1>` fecha, e o texto fica no meio.
- Algumas são sozinhas: `<input>`, `<meta>`, `<link>`.

Dentro da tag de abertura você pode colocar **atributos**, que são informações extras: `id`, `name`, `type`, `placeholder`, `class`.

**Analogia:** a tag é o **campo da ficha**, o atributo `id` é o **número de registro** daquele campo, e o atributo `name` é o **nome que o atendente (Python) lê** quando você entrega a ficha.

## Conceitos novos

| Conceito | Explicação |
|---|---|
| `<!DOCTYPE html>` | Avisa "esta é uma página HTML moderna" |
| `<head>` | Configurações invisíveis: título da aba, acentos, CSS |
| `<body>` | Tudo o que aparece na tela |
| `<meta charset="UTF-8">` | Permite acentos e `ç` (sem isso, "Casmurro" sai bagunçado) |
| `<link href="...">` | Traz o arquivo de estilo CSS para a página |
| `id` | Nome **único** do elemento, usado para encontrá-lo |
| `name` | Nome que o formulário envia ao Python |
| `for` | Liga um `<label>` ao `id` do campo correspondente |
| `<form>` | Envelope que agrupa campos a serem enviados |
| `<select>` / `<option>` | Lista suspensa de escolhas |
| `<ul>` | Lista não ordenada (vazia por enquanto) |

> **Cuidado clássico:** `id` e `name` são coisas diferentes. O `id` identifica o elemento na página; o `name` é o rótulo que chega ao Python. Use o mesmo valor nos dois para facilitar.

## Onde vamos mexer

`templates/index.html`

## Passo a passo

1. No VS Code, selecione a pasta `templates` e crie o arquivo **`index.html`**.
2. Digite a estrutura básica da página (cabeçalho invisível + corpo visível).
3. No `<body>`, coloque:
   - `<h1>` com o nome do seu catálogo (ex.: "Meu Catálogo de Livros e Filmes")
   - um `<form>` com os campos **Título**, **Tipo** (Livro / Filme), **Ano** e **Autor ou diretor**, mais um `<button type="submit">Salvar</button>`
   - `<h2>Minha estante</h2>` seguido de `<ul id="lista"></ul>` (vazia, vai ser preenchida depois)
4. No `<head>`, acrescente `<link rel="stylesheet" href="{{ url_for('static', filename='estilo.css') }}">`. Por enquanto o `estilo.css` ainda não existe — tudo bem. (A sintaxe `{{ ... }}` é do Flask, que você conhece na [Aula 3](aula-03-python-primeiro-servidor.md). por enquanto, pode deixar `href="../static/estilo.css"` se abrir o HTML direto.)
5. Salve (`Ctrl+S`).

## Exemplo mínimo ilustrativo (um campo)

```html
<label for="titulo">Título</label>
<input id="titulo" name="titulo" type="text" placeholder="Ex.: Dom Casmurro">
```

Leia em voz alta: *"O rótulo 'Título' pertence ao campo cujo `id` é `titulo`. O campo aceita texto, tem uma dica cinza e, quando for enviado, vai se chamar `titulo` para o Python."*

## Como testar

1. Abra `templates/index.html` com duplo clique no navegador **nesta aula** (ainda não temos servidor).
2. Confira se o título, os rótulos, os campos e o botão aparecem.
3. Clique no rótulo "Título": o cursor deve ir para o campo.
4. Mude o `<h1>`, salve e recarregue (`F5`): a mudança aparece?

> Aviso: clicar em **Salvar** agora vai recarregar a página sem guardar nada. É esperado — o Python entra na Aula 3 e o salvamento na Aula 4.

## ✅ Critério de "pronto"

A página abre no navegador, mostra o formulário completo, e você consegue explicar **com suas palavras** a diferença entre `id`, `name` e `placeholder`.

## 🔁 Plano B se travar

Comece com apenas **três campos**: título, tipo e ano. Os outros entram depois. Uma ficha pequena que funciona vale mais que uma grande inacabada.

## ✏️ Exercício

1. Troque o `<h1>` pelo nome da sua estante (ex.: "Estante da Ana").
2. Adicione o campo "Status" usando `<select>` com as opções: Quero ler/ver, Em andamento, Concluído, Abandonado.
3. Troque o `placeholder` do ano para `Ex.: 2024`.

## Erros comuns

| Erro | O que significa | Como resolver |
|---|---|---|
| Aparece `Dom Casmurro` com caracteres estranhos | Falta `<meta charset="UTF-8">` | Colocar a tag dentro do `<head>` |
| Clicar no rótulo não foca no campo | `for` e `id` estão diferentes | Igualar os dois valores |
| A página abre em branco | Arquivo salvo com outro nome ou tag não fechada | Conferir nome e fechar todas as tags |
| CSS não aplica ainda | O arquivo `estilo.css` não existe | Normal: criamos na próxima aula |

## Próxima aula

[Aula 2 — CSS: a aparência](aula-02-css-aparencia.md)
