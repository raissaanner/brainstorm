# Aula 8 — Transformar a resposta em sugestões legíveis

> Parte do curso: [Guia do professor](../../agents.md) · [Aula anterior](aula-07-primeiro-pedido-em-python.md)
> **Duração:** 90 min · **Arquivos:** `app.py`, `templates/sugestoes.html`, `static/estilo.css` · **Aula seguinte:** [Aula 9 — A API sugere, o usuário decide](aula-09-api-sugere-usuario-decide.md)

## Objetivo

Transformar a lista bruta da Aula 7 numa **listinha de sugestões** que a aluna consiga ler e escolher: título, autor, ano e miniatura da capa, sem duplicatas de edições.

## O desafio desta aula

A resposta da API é como uma **caixa dentro de outra caixa**: dentro de `docs` há documentos; dentro de cada documento há uma lista de autores, uma lista de anos, um código de capa e muitos outros campos que não interessam agora.

A aluna usa a **tabela de tradução da Aula 6** para tirar só o que importa. Quando um campo não existe, usa um valor padrão — nunca deixa o programa quebrar por falta de informação.

**Analogia:** o balcão entregou uma pasta com 50 papéis. Você vai sublinhar só 4 linhas de cada ficha e descartar o resto.

## Conceitos novos

| Conceito | Explicação |
|---|---|
| Lista aninhada | Uma lista dentro de outra (ex.: `authors` dentro de cada documento) |
| Valor padrão | O que se usa quando o campo veio vazio: `"Autor não informado"`, `""` |
| `.get(chave, padrão)` | Forma segura de ler um dicionário sem erro se a chave não existir |
| Capa por código | Montar o endereço da imagem a partir do código de capa e do serviço de capas |
| Deduplicação | Agrupar vários registros que são na verdade o mesmo livro (edições diferentes) |

## Onde vamos mexer

- `app.py`: função que "limpa" cada documento e devolve só os campos úteis
- `templates/sugestoes.html`: cards de sugestão com título, autor, ano, capa e botão "Usar estes dados"
- `static/estilo.css`: classe `.sugestao` para organização visual

## Passo a passo

1. Crie uma função `limpar_documento(doc)` que recebe um documento bruto e devolve um **dicionário enxuto** com: `titulo`, `autor`, `ano`, `capa`, `id_da_obra` e `chave` (identificador do documento escolhido).
2. Para `autor`: pegue a lista de autores; se não estiver vazia, use o nome do primeiro; se estiver vazia, use `"Autor não informado"`.
3. Para `ano`: prefira o primeiro ano de publicação; se não houver, use o ano da edição; se não houver nenhum, deixe vazio.
4. Para `capa`: se houver código de capa, monte o endereço da imagem (tamanho médio); se não houver, deixe vazio para a página usar a **capa padrão**.
5. Limite a lista a **5 ou 8 sugestões**.
6. Agrupe edições repetidas: se dois resultados têm título parecido e o mesmo autor, mantenha **um** (por exemplo o que tiver capa, ou o mais recente).
7. Em `sugestoes.html`, desenhe um card por sugestão com miniatura da capa (ou imagem padrão), título, autor e ano.
8. Se a lista ficar vazia depois de tudo, mostre: *"Nenhum resultado encontrado. Você pode cadastrar manualmente."*

## Exemplo mínimo ilustrativo

```python
def limpar_documento(doc):
    autores = doc.get("author_name", [])
    anos = doc.get("first_publish_year", [])
    capa_id = doc.get("cover_i")

    return {
        "titulo": doc.get("title", "Sem título"),
        "autor": autores[0] if autores else "Autor não informado",
        "ano": anos[0] if anos else "",
        "capa": f"https://covers.openlibrary.org/b/id/{capa_id}-M.jpg" if capa_id else "",
    }
```

Traduza para a aluna: *"Pego a lista de autores; se tiver pelo menos um, uso o primeiro, senão escrevo 'Autor não informado'. Mesma ideia para o ano. Se existir código de capa, monto o endereço da imagem; se não, deixo vazio."*

## Como testar

- [ ] Buscar "Dom Casmurro": aparecem poucas sugestões, não 8 edições iguais
- [ ] Buscar um livro **sem capa**: a imagem padrão aparece e não quebra o card
- [ ] Buscar um livro **sem autor**: aparece "Autor não informado" sem erro
- [ ] Buscar "1984": título, autor e ano legíveis, sem campos confusos
- [ ] Buscar "zzzz": mensagem de nenhum resultado

## ✅ Critério de "pronto"

Olhando a lista de sugestões, você reconhece qual é o livro certo **sem precisar abrir o JSON**, e nenhum campo faltante quebra a página.

## 🔁 Plano B se travar

Mostre só **título e ano** nesta aula. Autor, capa e agrupamento de edições entram na próxima sessão.

## ✏️ Exercício

1. Mude o tamanho da capa de `M` (médio) para `L` (grande) e compare na tela.
2. Adicione um texto curto abaixo do título dizendo de onde vieram os dados: *"Sugestão: Open Library"*.

## Erros comuns

| Erro | O que significa | Como resolver |
|---|---|---|
| `IndexError: list index out of range` | Tentou pegar `autores[0]` numa lista vazia | Sempre checar se a lista tem itens antes |
| Capa quebrada (ícone de imagem rasgada) | Código de capa não tem imagem disponível | Usar capa padrão quando o código não existir; permitir corrigir depois |
| Muitas edições repetidas | A API devolve uma entrada por edição | Agrupar por título + autor |
| `None` aparece escrito na tela | Campo veio nulo e foi exibido direto | Usar `.get(..., "")` ou valor padrão |

## Próxima aula

[Aula 9 — A API sugere, o usuário decide](aula-09-api-sugere-usuario-decide.md)
