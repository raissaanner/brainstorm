# Aula 0 — Preparar a bancada

> Parte do curso: [Guia do professor](../../agents.md) · [Descrição do projeto](../../README.md)
> **Duração:** 90 min · **Pré-requisito:** nenhum · **Aula seguinte:** [Aula 1 — HTML](aula-01-html-esqueleto-da-estante.md)

## Objetivo

Deixar o computador pronto e, principalmente, **tirar a dúvida fundamental de quem começa: onde o programa é criado**. Ainda não vamos escrever o catálogo.

## Onde o programa vive (decore esta imagem)

| Lugar | O que é | Papel |
|---|---|---|
| **Pasta do projeto** | Pasta no seu computador | Onde ficam **todos os arquivos** do programa |
| **Editor de texto** | VS Code | Onde você **escreve e salva** esses arquivos |
| **Navegador** | Chrome / Edge / Firefox | Onde você **vê o resultado** |
| **Terminal** | Janela de comando do VS Code | Onde você **roda o servidor Python** |
| **API** | Open Library / TMDB, na internet | Fornecedores de dados, **não** é onde se cria o programa |

**Analogia da lanchonete:** a pasta é a cozinha, o VS Code é a bancada onde você escreve as receitas, o navegador é o cliente na mesa, o Python será o atendente e a API é o fornecedor que entrega os ingredientes.

Frase para anotar: **HTML é o que aparece · CSS é como aparece · Python é o que acontece.**

## Conceitos novos

- **Pasta / diretório:** organizador de arquivos. Todo projeto começa com uma pasta só dele.
- **Editor de texto:** programa feito para escrever código (não é o Word: não coloca negrito nem margem, só texto puro).
- **Terminal:** janela onde você digita comandos para o computador em vez de clicar em ícones.
- **Python:** linguagem de programação que vai fazer o papel de servidor e conversar com as APIs.
- **Ambiente virtual:** uma "caixinha" separada para guardar as bibliotecas deste projeto, sem bagunçar o resto do computador.
- **`localhost`:** o seu próprio computador. Quando o servidor rodar, você abrirá um endereço `localhost` no navegador para ver o programa.

## Passo a passo

1. **Instale o VS Code** (gratuito, `code.visualstudio.com`).
2. **Instale o Python 3** (`python.org`), marcando a opção de adicionar ao PATH durante a instalação no Windows.
3. **Crie a pasta do projeto** com um nome simples, sem acentos nem espaços — por exemplo `meu-catalogo` ou use a pasta onde está o `README.md`.
4. No VS Code: **Arquivo → Abrir Pasta** e selecione essa pasta. Agora o nome dela aparece na barra lateral: essa é a raiz do projeto.
5. Crie duas subpastas dentro dela: **`templates`** (vai guardar os arquivos HTML) e **`static`** (vai guardar o CSS).
6. Abra o terminal integrado: menu **Terminal → Novo Terminal**.
7. Confira se o Python está visível digitando o comando de versão do Python. Deve aparecer algo como `Python 3.12.x`.
8. Crie e ative o ambiente virtual (o professor passa o comando exato do sistema da aluna: Windows usa `python -m venv .venv` e depois a ativação; Linux/Mac usa `python3 -m venv .venv` e `source .venv/bin/activate`).
9. Quando o ambiente estiver ativo, o nome `.venv` aparece entre parênteses no início da linha do terminal. Esse é o sinal de que está certo.
10. Crie um arquivo `notas.txt` na raiz para registrar o que aprende a cada aula.

## Teste

- Digitar o comando de versão do Python e ver a versão aparecer.
- Criar um arquivo de teste na pasta, salvar (`Ctrl+S`) e confirmar que ele aparece na lista de arquivos do VS Code.
- Fechar e reabrir o VS Code: a pasta continua lá, com os arquivos salvos.

## ✅ Critério de "pronto"

Você consegue: abrir a pasta no VS Code, abrir o terminal nessa mesma pasta, ver a versão do Python, saber onde vão parar `app.py`, `templates/` e `static/`, e explicar com as próprias palavras que **a API não é onde se cria o programa**.

## 🔁 Plano B se travar

Se a criação do ambiente virtual der erro, continue sem ele por enquanto, usando o Python instalado. A configuração do ambiente fica para a [Aula 12](aula-12-organizacao-e-boas-praticas.md). Não deixe isso impedir o começo.

## ✏️ Exercício

No `notas.txt`, escreva com suas palavras:

- Onde ficam os arquivos do programa?
- O que o navegador faz?
- O que a API faz?
- O que significa a frase *"HTML é o que aparece, CSS é como aparece, Python é o que acontece"*?

## Erros comuns

| O que aparece | O que significa | Como resolver |
|---|---|---|
| `'python' não é reconhecido` | O Python não foi adicionado ao PATH | Reinstalar marcando "Add Python to PATH" |
| Arquivo sumiu | Foi criado fora da pasta do projeto | Conferir o nome da pasta no topo do VS Code |
| Pasta `templates` dentro de `templates` | Clicou em "Nova Pasta" com a subpasta selecionada | Selecionar a **raiz** antes de criar a próxima pasta |
| Terminal abre em outro lugar | O terminal foi aberto fora do projeto | **Terminal → Novo Terminal** com a pasta aberta no VS Code |

## Próxima aula

[Aula 1 — HTML: o esqueleto da estante](aula-01-html-esqueleto-da-estante.md)
