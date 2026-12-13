# Tech Challenge Fase 4 — Voice of Customer Intelligence com RAG

Camada de Engenharia de Dados, Embeddings, Banco Vetorial e validação de recuperação (Pessoa 1).

## Conteúdo

O arquivo [`techchallenge-fase4-source.zip`](techchallenge-fase4-source.zip) contém o projeto completo desta camada com a estrutura de pastas e os arquivos de código, documentação e validação. Baixe e extraia o ZIP para trabalhar com o projeto.

## O que o projeto faz

- Prepara e enriquece avaliações do Brazilian E-Commerce Public Dataset by Olist.
- Gera embeddings com `paraphrase-multilingual-MiniLM-L12-v2` e persiste documentos em ChromaDB.
- Mantém `review_id` como identificador do documento e adiciona metadados para filtros.
- Documenta a validação da recuperação semântica.

## Dados e artefatos gerados

Os arquivos do dataset, os dados processados e o banco vetorial local não são publicados neste repositório. Coloque os arquivos públicos do Olist em `data/raw/` e siga as instruções em `docs/README_dados_vetorizacao.md`.

## Contrato do índice

- ChromaDB local: `data/vectorstore/chroma_db`
- Collection: `olist_reviews`
- Similaridade: cosseno
- ID do documento: `review_id`

Veja `docs/retrieval_validation_report.md` no pacote fonte para os resultados registrados.
