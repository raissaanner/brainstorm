# Aula 15 — Melhorias em ciclos (opcional)

> Parte do curso: [Guia do professor](../../agents.md) · [Aula anterior](aula-14-teste-final-e-publicacao.md)
> **Duração:** 90 min por melhoria · **Regra:** **uma melhoria por sessão**, nunca duas

## Objetivo

Evoluir o projeto sem perder o que já funciona. A regra é a mesma do início: **uma ideia por vez, com teste e registro ao final.**

> Professor: a aluna decide qual melhoria faz sentido para ela. Não impose o ciclo completo — o projeto já está pronto desde a [Aula 14](aula-14-teste-final-e-publicacao.md).

---

## Ciclo 1 — Botão "Atualizar dados da internet"

**Para que serve:** muitos itens foram cadastrados manualmente antes da integração e estão sem capa ou sem sinopse. Esse botão puxa os dados da API para um item já existente.

**Conceito novo:** reutilizar a função de busca e a tabela de tradução ([Aula 8](aula-08-sugestoes-legiveis.md)) passando o título do item salvo, e **pedir confirmação** antes de sobrescrever qualquer campo pessoal (nota, status, comentário nunca são tocados).

**Teste:** escolher um item sem capa → clicar em Atualizar → conferir que a capa aparece e que nota e comentário continuam iguais.

---

## Ciclo 2 — Cache das buscas

**Para que serve:** evitar repetir a mesma pergunta à API e respeitar o limite de requisições (o erro `429` da [Aula 7](aula-07-primeiro-pedido-em-python.md)).

**Conceito novo:** guardar o resultado de uma busca num arquivo ou dicionário por algum tempo, com uma data de validade. Antes de chamar a API, verificar se já existe uma resposta recente para aquele título normalizado.

**Teste:** buscar o mesmo título duas vezes e conferir que a segunda não faz nova chamada à API (anote o horário ou conte as requisições).

---

## Ciclo 3 — Importar e exportar a estante

**Para que serve:** a aluna não ficar refém de um único computador ou da hospedagem.

**Conceito novo:** baixar `catalogo.json` como arquivo e enviar um arquivo de volta, validando o formato antes de substituir a estante atual (e pedindo confirmação, como na [Aula 11](aula-11-duplicatas.md)).

**Teste:** exportar, apagar um item, importar o arquivo salvo e conferir que o item voltou.

---

## Ciclo 4 — Estatísticas simples

**Para que serve:** dar vida ao catálogo e produzir um painel bonito para o portfólio.

**Conceito novo:** contar itens por tipo, por status e por gênero; calcular a nota média; mostrar o total lido/assistido por ano. Tudo isso percorrendo a mesma lista da estante ([Aula 5](aula-05-listar-filtrar-buscar.md)).

**Teste:** cadastrar itens com notas diferentes e conferir se a média e as contagens batem com os cards.

---

## Ciclo 5 — Recomendações básicas

**Para que serve:** sugerir algo da própria estante com base nos gêneros que a aluna mais avaliou bem.

**Conceito novo:** encontrar o gênero mais frequente entre os itens com nota 4 ou 5 e mostrar títulos concluídos ou não lidos daquele gênero. É uma regra simples, sem inteligência artificial — e serve de base para evoluções futuras.

**Teste:** dar nota 5 a três livros de mesmo gênero e verificar se o painel passa a sugerir títulos daquele gênero.

---

## Roteiro de cada ciclo

1. Escrever no caderno: *"O que muda na tela? O que muda no `app.py`? O que pode quebrar?"*
2. Implementar **só esse ciclo**.
3. Testar o caso bonito **e** o caso feio (dados vazios, arquivo inválido, API fora).
4. Atualizar o `README.md` e fazer um commit.
5. Só então escolher o próximo ciclo.

## ✅ Critério de "pronto" de cada ciclo

O projeto continua passando no **checklist da [Aula 14](aula-14-teste-final-e-publicacao.md)** integralmente, mais o teste específico do ciclo. Se algum item antigo quebrou, corrija antes de avançar.

## Próximos passos possíveis depois dos ciclos

Depois disso, o projeto está maduro para evoluções maiores: múltiplos usuários com login, banco de dados relacional em vez de arquivo JSON (separando autores, diretores e gêneros em tabelas), testes automatizados, ou uma pequena quantidade de JavaScript só para detalhes de interface (como substituir uma imagem que falhou ao carregar).

Volte ao [Guia do professor](../../agents.md) para reconsultar as regras de ensino e os pontos de decisão a qualquer momento.
