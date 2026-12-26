# Aula 9 — "A API sugere, o usuário decide"

> Parte do curso: [Guia do professor](../../agents.md) · [Aula anterior](aula-08-sugestoes-legiveis.md)
> **Duração:** 90 min · **Arquivos:** `app.py`, `templates/sugestoes.html`, `templates/formulario.html` · **Aula seguinte:** [Aula 10 — Tratar os casos feios](aula-10-tratar-casos-feios.md)

## Objetivo

Fechar o **coração da Ideia 5**: escolher uma sugestão, pré-preencher o formulário com os dados da API, conferir/corrigir e **só então** salvar.

## A regra mais importante do projeto

A API **erra**, repete edições e confunde livros de título parecido. Por isso:

> **A API sugere, o usuário decide. Nada é salvo automaticamente.**

O fluxo completo, na tela:

```text
1. Digitar só o título → clicar "Buscar dados"
2. Ver uma lista de sugestões (nada foi salvo ainda)
3. Clicar em "Usar estes dados" na sugestão certa
4. O formulário abre JÁ PREENCHIDO com título, autor, ano e capa
5. A aluna confere, corrige o que quiser e completa nota / status / comentário
6. Clicar em "Salvar" → agora sim o item entra no catalogo.json
```

**Analogia:** a API é o **fornecedor que manda a ficha de amostra**; a aluna é quem **revisa, assina e arquiva**. O atendente nunca arquiva sozinho.

## Conceitos novos

| Conceito | Explicação |
|---|---|
| Identificador da sugestão | O valor que diz ao Python *qual* sugestão a aluna escolheu |
| Estado entre páginas | Guardar a escolha enquanto se navega da lista de sugestões para o formulário |
| Formulário pré-preenchido | HTML com `value="{{ titulo }}"` e `<option selected>` vindos do Python |
| Campos editáveis | Tudo continua podendo ser mudado antes do salvamento |
| Campos pessoais | Nota, status e comentário: nunca vêm da API e nunca são sobrescritos por ela |

## Onde vamos mexer

- `templates/sugestoes.html`: cada card ganha um botão/link "Usar estes dados" que envia o identificador da sugestão
- `app.py`: nova rota `/usar-sugestao` que recebe o identificador, recupera os dados e devolve `templates/formulario.html` preenchido; rota `/salvar` continua a mesma da [Aula 4](aula-04-formulario-e-salvamento.md)
- `templates/formulario.html`: formulário de cadastro/edição com valores iniciais

## Passo a passo

1. Guarde as sugestões da busca numa estrutura que permita recuperar uma depois pelo identificador (por exemplo, um dicionário na memória do servidor indexado pelo `key` do documento, ou o próprio `key` enviado de volta na URL).
2. Em `sugestoes.html`, coloque em cada card um formulário pequeno (ou link) com o identificador daquela sugestão e o texto **"Usar estes dados"**, apontando para `/usar-sugestao`.
3. Crie a rota `/usar-sugestao`: recebe o identificador, busca os dados correspondentes e chama `render_template("formulario.html", sugestao=dados)`.
4. Em `formulario.html`, preencha os atributos `value` dos campos com os valores recebidos e marque a opção correta do `<select>` de tipo.
5. Deixe **nota, status e comentário vazios** (ou com os padrões da aluna) — esses são pessoais.
6. O botão "Salvar" desse formulário continua apontando para `/salvar`, que já grava no `catalogo.json` (Aula 4).
7. Ofereça também um link **"Cadastrar manualmente"** na tela de sugestões, para o caso de nenhuma servir.

## Exemplo mínimo ilustrativo (no template)

```html
<input id="titulo" name="titulo" type="text" value="{{ sugestao.titulo }}">
<input id="ano" name="ano" type="number" value="{{ sugestao.ano }}">
```

Explique: *"O `value` é o valor que já vem escrito dentro do campo quando a página abre. A aluna pode apagar, mudar ou deixar como está — o campo continua editável."*

> **Professor:** mostre na prática que `/usar-sugestao` **não mexe no `catalogo.json`**. Abra o arquivo antes e depois de clicar em "Usar estes dados": continua igual. Só muda depois do "Salvar".

## Como testar (o teste mais importante do projeto)

1. [ ] Buscar "Dom Casmurro" → abrir `catalogo.json`: **nada foi gravado**
2. [ ] Clicar em "Usar estes dados" na sugestão de Machado de Assis → formulário aberto com título, autor, ano e capa preenchidos
3. [ ] **Mudar o ano** antes de salvar (ex.: de 1899 para 1900), preencher nota 5 e status "Concluído"
4. [ ] Clicar em Salvar → abrir `catalogo.json`: o registro tem o **ano corrigido (1900)**, a nota e o status, não o valor original da API
5. [ ] Voltar à estante: o card do livro aparece com a capa e a nota
6. [ ] Tentar o mesmo fluxo clicando em "Cadastrar manualmente": funciona sem nenhuma chamada à API

## ✅ Critério de "pronto"

O fluxo **digitar título → escolher sugestão → conferir/corrigir → salvar** completa, e você prova abrindo o `catalogo.json` que nada foi salvo antes da confirmação.

## 🔁 Plano B se travar

Pré-preencha só **título, autor e ano**. Capa e os demais campos ficam manuais nesta versão e entram na sessão seguinte.

## ✏️ Exercício

Acrescente uma linha no topo do formulário pré-preenchido: *"Dados sugeridos pela Open Library — confira antes de salvar."* Isso reforça a regra do projeto para quem usar o app.

## Erros comuns

| Erro | O que significa | Como resolver |
|---|---|---|
| Sugestão errada abre ao escolher | Identificador trocado entre os cards | Conferir qual `key` cada botão envia |
| Ao salvar, ano volta ao da API | O formulário não está enviando o campo editado | Conferir `name` e `value` no `formulario.html` |
| Campos pessoais somem | O template sobrescreveu tudo com dados da API | Preencher só os campos vindos da API |
| Salva antes de escolher | A rota de busca está chamando a gravação | Buscar e salvar são rotas separadas |

## Próxima aula

[Aula 10 — Tratar os casos feios e proteger o modo manual](aula-10-tratar-casos-feios.md)
