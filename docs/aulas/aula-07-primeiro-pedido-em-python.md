# Aula 7 — O primeiro pedido em Python (Open Library)

> Parte do curso: [Guia do professor](../../agents.md) · [Aula anterior](aula-06-conhecer-a-open-library-a-mao.md)
> **Duração:** 90 min · **Arquivos:** `app.py`, `templates/sugestoes.html` · **Aula seguinte:** [Aula 8 — Sugestões legíveis](aula-08-sugestoes-legiveis.md)

## Objetivo

Ensinar o servidor Python a fazer **o mesmo pedido que você fez à mão na Aula 6** e mostrar os resultados numa página. Nesta aula, ainda sem capa e sem salvar: só provar que a conversa funciona.

## O que o Python vai fazer

O atendente (Python) recebe o título digitado no formulário, monta o pedido, envia à Open Library, recebe o JSON e o transforma num **dicionário Python** para poder ler os campos.

**Analogia:** é o mesmo bilhete da Aula 6, só que agora quem leva o bilhete ao balcão é o atendente, e quem traz a ficha de volta é ele.

## Conceitos novos

| Conceito | Explicação |
|---|---|
| Requisição HTTP | O pedido enviado pela internet |
| `requests.get(...)` | Biblioteca Python que faz esse pedido; `get` = "me dê estes dados" |
| Parâmetros | Os dados que acrescentamos ao endereço (ex.: o título buscado) |
| `timeout` | Tempo máximo de espera; evita o programa parado para sempre se a API demorar |
| Código de status | Carimbo da resposta: `200` = ok, `404` = não achou, `429` = muitas buscas, `500` = problema no servidor deles |
| `.json()` | Converte o texto JSON recebido em dicionário/lista do Python |
| `sugestoes.html` | Página temporária que mostra o que veio da API, antes de virar a lista bonita |

## Onde vamos mexer

- `app.py`: nova rota `/buscar` (recebe o título do formulário) e função `buscar_livros(titulo)`
- `templates/index.html`: formulário de busca por título apontando para `/buscar`
- `templates/sugestoes.html`: página simples que lista os títulos recebidos

## Passo a passo

1. Instale a biblioteca **requests** no ambiente virtual e anote-a no `requirements.txt`.
2. No `index.html`, acrescente um formulário pequeno só para busca por título: `method="get"` ou `method="post"` apontando para `/buscar`, com um campo `titulo` e o botão "Buscar dados".
3. No `app.py`, crie a função `buscar_livros(titulo)` que:
   - define o endereço da API da Open Library (o mesmo usado na Aula 6)
   - monta o parâmetro com o título digitado
   - faz a chamada com `timeout` curto (ex.: 5 segundos)
   - converte a resposta com `.json()`
   - devolve a lista de documentos
4. Crie a rota `/buscar` que chama essa função e entrega o resultado a `templates/sugestoes.html`.
5. Em `sugestoes.html`, mostre **apenas os títulos brutos**, um abaixo do outro, sem capa e sem botão de escolher ainda.
6. Teste o que veio, incluindo o caso de lista vazia.

## Exemplo mínimo ilustrativo

```python
import requests

def buscar_livros(titulo):
    resposta = requests.get(
        "https://openlibrary.org/search.json",
        params={"q": titulo, "limit": 5},
        timeout=5,
    )
    dados = resposta.json()
    return dados.get("docs", [])
```

Leia em voz alta: *"Vou até o endereço de busca da Open Library, levo o parâmetro `q` com o título, peço no máximo 5 resultados, espero até 5 segundos, converto a resposta para dicionário e devolvo a lista `docs` (ou uma lista vazia se ela não existir)."*

> **Professor:** o `params={"q": titulo}` é a tradução direta do endereço que a aluna montou no navegador na Aula 6. Mostre os dois lado a lado para ela ver que é a mesma coisa.

## Como testar

| Busca | O que esperar |
|---|---|
| `Dom Casmurro` | Vários títulos de verdade na tela |
| `dom casmurro` (minúsculas) | Mesmos resultados |
| `casmurro` (parcial) | Resultados encontrados |
| `zzzz nenhum livro assim` | Página sem títulos (lista vazia) |
| Sem internet | Erro de conexão — anote para tratar na [Aula 10](aula-10-tratar-casos-feios.md) |

Anote no caderno tudo que deu errado nesta aula: é o material da Aula 10.

## ✅ Critério de "pronto"

Digitar um título e ver **títulos reais vindos da internet** na página `sugestoes.html`, sem que o servidor quebre.

## 🔁 Plano B se travar

Volte à Aula 6 e confirme no navegador que o **mesmo endereço** funciona. Na maioria das vezes o problema é o endereço ou o nome do parâmetro digitados diferente. Se a biblioteca `requests` falhar na instalação, revise o ambiente virtual.

## ✏️ Exercício

Mude o `limit` de `5` para `3`, salve, recarregue e confirme que aparecem menos resultados. Depois coloque `8`. Entender parâmetros é a base de qualquer integração.

## Erros comuns

| Erro | O que significa | Como resolver |
|---|---|---|
| `ConnectionError` | Sem internet ou endereço errado | Testar o endereço no navegador primeiro |
| `KeyError: 'docs'` | A resposta não tem essa chave | Usar `.get("docs", [])` |
| `Timeout` | A API demorou mais que o limite | Aumentar um pouco o `timeout` ou tentar de novo |
| `429 Too Many Requests` | Muitas buscas em pouco tempo | Espere um instante; na [Aula 15](aula-15-melhorias-opcionais.md) entra o cache |
| Página com `None` ou vazia | O formulário não enviou o campo `titulo` | Conferir o `name="titulo"` no HTML |

## Próxima aula

[Aula 8 — Transformar a resposta em sugestões legíveis](aula-08-sugestoes-legiveis.md)
