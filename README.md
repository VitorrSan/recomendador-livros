# Recomendador Semântico de Livros

Escolha um livro e descubra outras obras de conteúdo semelhante. Este projeto acadêmico de Álgebra Linear e Processamento de Linguagem Natural usa o cosseno entre vetores para ordenar os livros de um catálogo de **1.795 títulos**. O site e a API estão publicados. [Abrir o catálogo](https://vitorrsan.github.io/recomendador-livros/) · [Explorar a API no Swagger](https://recomendador-livros-production.up.railway.app/docs)

## Experimente com um livro

1. Na busca do site, digite *Cerulean* ou o sobrenome do autor, *Klune*. As sugestões procuram títulos e autores do catálogo.
2. Abra o livro. O detalhe mostra o gênero *Fantasia*, a sinopse em português e a nota **4,36** dada pelos leitores do Goodreads. Páginas, editora e link para a fonte também aparecem quando disponíveis. [Ver o livro](https://vitorrsan.github.io/recomendador-livros/#livro-1)
3. Veja as recomendações abaixo da sinopse. *Somewhere Beyond the Sea* aparece primeiro com similaridade **0,83496**. A interface arredonda o valor para **83%**. Essa porcentagem expressa a proximidade dos vetores. A nota do Goodreads vem de avaliações de leitores. [Consultar os três primeiros resultados em JSON](https://recomendador-livros-production.up.railway.app/books/1/similar?limit=3)

Na página inicial, **Mais populares** ordena os livros pela quantidade de avaliações. **Mais bem avaliados** ordena pela nota média e usa a quantidade de votos para reduzir o destaque de títulos com poucas avaliações.

## Como a recomendação funciona

O notebook combina título, autor, gênero e descrição de cada livro. O modelo `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` transforma esse texto em um vetor de 384 números, o *embedding*. Os vetores distribuídos foram gerados com os textos originais. As traduções em português ficam no catálogo de exibição. [Notebook de embeddings](Data/02_embeddings_e_similaridade.ipynb)

Ao receber `GET /books/1/similar`, a API localiza o ID Goodreads associado ao livro 1. Esse vínculo indica qual linha da matriz representa a obra. A API normaliza os vetores e calcula o produto escalar entre o vetor escolhido e os demais. Para vetores de norma 1, esse produto é a similaridade do cosseno.

$$
\cos(\theta) = \frac{a \cdot b}{\lVert a\rVert\,\lVert b\rVert}
$$

A API percorre os candidatos por cosseno decrescente, pula o próprio livro e busca os detalhes no SQLite. Ao abrir o próximo livro, o navegador usa o ID interno retornado pela API.

## Estrutura e responsabilidades

| Parte e integrante | Responsabilidade | Onde encontrar |
|---|---|---|
| Frontend · Lucas Rodrigues ([@LucasRodrigues-Tech](https://github.com/LucasRodrigues-Tech)) | Catálogo, busca por título ou autor, acessibilidade por teclado e navegação pelos similares. HTML, CSS e JavaScript no GitHub Pages. | [Interface e instruções locais](frontend/README.md) |
| Dados e PLN · [@Amaraldaora13](https://github.com/Amaraldaora13) | Preparação do catálogo, representação textual e exportação do lote de vetores e metadados. | [Arquivos do lote](Data/) · [Notebook de limpeza](Data/Limpeza_de_dado.ipynb) |
| Backend e integração · Vitor Alexandre ([@VitorrSan](https://github.com/VitorrSan)) | API FastAPI, persistência com SQLModel e SQLite, migrações com Alembic, importação por ID Goodreads e consulta de recomendações com NumPy. A API roda no Railway com volume persistente. | [Guia do backend](backend/README.md) |

O lote usado pela aplicação está versionado em `Data/`. Use os três arquivos juntos para reproduzir a demonstração.

| Arquivo | Conteúdo |
|---|---|
| `livros_limpos_pt.csv` | Livros para importar no SQLite, com sinopses em português, gêneros e metadados do Goodreads. |
| `livros_metadata.csv` | Correspondência entre a posição de cada vetor e a URL de origem do livro. |
| `embeddings_livros.npy` | Matriz de 1.795 linhas e 384 colunas usada pelo ranking. |

## Executar e testar

**Para abrir a interface no computador** com a API publicada, execute na raiz do repositório e acesse [a página local](http://127.0.0.1:5173).

```powershell
py -m http.server 5173 --bind 127.0.0.1 --directory frontend
```

**Para reproduzir o backend** com Python 3.12, siga as seções 3 e 4 do guia. Elas criam o ambiente, apontam para os vetores em `Data/`, importam o CSV em um SQLite temporário e iniciam a API local. [Preparar o ambiente](backend/README.md#3-preparação-do-ambiente) · [Executar a aplicação](backend/README.md#4-executar-a-aplicação)

Depois de instalar as dependências de desenvolvimento do backend, rode as duas suítes a partir da raiz. O teste de JavaScript usa o executor nativo do Node.js. O workflow da interface usa Node.js 24.

```powershell
Push-Location backend
& .\.venv\Scripts\python.exe -m pytest -q
Pop-Location
node --test frontend/tests/integracao.test.cjs
```

| Consulta da API | O que verificar |
|---|---|
| `GET /health` | O processo responde com `{"status":"ok"}`. |
| `GET /books?offset=0&limit=3` | Os primeiros três livros em ordem de ID. A API aceita até 100 por página. |
| `GET /books/1` | Sinopse, gênero, capa, nota, avaliações, páginas, editora e URL da obra, conforme disponíveis. |
| `GET /books/1/similar?limit=3` | Três pares de livro e similaridade, em ordem decrescente. |

## Alcance e limitações

- **Qualidade do ranking.** O exemplo acima permite reproduzir o cálculo. Para avaliar a relevância, falta julgar os primeiros resultados para um conjunto variado de livros e registrar essa avaliação.
- **Reprodução dos dados.** A demonstração funciona com o lote distribuído. Para regenerá-lo do zero, o notebook de limpeza ainda exige conciliar nomes de colunas e documentar a tradução integral do CSV. O notebook de embeddings exporta a matriz antes de uma célula final que chama uma função de carrinho ausente.
- **Crescimento do catálogo.** A API oferece paginação. O navegador ainda baixa todas as páginas para montar as fileiras e pesquisar localmente. O backend compara cada livro consultado com a matriz inteira.
- **Escopo da entrega.** A recomendação parte de um livro escolhido. Busca semântica por uma descrição livre, perfis, favoritos e personalização são propostas de evolução.

A interface pública distribui cinco arquivos estáticos. O catálogo bibliográfico e os vetores estão no repositório. O SQLite de produção e seus backups ficam no volume do Railway. O fluxo de desenvolvimento do grupo usa branches e Pull Requests para revisão antes do merge.
