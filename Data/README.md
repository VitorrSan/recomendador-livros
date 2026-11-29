# Dados do catálogo e da recomendação

Esta pasta guarda o lote usado pelo site e pela API, junto com os notebooks que o produziram. Os três arquivos de dados formam uma mesma exportação e devem ser usados juntos.

| Arquivo | Uso |
|---|---|
| `livros_limpos_pt.csv` | Catálogo importado para o SQLite: título, autor, capa, nota, avaliações, páginas, editora, link do Goodreads e sinopse e gênero em português. |
| `livros_metadata.csv` | Liga cada posição da matriz ao identificador Goodreads extraído da URL. |
| `embeddings_livros.npy` | Matriz de 1.795 vetores com 384 dimensões, usada para calcular a similaridade do cosseno. |

O [notebook de limpeza](Limpeza_de_dado.ipynb) prepara o catálogo a partir da base Goodreads. O [notebook de embeddings](02_embeddings_e_similaridade.ipynb) lê esse catálogo e exporta os metadados e a matriz juntos. A coluna `book_id` dos metadados indica a posição na matriz. O backend usa o ID Goodreads para localizar o livro no SQLite e devolver o ID interno da API.

Os vetores foram gerados com os textos originais do Goodreads, em inglês. Depois, as sinopses e os gêneros do catálogo foram traduzidos para português, apenas para exibição. A tradução não altera a matriz nem as recomendações, porque o vínculo entre livro e vetor é feito pelo ID Goodreads.

## Conferir o lote validado

O lote validado tem 1.795 registros nos dois CSVs e uma matriz de 1.795 vetores com 384 dimensões. Na raiz do repositório, confira o SHA256 dos arquivos no PowerShell.

```powershell
Get-FileHash -LiteralPath .\Data\livros_limpos_pt.csv, .\Data\livros_metadata.csv, .\Data\embeddings_livros.npy -Algorithm SHA256
```

| Arquivo | SHA256 do lote validado |
|---|---|
| `livros_limpos_pt.csv` | `d677ec2f85db374d33331e94f68f5d0c225d8658872010a8d4856b448c23c886` |
| `livros_metadata.csv` | `b3735ad39a735e19903cb709390c6f934e860d272c391f00779c8e27f2280903` |
| `embeddings_livros.npy` | `dd36c4f3559bcafe068c8dc6e7dde7c7c5e5a9da9dbdf53626a81a3a7b4315d3` |

Para usar estes arquivos, siga a [execução local do backend](../backend/README.md#4-executar-a-aplicação). Ela aponta `NLP_ARTIFACTS_DIR` para esta pasta e importa o `livros_limpos_pt.csv` em um SQLite novo.

Para atualizar sinopse e gênero de livros já cadastrados em um banco existente, importe com `--aplicar --atualizar-textos`. Sem essa opção, a reimportação só preenche campos vazios e preserva os IDs.

## Regeneração no Colab

O notebook de limpeza usa nomes de colunas em inglês na exportação. Em uma sessão limpa, preserve esses nomes ao executar as células de limpeza, pois uma célula exploratória anterior os renomeia. No notebook de embeddings, a exportação ocorre antes da célula de carrinho, que ainda depende de uma função ausente. O lote validado pode ser usado diretamente, sem executar as células do Colab.
