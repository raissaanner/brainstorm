# Aula 11 — Duplicatas e consistência da estante

> Parte do curso: [Guia do professor](../../agents.md) · [Aula anterior](aula-10-tratar-casos-feios.md)
> **Duração:** 90 min · **Arquivos:** `app.py`, `templates/confirmar_duplicata.html` · **Aula seguinte:** [Aula 12 — Organização e boas práticas](aula-12-organizacao-e-boas-praticas.md)

## Objetivo

Evitar que a estante acumule dois cards do mesmo livro ou filme por acidente — e, quando houver suspeita, **deixar a aluna decidir** (a mesma filosofia da [Aula 9](aula-09-api-sugere-usuario-decide.md)).

## O problema

A API devolve títulos com subtítulo, maiúsculas ou sem acento. A aluna pode cadastrar "Dom Casmurro" hoje e "dom casmurro" amanhã, e a estante fica com dois cards iguais.

**Analogia:** antes de guardar uma ficha nova na gaveta, o atendente folheia as fichas antigas e pergunta: *"Essa não é a mesma obra? Quer atualizar a ficha existente ou abrir uma nova mesmo assim?"*

## Conceitos novos

| Conceito | Explicação |
|---|---|
| Comparação normalizada | Comparar textos em minúsculas, sem acentos e sem espaços extras |
| Correspondência (match) | Um item antigo que "parece" o novo |
| Atualizar vs. criar | Duas ações possíveis quando há duplicata: substituir os dados do item antigo ou adicionar um novo |
| Confirmação explícita | Nunca decidir sozinho; sempre perguntar |

## Onde vamos mexer

- `app.py`: função `procurar_duplicata(novo_item, itens)` chamada antes de gravar
- `templates/confirmar_duplicata.html`: página pequena com o item encontrado e dois botões ("Atualizar existente" / "Cadastrar mesmo assim")
- `app.py`: rota `/confirmar-duplicata` para executar a escolha

## Passo a passo

1. Reaproveite a função de normalização da [Aula 5](aula-05-listar-filtrar-buscar.md) (minúsculas, sem acentos).
2. Crie a função `procurar_duplicata`: percorre a estante e procura um item com **título normalizado igual (ou muito parecido)** e **mesmo tipo**, conferindo também autor ou ano quando disponíveis.
3. Na rota `/salvar`, **antes** de adicionar o novo item, chame essa função.
4. Se **não** houver correspondência: grave normalmente (como na Aula 4).
5. Se **houver**: não grave ainda. Abra `confirmar_duplicata.html` mostrando o item antigo e o novo lado a lado, com as duas opções.
6. "Atualizar existente": substitui os campos do item antigo pelo novo (preservando o `id` e, se desejar, o comentário pessoal) e grava.
7. "Cadastrar mesmo assim": adiciona um novo registro à lista e grava.
8. Teste também a edição de um item já existente: ao editar, **não** deve acusar duplicata dele mesmo (compare por `id`).

## Exemplo mínimo ilustrativo

```python
def procurar_duplicata(novo, itens):
    titulo_novo = normalizar(novo.get("titulo", ""))
    for item in itens:
        if item.get("id") == novo.get("id"):
            continue
        if normalizar(item.get("titulo", "")) == titulo_novo and item.get("tipo") == novo.get("tipo"):
            return item
    return None
```

Leia assim: *"Para cada ficha da gaveta, pulo a própria ficha (se for edição); se o título normalizado e o tipo forem iguais, achei uma suspeita de duplicata."*

## Como testar

- [ ] Cadastrar "Dom Casmurro" (Livro) e depois "dom casmurro" (Livro) → aviso de duplicata aparece
- [ ] Escolher "Atualizar existente" → continua **um** card só, com os dados novos
- [ ] Cadastrar "Dom Casmurro" como **Filme** (tipo diferente) → não é tratado como duplicata (ou é perguntado, conforme a regra que você adotou — registre a decisão no caderno)
- [ ] Editar o card existente sem mudar o título → **não** acusa duplicata dele mesmo
- [ ] Escolher "Cadastrar mesmo assim" → permite ter dois registros intencionais

## ✅ Critério de "pronto"

Não é possível criar dois cards iguais sem querer, e a aluna entende a diferença entre atualizar e criar.

## 🔁 Plano B se travar

Faça comparação **exata** de título normalizado + tipo, sem considerar autor/ano. Já resolve a maioria dos casos; refine depois.

## ✏️ Exercício

Faça a opção "Atualizar existente" preservar o **comentário pessoal** antigo quando o novo formulário vier sem comentário.

## Erros comuns

| Erro | O que significa | Como resolver |
|---|---|---|
| Editar um item acusa duplicata dele mesmo | A comparação não pulou o mesmo `id` | Ignorar itens com o mesmo identificador |
| "Ação" e "acao" não são detectadas | Normalização não foi aplicada aos dois lados | Aplicar a mesma função nos dois |
| Duplicata é salva antes da pergunta | A gravação acontece antes da checagem | Checar primeiro, gravar só depois da escolha |
| Aviso aparece para obras diferentes só porque o título é parecido | Regra é citada ampla | Exigir também autor ou ano para suspeitar |

## Próxima aula

[Aula 12 — Organização e boas práticas](aula-12-organizacao-e-boas-praticas.md)
