# Backend — Recomendador Semântico de Livros

API de leitura do catálogo e de recomendações por similaridade entre livros. O FastAPI recebe as consultas, o SQLite guarda os registros e o NumPy compara vetores que a equipe já exportou do notebook.

- [Interface publicada no GitHub Pages](https://vitorrsan.github.io/recomendador-livros/)
- [API em produção e documentação interativa](https://recomendador-livros-production.up.railway.app/docs)

## 1. Como as peças se conectam

| Arquivo | Responsabilidade |
|---|---|
| `app/main.py` | Valida os parâmetros HTTP, aplica CORS e atende às rotas de catálogo, detalhe e recomendações. |
| `app/models.py` | Define `Book`, o vínculo `GoodreadsBook` e o formato da resposta `LivroSimilar`. |
| `app/db.py` e `migrations/` | Abrem o SQLite, fornecem sessões e aplicam revisões do Alembic. |
| `app/importar_catalogo.py` | Lê, valida e importa o CSV, preservando IDs de registros já cadastrados. |
| `app/nlp/recomendacoes.py` | Valida e carrega a matriz, normaliza os vetores e calcula o ranking. |

O `Book.id` é o número usado na URL da API. O identificador Goodreads vem da URL original e é a referência comum entre SQLite e metadados. Já o `book_id` do CSV de metadados é a posição do vetor na matriz. Por exemplo, `/books/1/similar` procura o Goodreads associado ao livro interno `1` e só então descobre qual linha da matriz deve comparar.

## 2. Dados usados pela API

A pasta [Data](../Data/) da `main` contém:

| Arquivo | Conteúdo |
|---|---|
| `livros_limpos_pt.csv` | Catálogo com 1.795 livros. Contém as sinopses em português e os gêneros tratados, com os mesmos IDs Goodreads do lote anterior. |
| `livros_metadata.csv` | Mapa de posição na matriz e URL Goodreads para os 1.795 vetores. |
| `embeddings_livros.npy` | Matriz com 1.795 vetores de 384 dimensões, calculados com os textos da versão anterior do catálogo. |

Os [notebooks de limpeza](../Data/Limpeza_de_dado.ipynb) e [de embeddings](../Data/02_embeddings_e_similaridade.ipynb) mostram o processamento original. Os vetores distribuídos continuam associados aos mesmos livros. Traduzir o texto exibido no catálogo não recalcula a matriz.

O Railway serve o catálogo em português a partir de `/data/books.db`. O CSV usado na atualização está em `/data/livros_limpos_pt.csv`. As recomendações usam a matriz e os metadados originais em `/data/nlp`. Esses arquivos ficam no volume persistente entre publicações da API.

## 3. Preparação do ambiente

No Windows, instale o Python 3.12. Abra o PowerShell na raiz do repositório:

```powershell
Set-Location backend
py -3.12 -m venv .venv
& .\.venv\Scripts\python.exe -m pip install --upgrade pip
& .\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
```

`requirements-dev.txt` inclui as dependências de execução e instala as ferramentas de teste. O Railway usa `requirements.txt`. No VS Code, em **Python: Select Interpreter**, selecione `backend/.venv/Scripts/python.exe`.

## 4. Executar a aplicação

A partir de `backend`, configure um banco temporário para experimentar o CSV versionado sem alterar seu catálogo existente:

```powershell
$env:BOOKS_DB_PATH = Join-Path ([System.IO.Path]::GetTempPath()) ("recomendador-" + [guid]::NewGuid() + ".db")
$env:NLP_ARTIFACTS_DIR = (Resolve-Path ../Data).Path
$csv = '../Data/livros_limpos_pt.csv'

& .\.venv\Scripts\python.exe -m app.importar_catalogo $csv
& .\.venv\Scripts\python.exe -m app.importar_catalogo $csv --aplicar
& .\.venv\Scripts\python.exe -m uvicorn app.main:app --reload
```

O primeiro comando do importador valida o CSV e deve informar 1.795 livros. O segundo cria ou atualiza o banco e grava os registros. O terceiro inicia o servidor em `127.0.0.1:8000`. Acesse [Swagger local](http://127.0.0.1:8000/docs) ou rode em outro PowerShell:

```powershell
$api = 'http://127.0.0.1:8000'
Invoke-RestMethod "$api/health"
Invoke-RestMethod "$api/books?offset=0&limit=3"
Invoke-RestMethod "$api/books/1"
Invoke-RestMethod "$api/books/1/similar?limit=3"
```

Num banco novo com o lote validado, `/books/1` abre *The House in the Cerulean Sea*. Seu primeiro resultado esperado é *Somewhere Beyond the Sea*, com cosseno próximo de `0.835`.

### Configuração

| Variável | Padrão local | Para que serve |
|---|---|---|
| `BOOKS_DB_PATH` | `backend/books.db` | Escolhe o arquivo SQLite usado pela API e pelo importador. |
| `NLP_ARTIFACTS_DIR` | `backend/app/nlp` | Pasta com os metadados e a matriz. Aponte para `Data` ao usar os arquivos versionados. |
| `CORS_ORIGINS` | `http://localhost:5173,http://127.0.0.1:5173` | Lista de origens do navegador, separadas por vírgula, sem caminhos nem barra final. |
| `SQL_ECHO` | Desligado | Controla a saída de consultas SQL nos logs. |

Para testar pelo site local, siga o [guia do frontend](../frontend/README.md) e aponte `API_URL` para `http://127.0.0.1:8000`. Alterar `CORS_ORIGINS` substitui a lista padrão.

## 5. Contrato HTTP

| Rota | Comportamento |
|---|---|
| `GET /health` | Responde `{"status":"ok"}` quando o processo atende HTTP. |
| `GET /books?offset=0&limit=20` | Lista por ID crescente. `offset` é a quantidade a pular e `limit` aceita 1 a 100. O padrão é 20. Devolve `[]` quando a página está vazia. |
| `GET /books/{book_id}` | Retorna o livro ou `404` se o ID válido estiver ausente. |
| `GET /books/{book_id}/similar?limit=5` | Retorna itens `{livro, similaridade}` em ordem decrescente. O `limit` aceita 1 a 20. |

Os IDs são inteiros positivos e o `offset` é um inteiro não negativo, sujeitos ao máximo do SQLite. Parâmetros inválidos retornam `422`. A rota de similares retorna `404` para livro inexistente, `[]` se não houver origem mapeada, vetor ou candidatos cadastrados, e `503` se o livro tiver vínculo e os artefatos estiverem ausentes ou inválidos. Por isso, além de `/health`, teste `/books` e `/similar` para conferir todo o serviço.

O JSON de `Book` contém `id`, `titulo`, `autor`, `descricao`, `ano_publicacao`, `genero`, `capa_url`, `nota`, `avaliacoes`, `paginas`, `editora` e `url`. Os campos opcionais podem vir como `null`. `nota` é a média de avaliações do Goodreads e `similaridade` é o cosseno entre vetores, num intervalo de −1 a 1. A nota mede avaliações de leitores. O cosseno mede proximidade entre os textos representados na matriz.

### Como o ranking é calculado

1. A API encontra o ID Goodreads da origem usando o índice único de `goodreadsbook.book_id`.
2. A primeira consulta carrega os artefatos. O código valida o alinhamento das posições e normaliza os vetores. O produto escalar entre vetores de norma 1 resulta no cosseno.
3. O NumPy compara o vetor escolhido com a matriz. A API exclui a origem, consulta os candidatos em lotes e devolve os primeiros livros realmente cadastrados, respeitando a ordem do ranking.

A matriz fica em memória no processo. Reinicie a API após substituir os artefatos. O índice agiliza o acesso aos registros no SQLite. Calcular o ranking ainda envolve comparar o vetor de origem com a matriz inteira.

## 6. SQLite, migrações e reimportação

O Alembic registra a revisão atual em `alembic_version`. A inicialização da API e o importador com `--aplicar` executam revisões pendentes. As migrações criam as tabelas em um banco vazio, acrescentam colunas opcionais em bancos legados e impõem um vínculo Goodreads por livro interno. Para aplicar as revisões manualmente ao banco selecionado:

```powershell
& .\.venv\Scripts\python.exe -m alembic upgrade head
```

O CSV exige `title`, `author`, `description` e `url`. `avg_rating`, `num_ratings`, `pages` e `publisher` viram `nota`, `avaliacoes`, `paginas` e `editora`. O importador valida cada linha, gera um link Goodreads a partir do identificador e aceita contagens inteiras no formato `393.0`.

Ao reaplicar o CSV com `--aplicar`, o importador completa capa, nota, avaliações, páginas, editora e URL quando ainda estão nulas. Ele preserva a descrição, o gênero e os IDs existentes.

Para publicar uma tradução, acrescente `--atualizar-textos` a `--aplicar`. O importador encontra cada livro pelo ID Goodreads e substitui a sinopse e o gênero quando o CSV traz um valor preenchido e diferente. Um gênero vazio preserva o anterior. IDs Goodreads novos geram novos registros. Para um lote destinado apenas à tradução, confira numa cópia do banco que o resultado mostra `Inseridos: 0`. A execução sem `--aplicar` valida apenas o arquivo.

Em 28/11/2026, a atualização no Railway traduziu 1.795 sinopses e alterou 1.493 gêneros. Os 1.795 vínculos e os demais campos coincidiram com o backup. Repetir a importação na cópia de teste resultou em zero alterações.

## 7. Testes

Na pasta `backend`:

```powershell
& .\.venv\Scripts\python.exe -m pytest -q
```

Os testes cobrem paginação, detalhe, CORS, formatos de importação, preservação dos IDs, migração de banco legado, rollback se houver vínculo duplicado e ranking com candidatos ausentes ou empatados. Usam bancos temporários e não exigem o catálogo de produção.

## 8. Publicar a API no Railway

### 8.1. Configurar o serviço existente

O serviço atual usa o repositório `VitorrSan/recomendador-livros`, diretório raiz `/backend`, Python 3.12.10 e healthcheck `/health`. O Uvicorn deve escutar em `0.0.0.0` na porta fornecida pelo Railway:

```sh
python -m uvicorn app.main:app --host 0.0.0.0 --port "${PORT:-8000}"
```

O Railpack executa `/app/.venv/bin/python -m pip install --upgrade pip==26.3` na etapa de build, configurada pela variável de serviço `RAILPACK_BUILD_CMD`. Após o deploy, confira a versão dentro do serviço com `python -m pip --version`.

### 8.2. Guardar banco e artefatos em um volume

Monte o volume em `/data` e configure as variáveis do serviço.

```dotenv
BOOKS_DB_PATH=/data/books.db
NLP_ARTIFACTS_DIR=/data/nlp
CORS_ORIGINS=http://localhost:5173,http://127.0.0.1:5173,https://vitorrsan.github.io
SQL_ECHO=false
```

Antes de alterar o esquema ou os textos de um banco existente, faça uma cópia consistente com `sqlite3.Connection.backup()` e verifique a integridade da cópia com `PRAGMA integrity_check`. O Alembic roda na inicialização, quando o volume está montado.

### 8.3. Enviar o lote validado

Na raiz do repositório, confira o projeto, o ambiente e o serviço com `railway status`. No PowerShell, estes comandos enviam o CSV e mostram o hash em cada ponta. Use a chave já cadastrada na sua conta.

```powershell
$chaveRailway = Join-Path $env:USERPROFILE '.ssh\id_ed25519_entre_livros'
$destinoRailway = 'recomendador-livros-production.up.railway.app@ssh.railway.com'
Get-FileHash .\Data\livros_limpos_pt.csv -Algorithm SHA256
scp -i $chaveRailway .\Data\livros_limpos_pt.csv "${destinoRailway}:/data/livros_limpos_pt.csv"
railway ssh -i $chaveRailway -- sha256sum /data/livros_limpos_pt.csv
```

Compare os hashes antes de importar. Para montar um ambiente novo, envie também `Data/livros_metadata.csv` e `Data/embeddings_livros.npy` para `/data/nlp/`. A tradução dos textos exibidos usa os vetores que já estão no volume de produção. [Guia de SSH e SCP do Railway](https://docs.railway.com/cli/ssh#copy-files-with-scp-and-sftp).

### 8.4. Importar no servidor e conferir a API

Abra o terminal do serviço com `railway ssh -i $chaveRailway`. Em um banco novo, valide o CSV e faça a primeira importação.

```sh
python -m app.importar_catalogo /data/livros_limpos_pt.csv
python -m app.importar_catalogo /data/livros_limpos_pt.csv --aplicar
```

Para um banco já populado, depois do backup e do ensaio descritos na seção 6, execute a importação com a opção de tradução.

```sh
python -m app.importar_catalogo /data/livros_limpos_pt.csv --aplicar --atualizar-textos
```

Confira `/health`, `/books/1` e `/books/1/similar?limit=3` na API publicada. Para este lote, o livro 1 aparece como *Fantasia* e o primeiro similar é *Somewhere Beyond the Sea*. Abra o mesmo livro no GitHub Pages para conferir a sinopse e o link do Goodreads.

A API expõe publicamente o catálogo para leitura. CORS limita quais origens do navegador podem acessar suas respostas e não funciona como autenticação. Guarde o SQLite, os backups, as chaves SSH privadas e qualquer segredo fora do repositório e do pacote publicado. O endereço público da API é uma configuração da interface.
