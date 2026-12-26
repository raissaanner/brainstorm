# Aula 10 — Tratar os casos feios e proteger o modo manual

> Parte do curso: [Guia do professor](../../agents.md) · [Aula anterior](aula-09-api-sugere-usuario-decide.md)
> **Duração:** 90 min · **Arquivos:** `app.py`, `templates/sugestoes.html`, `templates/formulario.html` · **Aula seguinte:** [Aula 11 — Duplicatas](aula-11-duplicatas.md)

## Objetivo

Fazer o programa **falhar com educação**. Um bom programa não é o que nunca dá erro: é o que continua utilizável quando a internet cai, a API não responde ou a capa não existe.

## A regra desta aula

> **A estante e o cadastro manual nunca dependem da API.** Se a busca falhar, a aluna ainda consegue usar todo o resto do catálogo.

## Casos que precisamos cobrir

| Situação | O que a aluna deve ver |
|---|---|
| Nenhum resultado para o título | "Não encontramos nada com esse título. Você pode cadastrar manualmente." |
| Sem internet | "Sem conexão com a internet. Sua estante continua salva; tente de novo ou cadastre manualmente." |
| API demorou ou caiu | "O serviço de busca não respondeu agora. Tente mais tarde ou cadastre manualmente." |
| Muitas buscas seguidas (429) | "Muitas buscas em pouco tempo. Aguarde um instante..." |
| Capa inexistente ou quebrada | Imagem padrão + campo para informar/corrigir o endereço da capa |
| Campo obrigatório vazio no cadastro | Aviso claro, sem perder o que já foi digitado |

## Conceitos novos

| Conceito | Explicação |
|---|---|
| Exceção | Um imprevisto que o Python avisa quando acontece (ex.: falha de conexão) |
| `try / except` | "Tente fazer isto; se der erro, faça aquilo em vez de quebrar" |
| `timeout` | Tempo máximo de espera por uma resposta |
| Modo degradado | Continuar funcionando com menos recursos (aqui: busca fora, modo manual dentro) |
| Validação no servidor | Conferir os dados no Python, mesmo que o formulário tente enviar algo inválido |

> **Nota honesta sobre capas sem JavaScript:** sem JS no navegador, não dá para detectar automaticamente que uma imagem baixou quebrada depois que a página abriu. A solução desta stack é: (1) o Python usa a **capa padrão sempre que a API não informar código de capa**, e (2) o formulário permite **informar ou corrigir o endereço da capa manualmente**. Se a aluna quiser, mais adiante um pouquinho de JavaScript pode tratar imagens que falham ao carregar — mas isso não é necessário agora.

## Onde vamos mexer

- `app.py`: envolver a chamada à API com `try / except`, conferir `status_code` e tempo limite
- `templates/sugestoes.html`: mensagens amigáveis + link "Cadastrar manualmente" sempre visível
- `templates/formulario.html`: campo opcional "Endereço da capa" e avisos de validação

## Passo a passo

1. Na função de busca, use `try / except` em volta da chamada `requests.get(...)`.
2. Defina um `timeout` curto (ex.: 5 segundos).
3. Se der erro de conexão ou de tempo, devolva `sugestoes.html` com uma mensagem amigável e **lista vazia**, sem levantar erro para o navegador.
4. Se a resposta vier com status diferente de `200`, trate separadamente: `429` = muitas buscas; outros = serviço indisponível.
5. Se a lista de documentos vier vazia, mostre "Nenhum resultado encontrado".
6. Em **todos** esses casos, deixe o link/botão **"Cadastrar manualmente"** visível, apontando para o formulário em branco.
7. No cadastro, valide no Python: título obrigatório, nota entre 1 e 5 (quando preenchida), ano numérico razoável.
8. Se a validação falhar, devolva o formulário com a mensagem e com os campos que a aluna já digitado preservados.

## Exemplo mínimo ilustrativo

```python
try:
    resposta = requests.get(url, params={"q": titulo, "limit": 5}, timeout=5)
    resposta.raise_for_status()
    documentos = resposta.json().get("docs", [])
except requests.RequestException:
    return render_template("sugestoes.html", mensagem="Sem conexão ou serviço indisponível.", sugestoes=[])
```

Leia assim: *"Tente chamar a API. Se qualquer coisa der errado na conexão, não quebre: devolva a página de sugestões com uma mensagem gentil e nada selecionado."*

## Como testar (simule os erros de propósito)

- [ ] **Desligue o Wi-Fi** e tente buscar → mensagem clara; depois cadastre um livro manualmente → funciona
- [ ] Digite um título inexistente → "Nenhum resultado encontrado" + link manual
- [ ] Mude o endereço da API de propósito para um inválido → mensagem de serviço indisponível, sem tela de erro do Flask
- [ ] Cadastre com título vazio e com nota `9` → avisos claros, sem apagar o resto do formulário
- [ ] Salve um item sem capa → card aparece com capa padrão

## ✅ Critério de "pronto"

Com o Wi-Fi desligado, você consegue **usar o catálogo inteiro** (listar, filtrar, cadastrar manualmente, editar, excluir), e a busca falha com uma mensagem educada.

## 🔁 Plano B se travar

Priorize só dois casos: **"nenhum resultado"** e **"sem conexão"**. Os demais entram numa sessão de manutenção.

## ✏️ Exercício

Escreva uma mensagem de erro com suas próprias palavras para o caso de "muitas buscas em pouco tempo" e teste-a mudando temporariamente o tratamento do status `429`.

## Erros comuns

| Erro | O que significa | Como resolver |
|---|---|---|
| Página de erro vermelha do Flask | A exceção não foi capturada | Envolver a chamada com `try / except` |
| Aviso aparece mas formulário zera | O template não recebeu os valores digitados | Passar os campos de volta ao `render_template` |
| Programa trava 30 segundos | Falta `timeout` na chamada | Sempre definir tempo limite |
| `raise_for_status()` derruba a página | Status de erro não foi tratado | Capturar `HTTPError` separadamente |

## Próxima aula

[Aula 11 — Duplicatas e consistência da estante](aula-11-duplicatas.md)
