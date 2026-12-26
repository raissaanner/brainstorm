# Aula 4 — O formulário conversa com o Python

> Parte do curso: [Guia do professor](../../agents.md) · [Aula anterior](aula-03-python-primeiro-servidor.md)
> **Duração:** 90 min · **Arquivos:** `app.py`, `catalogo.json` · **Aula seguinte:** [Aula 5 — Listar, filtrar e buscar](aula-05-listar-filtrar-buscar.md)

## Objetivo

Fazer o botão **Salvar** realmente guardar um livro ou filme. O formulário da Aula 1 deixa de ser decorativo: agora ele entrega dados ao Python, que os anota numa "caderneta" no disco.

## Como o formulário chega ao Python

No `index.html`, o `<form>` precisa de duas informações:

- **`method="post"`** → "estou entregando dados para serem guardados", não apenas pedindo uma página
- **`action="/salvar"`** → "entregue estes dados na rota `/salvar`"

Quando a aluna clica em Salvar, o navegador monta um envelope com os valores dos campos (usando o atributo `name` de cada um) e envia para o Python.

**Analogia:** o formulário é a **ficha preenchida**, o `POST` é o **ato de entregar a ficha ao atendente**, e o `name` de cada campo é o **título da linha** que o atendente lê.

## Conceitos novos

| Conceito | Explicação |
|---|---|
| `GET` | Pedido para **ver** uma página ("me mostre a estante") |
| `POST` | Pedido para **enviar/guardar** dados ("anote este livro") |
| `request.form` | No Python, o conteúdo dos campos que vieram do formulário |
| Dicionário | Estrutura que guarda pares `chave: valor` — uma ficha do catálogo |
| Lista | Sequência de fichas (toda a estante) |
| JSON | Formato de texto para salvar essas fichas num arquivo, parecido com um dicionário |
| Validação | Conferir se o dado faz sentido antes de guardar (ex.: título não pode estar vazio) |
| Redirecionar | Depois de salvar, devolver a aluna para a página da estante |

## Onde vamos mexer

- `templates/index.html` (acrescentar `method` e `action` ao `<form>`)
- `app.py` (nova rota `/salvar`, funções de ler e gravar o JSON)
- `catalogo.json` (criado pelo próprio programa na primeira vez que salvar)

## Passo a passo

1. No `<form>` do `index.html`, coloque `method="post"` e `action="/salvar"`.
2. No `app.py`, crie a rota `/salvar` aceitando `methods=["POST"]`.
3. Leia os campos com `request.form.get("titulo")`, `request.form.get("tipo")` etc. Usar `.get()` é mais seguro: se o campo não vier, devolve vazio em vez de quebrar.
4. **Valide:** se `titulo` estiver vazio depois de tirar espaços, não salve — volte ao formulário com um aviso simpático.
5. Monte um **dicionário** com os campos do item, incluindo `status`, `nota` e `comentario`.
6. Crie uma função "ler estante" que abre `catalogo.json` e devolve a lista (se o arquivo ainda não existir, devolve lista vazia).
7. Crie uma função "salvar estante" que grava a lista de volta no JSON.
8. Adicione o novo dicionário à lista e grave.
9. Redirecione para a página inicial.

## Exemplo mínimo ilustrativo

```python
@app.route("/salvar", methods=["POST"])
def salvar():
    titulo = request.form.get("titulo", "").strip()
    if not titulo:
        return "O título é obrigatório. Volte e preencha.", 400

    item = {
        "titulo": titulo,
        "tipo": request.form.get("tipo", "livro"),
        "ano": request.form.get("ano", ""),
    }
    # aqui entra: ler a estante, adicionar item, gravar a estante
    return redirect("/")
```

Explique `.strip()` como *"aparar os espaços antes e depois do texto"*, para que digitar só espaços não conte como título.

## Como testar

1. Rodar o servidor, cadastrar **"Dom Casmurro"** (Livro, 1899) e clicar em Salvar.
2. Abrir `catalogo.json` no VS Code: o registro aparece lá, escrito pelo programa?
3. Cadastrar um segundo item (**"Cidade de Deus"**, Filme, 2002) e conferir que o primeiro **não foi apagado**.
4. Tentar salvar com o título vazio: o aviso aparece e o JSON continua intacto?
5. Parar o servidor, reiniciar e conferir que os dois itens continuam na caderneta.

## ✅ Critério de "pronto"

Você cadastra dois itens, fecha e reabre o servidor, e os dados continuam salvos em `catalogo.json`. Você também consegue explicar por que `POST` e não `GET`.

## 🔁 Plano B se travar

Salve primeiro **só título e tipo**. Ano, nota e comentário entram assim que os dois primeiros estiverem gravando direito.

## ✏️ Exercício

1. Acrescente o campo **Nota (1 a 5)** ao formulário e ao dicionário salvo.
2. Faça o Python avisar se a aluna digitar `9` ou `-1`.
3. Cadastre um item com nota `9` e confirme que ele **não** entra na estante.

## Erros comuns

| Erro | O que significa | Como resolver |
|---|---|---|
| `catalogo.json` vazio ou `{}` | O programa grava um dicionário onde deveria gravar uma lista | Sempre começar a estante como lista `[]` |
| Dados somem ao cadastrar o 2º item | O programa cria uma lista nova em vez de ler a antiga | Antes de adicionar, ler o arquivo existente |
| `request.form.get` devolve `None` | O campo no HTML não tem `name` | Conferir o atributo `name` em cada campo |
| `405 Method Not Allowed` | A rota só aceita `GET` | Declarar `methods=["POST"]` na rota de salvar |

## Próxima aula

[Aula 5 — Listar, filtrar e buscar na própria estante](aula-05-listar-filtrar-buscar.md)
