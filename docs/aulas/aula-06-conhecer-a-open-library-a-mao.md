# Aula 6 — Conhecer a Open Library à mão (antes de programar)

> Parte do curso: [Guia do professor](../../agents.md) · [Aula anterior](aula-05-listar-filtrar-buscar.md)
> **Duração:** 90 min · **Nenhum arquivo do projeto é alterado** · **Aula seguinte:** [Aula 7 — Primeiro pedido em Python](aula-07-primeiro-pedido-em-python.md)

## Objetivo

**Entender a resposta da API com os próprios olhos**, antes de ensinar o Python a chamá-la. Esta aula acontece no navegador e no caderno — **não** no `app.py`.

> Professor: reforce que esta é a mesma dúvida que a aluna teve no início (*"onde eu crio o programa?"*). API e ferramentas de teste são **pesquisa**, não são onde o programa é escrito. O fluxo é: estudar o balcão → voltar ao editor → acrescentar a busca.

## O que é uma API?

Uma API é um **balcão de atendimento de outro site**. Você faz um pedido num formato combinado (um endereço com o título desejado) e recebe de volta uma "ficha" com os dados.

- **Requisição:** o pedido que você envia
- **Resposta:** a ficha que volta, em formato **JSON**
- **Parâmetro:** o que você informa no pedido, por exemplo o título
- **JSON:** texto organizado em pares `nome: valor`, com listas dentro de listas

**Analogia:** você não entra na livraria nem faz login: entrega um bilhete com o título no balcão e recebe a ficha catalográfica de volta.

**Por que a Open Library primeiro?** Porque é gratuita, não exige cadastro e **não pede chave**. A aluna consegue testar tudo no navegador, sem segredo e sem erro de permissão. Os filmes (TMDB) ficam para a [Aula 13](aula-13-filmes-com-tmdb.md).

## Passo a passo

1. Abra a documentação da **Open Library Search API** e procure como se faz uma busca por título (o parâmetro de busca e o endereço do serviço).
2. Monte um pedido para **"Dom Casmurro"** e abra o resultado numa aba do navegador.
3. Instale uma extensão formatadora de JSON ou use o **Hoppscotch** (gratuito, no navegador) para conseguir ler os campos com recuos e hierarquia.
4. Repita a busca para **mais dois títulos**: um com acento (ex.: "Ação" ou "Coração"), um famoso com várias edições (ex.: "1984") e um **inexistente** ("zzzz nenhum livro assim").
5. No caderno, responda para cada livro:
   - Onde está o **título**?
   - Onde está o **autor**? (É um texto direto ou uma **lista** de autores?)
   - Onde está o **ano**? (Há ano da obra e ano desta edição — são diferentes?)
   - Onde está o **código da capa**? (A imagem não vem pronta: vem um código que serve para montar o endereço da capa no serviço de imagens da Open Library.)
   - Quais campos **não vieram** ou vieram vazios?
6. Monte a **tabela de tradução**, que vai guiar o código das aulas seguintes.

## Tabela de tradução (modelo para copiar e completar)

| Campo do meu catálogo | De onde vem na resposta | Cuidado |
|---|---|---|
| Título | título do documento | Pode trazer subtítulo junto |
| Autor | lista de autores → primeiro nome | É uma **lista**, não um texto direto |
| Ano | primeiro ano de publicação | Pode faltar; não confundir com ano da edição |
| Capa | código da capa → serviço de capas | Pode não existir; usar capa padrão |
| Gênero | lista de assuntos | Pode ser ruidosa ou vir vazia |
| Sinopse | descrição | Frequentemente vazia na busca |
| Título, nota, status, comentário | **não vêm da API** | Continuam sendo preenchidos pela usuária |

## Exemplo prático de leitura

Ao abrir a resposta de "Dom Casmurro", procure o bloco de **documentos** (a lista de resultados). Dentro do primeiro documento, identifique: o campo de título, a lista de autores com "Machado de Assis", o ano e o código de capa. Se o código existir, monte o endereço da imagem no serviço de capas e abra numa aba: a capa aparece? Se não houver código, anote *"sem capa neste registro"*.

Isso é tudo o que o Python vai fazer depois: repetir, automaticamente, o que você acabou de fazer à mão.

## Como testar

- Consegue apontar, no JSON dos 3 livros, onde fica cada informação da tabela?
- No título inexistente, o que a resposta mostra? (Uma lista vazia de documentos — importante para a [Aula 10](aula-10-tratar-casos-feios.md).)
- Conseguiu abrir pelo menos uma capa usando o código de capa?

## ✅ Critério de "pronto"

A tabela de tradução está preenchida no caderno e você explica sem hesitar que **a resposta é uma ficha aninhada** (listas dentro de dicionários), não uma lista plana de títulos.

## 🔁 Plano B se travar

Comece mapeando só **quatro campos**: título, autor, ano e capa. Use um título muito famoso ("Harry Potter", "1984") e o Hoppscotch para ler a resposta formatada.

## ✏️ Exercício

Escolha um livro brasileiro do seu catálogo e tente encontrá-lo na API. Anote se achou, se a capa existe e se o autor veio correto. Esse resultado mostra por que o **modo manual** continua importante.

## Erros comuns

| O que acontece | O que significa | Como resolver |
|---|---|---|
| Texto gigante e ilegível | JSON sem formatação | Usar extensão formatadora ou Hoppscotch |
| Não acha o autor como texto | Autor está dentro de uma lista | Abrir a lista e pegar o primeiro item |
| Capa não abre | Código de capa inexistente ou endereço montado errado | Conferir o serviço de capas e testar outro código |
| Mesmo livro aparece várias vezes | Cada edição é um documento diferente | Anotar o problema para resolver na [Aula 8](aula-08-sugestoes-legiveis.md) |

## Próxima aula

[Aula 7 — O primeiro pedido em Python](aula-07-primeiro-pedido-em-python.md)
