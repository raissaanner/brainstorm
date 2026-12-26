# Aula 2 — CSS: a aparência

> Parte do curso: [Guia do professor](../../agents.md) · [Aula anterior](aula-01-html-esqueleto-da-estante.md)
> **Duração:** 90 min · **Arquivo:** `static/estilo.css` · **Aula seguinte:** [Aula 3 — Python: primeiro servidor](aula-03-python-primeiro-servidor.md)

## Objetivo

Transformar a ficha sem graça da Aula 1 numa estante legível e agradável, com formulário organizado e cards para os livros e filmes.

## O que é CSS?

Se o HTML é a **ficha preenchida**, o CSS é o **molde, a cor e a arrumação da estante**. Ele não muda o conteúdo: muda **como** o conteúdo aparece.

Uma regra CSS tem três partes:

```css
seletor {
  propriedade: valor;
}
```

- **Seletor:** a quem a regra se aplica (um elemento, uma `.classe` ou um `#id`).
- **Propriedade:** o que você quer mudar (`color`, `background`, `padding`, `border`...).
- **Valor:** para o quê (`#2c3e50`, `16px`, `1px solid #ccc`).

**Analogia:** *"Para todos os cards (`.card`), a borda deve ser fina e cinza, e o espaço interno deve ser 16 pixels."*

## Conceitos novos

| Conceito | Explicação |
|---|---|
| `.classe` | Seletor que pega todos os elementos marcados com `class="classe"` no HTML |
| `#id` | Seletor que pega **um** elemento específico pelo `id` |
| `padding` | Espaço **dentro** da caixa, entre o conteúdo e a borda |
| `margin` | Espaço **fora** da caixa, em relação aos vizinhos |
| `border` | Contorno da caixa |
| `border-radius` | Arredonda os cantos |
| `display: grid` / `flex` | Formas de organizar caixas em linhas e colunas |
| `gap` | Espaço entre os itens de uma grade |
| `@media` | Regra que só vale em certa largura de tela (celular, por exemplo) |

## Onde vamos mexer

- `static/estilo.css` (novo arquivo)
- `templates/index.html` (para acrescentar `class` aos elementos que vamos estilizar)

## Passo a passo

1. Na pasta `static`, crie **`estilo.css`**.
2. Comece pelo básico: fonte legível, cor de fundo suave, cor de texto escura e largura máxima para a página não esticar demais no monitor grande.
3. Estilize o `<form>`: fundo branco, borda arredondada, `padding`, e espaço entre um campo e outro.
4. Estilize `<label>`, `<input>` e `<select>`: rótulo em negrito, campos com borda e espaço interno.
5. Estilize o `<button>`: cor de fundo diferente, cursor de mão, borda arredondada.
6. Crie a classe `.card` para os futuros itens da estante: fundo branco, borda, `padding`, `border-radius`.
7. Organize a lista `#lista` em grade (`display: grid`) com `gap`, para os cards ficarem lado a lado quando houver espaço.
8. Adicione uma regra `@media` simples para telas estreitas: a grade passa a ter uma coluna só.

## Exemplo mínimo ilustrativo

```css
.card {
  background: #ffffff;
  border: 1px solid #dcdcdc;
  border-radius: 8px;
  padding: 16px;
}
```

Explique cada linha: fundo branco, contorno cinza de 1 pixel, cantos arredondados de 8 pixels, e 16 pixels de respiro entre o conteúdo e a borda.

## Como testar

1. Salve o CSS e o HTML e recarregue o navegador (`F5`).
2. Mude uma cor e recarregue: a mudança apareceu? Se não apareceu, confira o caminho do `<link>` no HTML.
3. Reduza a largura da janela do navegador e depois amplie: o layout se adapta sem quebrar?
4. Aplique a classe `.card` a um `<div>` de teste na estante e veja o card aparecer; depois remova o teste.

## ✅ Critério de "pronto"

Você consegue: mudar a cor de um elemento, criar uma classe nova e aplicá-la no HTML, e explicar a diferença entre `padding` e `margin` usando as mãos ou um desenho.

## 🔁 Plano B se travar

Sem grade (`grid`) por enquanto: uma lista vertical de cards já fica limpa e legível. A grade entra quando a estante tiver itens de verdade, na [Aula 5](aula-05-listar-filtrar-buscar.md).

## ✏️ Exercício

1. Crie uma classe `.destaque` que muda a cor do título principal e aplique ao `<h1>`.
2. Mude a cor do botão para uma cor que combine com o seu estilo.
3. Aumente o `padding` do formulário e observe a diferença no navegador.

## Erros comuns

| Erro | O que significa | Como resolver |
|---|---|---|
| Mudanças no CSS não aparecem | Caminho do `<link>` errado ou arquivo não salvo | Conferir o nome `static/estilo.css` e dar `Ctrl+S` + `F5` |
| `class` no HTML sem ponto no CSS | Seletor de classe precisa de `.` | Escrever `.card`, não `card` |
| `id` no HTML sem `#` no CSS | Seletor de id precisa de `#` | Escrever `#lista`, não `lista` |
| Elementos grudados | Falta `padding` ou `margin` | Acrescentar espaço entre os blocos |

## Próxima aula

[Aula 3 — Python: o primeiro servidor](aula-03-python-primeiro-servidor.md)
