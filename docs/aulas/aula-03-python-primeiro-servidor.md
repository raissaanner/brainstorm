# Aula 3 — Python: o primeiro servidor

> Parte do curso: [Guia do professor](../../agents.md) · [Aula anterior](aula-02-css-aparencia.md)
> **Duração:** 90 min · **Arquivo:** `app.py` · **Aula seguinte:** [Aula 4 — Formulário e salvamento](aula-04-formulario-e-salvamento.md)

## Objetivo

Fazer o Python **entregar a página** no navegador. A partir desta aula, o programa deixa de ser um arquivo parado e passa a ser uma aplicação rodando no seu computador.

## O que é um servidor?

Até agora você abria o HTML com duplo clique: o navegador lia o arquivo direto da pasta. Agora entra o **atendente**.

O **servidor** é um programa Python que fica "ouvindo" o computador. Quando você abre um endereço no navegador, ele recebe o pedido, escolhe a página certa e devolve o HTML pronto.

**Analogia da lanchonete:** o navegador é o cliente, o Python é o atendente, o endereço (`localhost`) é o balcão, e as páginas HTML são os pratos que ele entrega.

**Mudança importante de hábito:** depois desta aula, **não abra mais o HTML com duplo clique**. Quem entrega a página agora é o servidor Python.

## Conceitos novos

| Conceito | Explicação |
|---|---|
| Servidor | Programa que escuta pedidos e devolve respostas |
| `localhost` | O seu próprio computador; o endereço local costuma ser `http://127.0.0.1:5000` |
| Rota | Endereço que o servidor reconhece, como `/` (página inicial) ou `/salvar` |
| Função | Bloco de instruções com nome, que executa quando a rota é chamada |
| Template | Arquivo HTML que o Python lê e devolve, podendo preencher espaços com dados |
| `render_template` | Função do Flask que pega um arquivo em `templates/` e o devolve ao navegador |
| Flask | Biblioteca Python leve para criar servidores web — ideal para quem está começando |
| `debug=True` | Modo que recarrega o servidor automaticamente quando você salva uma alteração e mostra erros com detalhe |

## Onde vamos mexer

- `app.py` (novo arquivo na raiz)
- `requirements.txt` (anotar a dependência, rascunho)

## Passo a passo

1. Com o ambiente virtual ativado (ou com o Python principal, se estiver no Plano B da Aula 0), instale o **Flask**.
2. Crie `app.py` na raiz do projeto.
3. Importe o Flask e crie a aplicação.
4. Crie **uma única rota** `/` que devolve `templates/index.html`.
5. No fim do arquivo, faça o servidor rodar com `debug=True`.
6. No terminal, rode o `app.py`. Você deve ver uma mensagem com o endereço local (normalmente `127.0.0.1:5000`).
7. Abra esse endereço no navegador. A página da Aula 1 e 2 deve aparecer, agora servida pelo Python.

## Exemplo mínimo ilustrativo

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route("/")
def pagina_inicial():
    return render_template("index.html")

if __name__ == "__main__":
    app.run(debug=True)
```

Leia em voz alta, linha por linha:
- `from flask import ...` → "pegue as ferramentas do Flask"
- `app = Flask(__name__)` → "crie o atendente"
- `@app.route("/")` → "quando alguém pedir o endereço `/`..."
- `def pagina_inicial():` → "...execute esta função..."
- `return render_template("index.html")` → "...e devolva a página `index.html`"
- `app.run(debug=True)` → "fique de prontidão, e me avise quando eu salvar algo"

> **Atenção ao `templates/`:** o Flask procura HTML **dentro da pasta `templates`**. Se o arquivo estiver solto na raiz, ele não o encontra.

## Como testar

1. Rodar o servidor e abrir o endereço local: a página aparece com o CSS aplicado?
2. Mudar o `<h1>` no `index.html`, salvar, recarregar o navegador: a mudança aparece sem reiniciar o servidor (graças ao `debug=True`)?
3. Apertar `Ctrl+C` no terminal: o servidor para e o navegador mostra que não consegue conectar. Isso confirma que era o Python quem servia a página.
4. Rodar de novo e conferir que volta a funcionar.

## ✅ Critério de "pronto"

Você consegue ligar, desligar e religar o servidor sozinha, abrir `localhost` no navegador e explicar: *"O Flask recebe o pedido e devolve o template"*.

## 🔁 Plano B se travar

Se a instalação do Flask falhar, confirme: (1) o ambiente virtual está ativado? (2) o terminal está na pasta do projeto? (3) a conexão com a internet está ativa? Reinstale a biblioteca com calma antes de avançar.

## ✏️ Exercício

1. Crie uma segunda rota `/sobre` que devolve uma página simples `templates/sobre.html` falando sobre o seu catálogo.
2. Acesse os dois endereços no navegador e confirme que cada um mostra uma página diferente.

## Erros comuns

| Erro no terminal / navegador | O que significa | Como resolver |
|---|---|---|
| `ModuleNotFoundError: No module named 'flask'` | Flask não está instalado neste ambiente | Ativar o `.venv` e instalar o Flask |
| `TemplateNotFound: index.html` | O arquivo não está em `templates/` | Mover para `templates/index.html` |
| `Address already in use` | Já existe um servidor rodando nessa porta | Parar o outro com `Ctrl+C` ou usar outra porta |
| Página não carrega depois de parar o terminal | O servidor foi desligado | Rodar `python app.py` novamente |

## Próxima aula

[Aula 4 — O formulário conversa com o Python](aula-04-formulario-e-salvamento.md)
