# Aula 13 — Filmes com TMDB: o porteiro e o "busca + detalhe"

> Parte do curso: [Guia do professor](../../agents.md) · [Aula anterior](aula-12-organizacao-e-boas-praticas.md)
> **Duração:** 90 min · **Arquivos:** `app.py`, `.env`, `templates/formulario.html` · **Aula seguinte:** [Aula 14 — Teste final e publicação](aula-14-teste-final-e-publicacao.md)

## Objetivo

Acrescentar a busca automática de **filmes** reaproveitando tudo o que já foi construído — e aprender o padrão mais importante de integrações com chave: **o servidor como porteiro**.

> **Pré-requisito emocional:** se os livros automatizados ainda não estão estáveis, **volte a eles**. Filmes automatizados são evolução; a Ideia 5 já está cumprida com os livros. O plano B desta aula é manter filmes manuais.

## Por que o TMDB é diferente da Open Library?

A Open Library não pede identificação. O TMDB pede uma **chave de API** — um crachá que identifica quem está fazendo a chamada.

E existe uma regra de segurança:

> **A chave nunca vai para o HTML, nem para o endereço que o navegador vê.**

Se a chave fosse escrita no `formulario.html` ou na URL, qualquer visitante do site poderia lê-la e usá-la em seu nome. Por isso o **Python faz o papel de porteiro**:

```text
Navegador (digita o título)
        │
        ▼
app.py  ── guarda a chave no .env, nunca mostra ──► TMDB
        │
        ▼
Navegador recebe só a lista de sugestões de filmes
```

**Analogia:** o cliente não pode sair da mesa com o crachá do fornecedor. Quem vai ao balcão é o atendente, de crachá no bolso, e traz só a ficha do filme.

## Conceitos novos

| Conceito | Explicação |
|---|---|
| Chave de API | Crachá de identificação fornecido pelo TMDB ao criar conta |
| `.env` | Arquivo local onde a chave fica guardada, fora do código e fora do Git |
| Variável de ambiente | Como o Python lê a chave sem tê-la escrita no arquivo `app.py` |
| Busca + detalhe | Primeiro pedido traz lista de filmes; segundo pedido, usando o identificador do filme escolhido, traz diretor e duração |
| Atribuição / crédito | Obrigação de mencionar a fonte dos dados no rodapé, exigida pelo TMDB |

## Onde vamos mexer

- `.env`: guardar a chave do TMDB (já protegida pelo `.gitignore` da Aula 12)
- `app.py`: funções `buscar_filmes(titulo)` e `detalhar_filme(id_do_filme)`, lendo a chave do ambiente
- `templates/sugestoes.html` e `templates/formulario.html`: reaproveitar a **mesma tela** de sugestões e o mesmo fluxo da [Aula 9](aula-09-api-sugere-usuario-decide.md)
- `templates/index.html`: rodapé com os créditos

## Passo a passo

1. Crie uma conta gratuita no TMDB e solicite uma **chave de API** no painel da conta.
2. Coloque a chave no `.env` com um nome de variável claro (ex.: `TMDB_API_KEY`). **Nunca** cole a chave no `app.py` nem no HTML.
3. No `app.py`, leia a chave do ambiente. Se não estiver configurada, avise gentilmente que a busca de filmes está indisponível e mantenha o cadastro manual.
4. Repita o exercício da [Aula 6](aula-06-conhecer-a-open-library-a-mao.md), agora "à mão" com o TMDB: veja onde vêm título, ano, capa e identificador do filme na resposta de busca.
5. Faça um **segundo pedido** usando o identificador de um filme e descubra onde aparecem **diretor** e **duração**.
6. Crie `buscar_filmes(titulo)` e `detalhar_filme(id)` no `app.py`, com `timeout` e tratamento de erro iguais aos da [Aula 10](aula-10-tratar-casos-feios.md).
7. Monte a tabela de tradução de filmes:

| Campo do catálogo | Origem no TMDB |
|---|---|
| Título | resultado da busca |
| Ano | data de lançamento (somente o ano) |
| Capa | caminho da imagem + endereço base de imagens do TMDB |
| Sinopse | resultado da busca ou do detalhe |
| Diretor | **pedido de detalhe** |
| Duração | **pedido de detalhe** |
| Gêneros | lista de gêneros (códigos convertidos em nomes) |

8. Faça o tipo escolhido no formulário ("Livro" ou "Filme") decidir qual função de busca o Python chama. **A tela de sugestões e o pré-preenchimento continuam os mesmos.**
9. Ao escolher uma sugestão de filme, chame `detalhar_filme` para completar diretor e duração antes de abrir `formulario.html` — sempre deixando tudo editável e **sem salvar ainda**.
10. Acrescente no rodapé o crédito exigido: *"Este produto usa a API do TMDB, mas não é endossado nem certificado pelo TMDB."* E a menção à Open Library.

## Exemplo mínimo ilustrativo

```python
import os

CHAVE_TMDB = os.environ.get("TMDB_API_KEY")

def buscar_filmes(titulo):
    if not CHAVE_TMDB:
        return []
    resposta = requests.get(
        "https://api.themoviedb.org/3/search/movie",
        params={"api_key": CHAVE_TMDB, "query": titulo},
        timeout=5,
    )
    return resposta.json().get("results", [])
```

Mostre o ponto-chave: a chave vem de `os.environ.get(...)`, **não** de um texto escrito no arquivo. Explique que a chave viaja do Python até o TMDB, e nunca do TMDB até o navegador.

## Como testar

- [ ] Buscar "Cidade de Deus" como **Filme** → sugestões reais aparecem na mesma tela de sempre
- [ ] Escolher um filme → formulário abre com diretor e duração vindos do pedido de detalhe
- [ ] Corrigir um dado antes de salvar → o valor corrigido é gravado, não o da API
- [ ] Buscar um livro e um filme na **mesma sessão**, alternando entre os dois
- [ ] Procurar a chave no HTML da página e na barra de endereço: **não aparece em nenhum lugar**
- [ ] Conferir o rodapé: créditos do TMDB e da Open Library visíveis
- [ ] Sem chave configurada (ou sem internet): aviso claro e cadastro manual funcionando

## ✅ Critério de "pronto"

A mesma interface atende livros e filmes, a chave está protegida no servidor, o padrão busca + detalhe funciona e os créditos estão no rodapé.

## 🔁 Plano B se travar

Mantenha **filmes manuais** (o formulário já cadastra filmes desde a [Aula 4](aula-04-formulario-e-salvamento.md)) e siga para a [Aula 14](aula-14-teste-final-e-publicacao.md). Livros automatizados já entregam a proposta do projeto. Voltar aos filmes depois é só acrescentar uma função nova, sem refazer nada.

## ✏️ Exercício

Adicione ao rodapé um aviso discreto: *"Nem todos os títulos estão disponíveis nas APIs. Se não encontrar, use o cadastro manual."*

## Erros comuns

| Erro | O que significa | Como resolver |
|---|---|---|
| `401 Unauthorized` | Chave inválida ou não enviada | Conferir o `.env` e o nome da variável |
| Chave aparece no endereço do navegador | A chamada foi montada no HTML em vez de no Python | Mover a chamada para `app.py` |
| `.env` foi parar no GitHub | `.gitignore` não protegeu o arquivo | Remover do histórico e **gerar uma nova chave** no TMDB |
| Diretor vem vazio | Só foi feita a busca, faltou o pedido de detalhe | Chamar a rota de detalhe com o identificador do filme |
| Gêneros aparecem como números | A API devolve códigos | Traduzir códigos para nomes com um dicionário simples |

## Próxima aula

[Aula 14 — Teste final, documentação e publicação](aula-14-teste-final-e-publicacao.md)
