# Meu Catálogo de Livros e Filmes

> **Status:** em planejamento / em construção

## Descrição do projeto

Projeto de nível iniciante/moderado para catalogar **livros e filmes** com **busca automática de dados por título**.

Em vez de digitar título, autor, ano e capa manualmente, você digita **só o título** e o sistema busca os dados automaticamente e preenche o formulário para você conferir antes de salvar:

- **Livros:** [Open Library](https://openlibrary.org/developers/api) — gratuita, **sem chave**
- **Filmes:** [TMDB](https://www.themoviedb.org/documentation/api) — gratuita, **com chave**

A regra central do projeto: **a API sugere, o usuário decide**. Os resultados aparecem como uma lista de sugestões; nenhum item é salvo sem a confirmação e a revisão de quem usa o catálogo. O cadastro manual continua sempre disponível como plano B.

## Objetivo

Aprender, na prática, a integrar uma aplicação web com APIs externas: ler respostas JSON, traduzir campos de fontes diferentes para um mesmo modelo de dados, proteger chaves de API e tratar falhas sem quebrar a experiência do usuário.

## Tecnologias

| Camada | Tecnologia | Papel no projeto |
|---|---|---|
| Páginas e formulários | **HTML** | Estrutura da interface: formulário de busca, lista de sugestões, estante |
| Aparência | **CSS** | Layout, cards de capa, filtros, responsividade para celular |
| Lógica e integração | **Python** | Servidor, chamadas às APIs, validação, persistência dos dados |

**Por que Python + HTML + CSS?** Todo o processamento acontece no servidor Python: o navegador envia o título digitado num formulário HTML e recebe de volta a página já pronta com as sugestões. Assim, o essencial funciona **sem precisar de JavaScript** no início, e a chave do TMDB nunca chega ao navegador.

## Como funciona a integração

```text
Você digita o título no formulário HTML
        │
        ▼
Servidor Python (o "porteiro")
        ├── Livro ──► Open Library (sem chave) ──► título, autor, ano, capa
        └── Filme ──► TMDB (com chave guardada no servidor)
                         ├── busca: título, ano, sinopse, capa
                         └── detalhe: diretor, duração, gêneros
        │
        ▼
Lista de sugestões na tela ──► você escolhe e confere ──► salva no catálogo
```

O servidor Python existe também por dois motivos técnicos:

1. **Segurança:** a chave da API do TMDB fica no servidor (em variável de ambiente), nunca no HTML nem no endereço visível ao visitante.
2. **Compatibilidade:** algumas APIs não autorizam chamadas diretas do navegador (CORS); o servidor contorna isso fazendo a chamada por você.

## Funcionalidades planejadas

### Essenciais (primeira versão)
- [ ] Cadastrar, listar, editar e excluir livros e filmes
- [ ] Buscar sugestões por título na Open Library (livros)
- [ ] Escolher uma sugestão e pré-preencher o formulário, deixando tudo editável
- [ ] Salvar nota pessoal, status (quero ler/ver, em andamento, concluído, abandonado) e comentário
- [ ] Filtrar por tipo, gênero e status; buscar no próprio catálogo
- [ ] Capa padrão quando a imagem da API não existir ou falhar

### Segunda versão
- [ ] Busca de filmes no TMDB (busca + pedido de detalhe para diretor e duração)
- [ ] Aviso de duplicata antes de salvar um item que já está na estante
- [ ] Mensagens claras para "nenhum resultado", "sem internet" e "API indisponível"
- [ ] Exportar e importar a estante em arquivo

### Futuro
- [ ] Botão "Atualizar dados da internet" em itens já cadastrados
- [ ] Cache das buscas para reduzir requisições
- [ ] Estatísticas simples (totais, gêneros favoritos, nota média)
- [ ] Publicação da aplicação

## Estrutura de pastas prevista

```text
.
├── README.md
├── app.py                 # servidor Python: páginas, rotas e chamadas às APIs
├── requirements.txt       # dependências do Python
├── .env                   # chave do TMDB (nunca enviada ao Git)
├── .gitignore             # ignora .env e arquivos temporários
├── catalogo.json          # dados salvos do catálogo (ou banco SQLite)
├── templates/             # páginas HTML
│   ├── index.html         # estante e filtros
│   ├── formulario.html    # cadastro/edição + busca de sugestões
│   └── sugestoes.html     # lista de resultados das APIs
└── static/
    └── estilo.css         # estilos da interface
```

## Pré-requisitos

- **Python 3** instalado
- **Open Library:** não exige cadastro nem chave
- **TMDB (opcional, para filmes):** conta gratuita e uma chave de API obtida no painel da conta

## Como executar (passos previstos, quando o código estiver pronto)

1. Criar e ativar um ambiente virtual do Python na pasta do projeto.
2. Instalar as dependências listadas em `requirements.txt`.
3. Copiar o modelo de configuração para `.env` e preencher a chave do TMDB **somente se** for usar a busca de filmes.
4. Iniciar o servidor Python e abrir o endereço local indicado no terminal no navegador.

> A chave do TMDB deve ficar apenas no `.env`, e o `.env` deve constar no `.gitignore`. Nunca publicar a chave no repositório.

## Atribuição e créditos

Os dados de livros são fornecidos pela **Open Library**. Os dados de filmes são fornecidos pela **TMDB**: este produto usa a API do TMDB, mas não é endossado nem certificado pelo TMDB.

A interface deve exibir esses créditos de forma visível (por exemplo, no rodapé), conforme as condições de uso de cada serviço.

## Limitações conhecidas

- A Open Library pode retornar várias edições do mesmo livro e campos de sinopse vazios; o projeto prevê agrupamento e revisão manual.
- Nem todo título (especialmente obras brasileiras antigas ou independentes) está disponível nas APIs; o cadastro manual cobre esses casos.
- A busca de filmes depende de chave válida e do limite de requisições do TMDB.
