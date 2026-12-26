# Aula 12 — Organização e boas práticas

> Parte do curso: [Guia do professor](../../agents.md) · [Aula anterior](aula-11-duplicatas.md)
> **Duração:** 90 min · **Arquivos:** `requirements.txt`, `.gitignore`, `.env`, `README.md` · **Aula seguinte:** [Aula 13 — Filmes com TMDB](aula-13-filmes-com-tmdb.md)

## Objetivo

Arrumar a "cozinha" antes de receber a chave do TMDB: registrar dependências, proteger segredos, organizar o histórico e atualizar a documentação com o que já foi construído.

## Por que esta aula vem antes dos filmes?

Na [Aula 13](aula-13-filmes-com-tmdb.md) você vai guardar uma **chave de API** do TMDB. Antes disso, o projeto precisa ter um lugar seguro para ela (`.env`) e uma tranca para impedir que ela vá parar no GitHub (`.gitignore`).

**Analogia:** antes de guardar o crachá no bolso, você confere se o bolso tem fecho.

## Conceitos novos

| Conceito | Explicação |
|---|---|
| `requirements.txt` | Lista das bibliotecas Python que o projeto usa, para outra pessoa (ou a hospedagem) instalar tudo |
| `.gitignore` | Lista de arquivos/pastas que o Git **ignora** e nunca publica |
| `.env` | Arquivo local de configuração, usado para guardar segredos e valores que mudam de máquina |
| Variável de ambiente | Valor que o sistema entrega ao programa de fora do código |
| Commit | Uma "fotografia" salva do projeto no histórico do Git |
| Separação de responsabilidades | `app.py` cuida da lógica; `templates/` do conteúdo; `static/` da aparência |

## Onde vamos mexer

- `requirements.txt` (criar/atualizar)
- `.gitignore` (criar)
- `.env` (criar modelo, sem chave ainda — ou com a chave do TMDB se a aluna já solicitou)
- `README.md` (atualizar o que já está pronto)

## Passo a passo

1. Gere o `requirements.txt` a partir do ambiente virtual, listando **Flask** e **requests** (as duas bibliotecas usadas até aqui).
2. Crie `.gitignore` incluindo pelo menos: `.venv/`, `__pycache__/`, `.env`, `catalogo.json` (opcional: se a estante for dados pessoais, não publicar) e arquivos temporários do editor.
3. Crie um arquivo de modelo de configuração (por exemplo `.env.exemplo`) explicando qual variável será preenchida na Aula 13, **sem colocar valor real de chave**.
4. No `app.py`, acostume o código a ler configurações do ambiente em vez de deixar valores fixos (por exemplo o modo `debug` e, depois, a chave do TMDB).
5. Faça o primeiro commit com uma mensagem clara: *"Catálogo com busca automática de livros pela Open Library"*.
6. Atualize o `README.md`: marque como concluídos os itens que já funcionam e mantenha como planejados os que ainda não existem.

## Exemplo mínimo ilustrativo (de `.gitignore`)

```text
.venv/
__pycache__/
.env
catalogo.json
```

Explique cada linha: ambiente virtual (pesado e específico da máquina), arquivos compilados do Python, arquivo de segredos e a caderneta pessoal da estante.

## Como testar

- [ ] Apagar `.venv` temporariamente? **Não apague** — só confirme que o Git não lista `.venv/` nem `.env` como arquivos a publicar.
- [ ] Rodar o servidor depois das mudanças: tudo continua funcionando igual?
- [ ] Conferir o `README.md`: ele descreve **exatamente** o que o programa faz hoje, sem prometer filmes automatizados antes da Aula 13?

## ✅ Critério de "pronto"

A aluna consegue explicar: o que vai no `requirements.txt`, por que o `.env` entra no `.gitignore`, e qual é a diferença entre commitar o código e publicar a estante pessoal.

## 🔁 Plano B se travar

Se nunca usou Git antes, comece só com `requirements.txt` e `.gitignore`; o primeiro commit pode ser feito com a ajuda do professor ou pelo botão de controle de versão do VS Code, sem decorar comandos.

## ✏️ Exercício

Adicione ao `README.md` uma seção curta "Como rodar na minha máquina" com os passos que você realmente executou da Aula 0 até aqui, escritos com suas palavras.

## Erros comuns

| Erro | O que significa | Como resolver |
|---|---|---|
| `.env` aparece no GitHub | Foi commitado antes de criar `.gitignore` | Criar `.gitignore`, remover do histórico e **trocar a chave** se ela chegou a vazar |
| `requirements.txt` incompleto | Biblioteca instalada manualmente não foi anotada | Gerar de novo a partir do ambiente virtual |
| Arquivo público demais | `catalogo.json` com dados pessoais foi versionado | Adicionar ao `.gitignore` |
| README promete função inexistente | Texto copiado do planejamento sem atualizar | Revisar e marcar só o que já funciona |

## Próxima aula

[Aula 13 — Filmes com TMDB: o porteiro e o busca + detalhe](aula-13-filmes-com-tmdb.md)
