# Aula 5 — Listar, filtrar e buscar na própria estante

> Parte do curso: [Guia do professor](../../agents.md) · [Aula anterior](aula-04-formulario-e-salvamento.md)
> **Duração:** 90 min · **Arquivos:** `app.py`, `templates/index.html`, `static/estilo.css` · **Aula seguinte:** [Aula 6 — Conhecer a Open Library à mão](aula-06-conhecer-a-open-library-a-mao.md)

## Objetivo

Fazer a estante **aparecer** na tela com cards, e permitir filtrar e buscar os itens que você já cadastrou. É a última aula antes de falar com a API — e é importante que a estante já seja útil por si só.

## O que é filtrar, na prática?

A estante é uma **gaveta de fichas** (`catalogo.json`). Para listar, o Python percorre cada ficha e manda desenhá-la na página. Para filtrar, ele percorre as fichas e **só manda para a tela as que combinam** com o que você escolheu.

**Analogia:** *"Mostre só os livros concluídos"* é o atendente abrindo a gaveta, lendo uma ficha de cada vez e separando na mesa só as que têm o carimbo "Concluído".

## Conceitos novos

| Conceito | Explicação |
|---|---|
| Laço `for` | "Para cada item da lista, faça isso" |
| Condição `if` | "Se for verdade, faça isso; se não, pule" |
| `and` | Une duas condições: "é livro **e** está concluído" |
| Ordenação | Colocar a lista em ordem (por ano, por nota, por título) |
| Normalização | Converter texto para minúsculas e tirar acentos antes de comparar |
| Passar dados ao template | `render_template("index.html", itens=lista)` entrega a lista para o HTML desenhar |

## Onde vamos mexer

- `app.py`: rota `/` lê a estante, aplica filtros e envia os itens ao template
- `templates/index.html`: laço para desenhar um `.card` por item + barra de filtros e busca
- `static/estilo.css`: ajustes na grade de cards

## Passo a passo

1. Na rota `/`, chame a função "ler estante" e receba a lista de itens.
2. Leia os filtros vindos da URL: tipo, status e texto de busca. (Na primeira vez não há filtro nenhum: mostra tudo.)
3. Aplique os filtros **combinados** — por exemplo `tipo == "livro"` **e** `status == "concluido"` **e** o texto da busca aparece no título.
4. Normalize título e busca: minúsculas e sem acentos, para digitar `acao` encontrar `Ação` e `casmurro` encontrar `Casmurro`.
5. Ordene por ano ou por nota se o usuário pedir.
6. No `index.html`, use um laço para gerar um `<div class="card">` por item, com capa (ou capa padrão), título, tipo, ano, nota e status.
7. Coloque a barra de filtros com `method="get"` (buscar/filtrar **não** guarda nada, só consulta — então `GET` é o certo aqui).
8. Mostre a contagem: "X itens na estante".
9. Se não houver nenhum item, mostre um texto convidativo: *"Sua estante está vazia. Cadastre o primeiro item acima."*

## Exemplo mínimo ilustrativo

```python
itens = ler_estante()

if tipo_filtro:
    itens = [item for item in itens if item.get("tipo") == tipo_filtro]

if busca:
    itens = [item for item in itens if busca in normalizar(item.get("titulo", ""))]
```

A leia assim: *"Começo com todos os itens. Se o usuário escolheu um tipo, fico só com os daquele tipo. Se digitou algo, fico só com os cujo título contém esse texto."*

## Como testar

Cadastre pelo menos **10 itens variados** (livros e filmes, anos diferentes, notas diferentes, status diferentes) e teste:

- [ ] Sem filtro: todos aparecem
- [ ] Só `tipo = livro`: só livros
- [ ] `tipo = livro` **e** `status = concluido`: combinação funciona
- [ ] Buscar `acao` encontra um item com `Ação`
- [ ] Buscar `CASMURRO` encontra `Dom Casmurro`
- [ ] Buscar `xyz-que-nao-existe`: mensagem de "nenhum resultado"
- [ ] Ordenar por ano crescente e decrescente
- [ ] Recarregar a página: filtros voltam ao padrão, dados continuam lá

## ✅ Critério de "pronto"

A estante mostra cards reais a partir do `catalogo.json`, e pelo menos **dois filtros combinados** funcionam junto com a busca sem acentos.

## 🔁 Plano B se travar

Implemente só o filtro por tipo e a busca por título (sem normalizar acentos ainda). Os demais filtros entram quando a aluna estiver confortável.

## ✏️ Exercício

1. Adicione a ordenação por **nota (maior primeiro)**.
2. Faça o contador mostrar o número de itens **filtrados**, não o total da estante.

## Erros comuns

| Erro | O que significa | Como resolver |
|---|---|---|
| `GET` usado para salvar | Filtro e busca não devem gravar nada | Formulário de filtros com `method="get"`; formulário de cadastro com `post` |
| Busca não acha "Ação" | Comparação está sensível a maiúsculas/acentos | Normalizar os dois lados antes de comparar |
| Card sem capa quebra o layout | Campo de capa vazio | Usar sempre uma imagem padrão quando não houver endereço |
| Todos os filtros somem ao recarregar | Comportamento normal | Nada a corrigir; os dados continuam salvos |

## Próxima aula

[Aula 6 — Conhecer a Open Library à mão](aula-06-conhecer-a-open-library-a-mao.md)
