# Aula 14 — Teste final, documentação e publicação

> Parte do curso: [Guia do professor](../../agents.md) · [Aula anterior](aula-13-filmes-com-tmdb.md)
> **Duração:** 90 min · **Arquivos:** `README.md`, projeto publicado · **Aula seguinte:** [Aula 15 — Melhorias opcionais](aula-15-melhorias-opcionais.md)

## Objetivo

Conferir o projeto inteiro com um checklist, deixar o `README.md` verdadeiro e colocá-lo no ar para outra pessoa usar.

## O que é publicar?

Até aqui o programa vive **no seu computador**: você roda `python app.py` e abre `localhost`. Publicar é colocar esses mesmos arquivos num **servidor na internet**, para que qualquer pessoa abra um link sem ter o Python instalado.

**Analogia:** a cozinha era a sua casa; agora você aluga um balcão num shopping. Os ingredientes (arquivos) são os mesmos, mas o endereço muda e o crachá do TMDB passa a ser guardado no painel da hospedagem, em vez do seu `.env` local.

> **Atenção aos dados:** se `catalogo.json` contém sua estante pessoal e comentários, decida antes se ele vai ou não para a publicação (o `.gitignore` da [Aula 12](aula-12-organizacao-e-boas-praticas.md) já cuida disso). Uma versão pública costuma começar com estante vazia.

## Checklist final de aceitação

Rodar **todos** os itens antes de publicar:

**Catálogo**
- [ ] Cadastrar, listar, editar e excluir funcionam
- [ ] Os dados sobrevivem ao parar e reiniciar o servidor
- [ ] Filtros combinados e busca sem acentos funcionam
- [ ] Validação barra título vazio, nota fora de 1–5 e ano inválido

**Integração com a Open Library**
- [ ] Buscar um título traz sugestões reais
- [ ] Escolher uma sugestão pré-preenche o formulário **sem salvar antes da confirmação**
- [ ] É possível corrigir qualquer campo antes de salvar
- [ ] Livro sem capa, sem sinopse ou sem autor não gera erro
- [ ] Nenhum resultado, sem internet e API fora do ar mostram mensagem clara
- [ ] Duplicatas são avisadas antes de salvar
- [ ] O modo manual continua funcionando

**Interface e segurança**
- [ ] Layout legível no celular e no computador
- [ ] Capa padrão aparece quando não há imagem
- [ ] (Se houver filmes) chave do TMDB ausente do HTML e do endereço
- [ ] Créditos do TMDB e da Open Library visíveis no rodapé
- [ ] `.env` não está no repositório

## Passo a passo

1. **Rode o checklist acima** do começo ao fim, sem pular. Anote o que falhar e corrija antes de seguir.
2. **Finalize o `README.md`:**
   - o que o projeto faz (com a descrição da Ideia 5)
   - tecnologias usadas (Python, HTML, CSS)
   - pré-requisitos e passos reais para rodar na máquina
   - como configurar a chave do TMDB, **se** a aluna usou filmes
   - funcionalidades já concluídas vs. planejadas
   - créditos obrigatórios
3. **Escolha uma hospedagem compatível com Python** (por exemplo Render, Railway ou PythonAnywhere). Serviços de página estática, como GitHub Pages, **não rodam Python** — essa é uma armadilha comum.
4. **Envie o código** (sem `.env`, sem `.venv`, sem `catalogo.json` se for pessoal) para o repositório e conecte à hospedagem.
5. **Configure as variáveis de ambiente** no painel da hospedagem (a chave do TMDB, se usada) — nunca no código.
6. **Configure o arquivo de dependências** para a hospedagem instalar Flask e requests; ela também precisa saber qual comando inicia o servidor Python.
7. **Abra o link público** no celular e no computador e repita 3 testes reais: buscar um livro, escolher uma sugestão, salvar.

## Como testar

- [ ] O link abre sem `localhost`
- [ ] Uma busca real funciona na versão publicada
- [ ] Salvar funciona e o item aparece na estante
- [ ] A chave do TMDB não aparece ao "ver código-fonte" da página
- [ ] O `README.md` corresponde ao que o link realmente faz

## ✅ Critério de "pronto"

Outra pessoa abre o link, digita um título, escolhe uma sugestão, confere e salva — **sem precisar pedir ajuda**.

## 🔁 Plano B se travar na publicação

O projeto **local já está pronto e completo**. A publicação é uma tarefa separada: agende uma sessão só para ela, ou apresente o projeto rodando no computador com uma captura de tela no `README.md`. Não deixe a hospedagem atrapalhar a conclusão do aprendizado.

## ✏️ Exercício

Peça para alguém (amiga, colega ou familiar) usar o link publicado por 5 minutos **sem dar instruções**, só observando onde ela hesita. Anote esses pontos: eles viram as melhorias da próxima aula.

## Erros comuns

| Erro | O que significa | Como resolver |
|---|---|---|
| Publicou no GitHub Pages e a página não carrega | GitHub Pages não executa Python | Usar hospedagem para Python (Render, Railway, PythonAnywhere) |
| Funciona local, mas não no ar | Chave ou dependências não configuradas na hospedagem | Conferir variáveis de ambiente e `requirements.txt` no painel |
| `401` só na versão publicada | Chave não foi configurada no painel da hospedagem | Adicionar a variável no painel e reiniciar o serviço |
| Estante pessoal apareceu publicamente | `catalogo.json` foi enviado junto | Adicionar ao `.gitignore`, remover do repositório e recriar vazio no ar |

## Próxima aula

[Aula 15 — Melhorias em ciclos (opcional)](aula-15-melhorias-opcionais.md)
