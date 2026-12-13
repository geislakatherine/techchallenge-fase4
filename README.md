# Tech Challenge Fase 4 — Voice of Customer Intelligence com RAG

Camada de Engenharia de Dados, Embeddings, Banco Vetorial e validação de recuperação (Pessoa 1).

## Conteúdo

O arquivo [`techchallenge-fase4-source.zip`](techchallenge-fase4-source.zip) contém o código, a estrutura do projeto, a documentação e o relatório de validação da Pessoa 1. Baixe e extraia para trabalhar com o projeto.

## Banco vetorial pronto para integração

O snapshot do ChromaDB está disponível em [Releases — v1.0.0](https://github.com/geislakatherine/techchallenge-fase4/releases/tag/v1.0.0) como `chroma_db.zip` (aprox. 144 MB). Baixe o arquivo e extraia a pasta `chroma_db` para `data/vectorstore/`, mantendo o caminho final `data/vectorstore/chroma_db`. A coleção é `olist_reviews` e contém 40.348 avaliações.

O índice usa cosseno, IDs `review_id` e o modelo `paraphrase-multilingual-MiniLM-L12-v2`. Instale as dependências de `requirements.txt`; o Sentence Transformers pode baixar o modelo na primeira execução.

## Dados e reconstrução

Os CSVs públicos do Olist e os dados processados não estão incluídos. Para reconstruir o índice a partir dos CSVs, coloque-os em `data/raw/` e siga `docs/README_dados_vetorizacao.md` dentro do pacote fonte.

## O que o projeto faz

- Prepara e enriquece avaliações do Brazilian E-Commerce Public Dataset by Olist.
- Gera embeddings com `paraphrase-multilingual-MiniLM-L12-v2` e persiste documentos em ChromaDB.
- Mantém `review_id` como identificador do documento e adiciona metadados para filtros.
- Documenta a validação da recuperação semântica.

## Contrato do índice

- ChromaDB local: `data/vectorstore/chroma_db`
- Collection: `olist_reviews`
- Similaridade: cosseno
- ID do documento: `review_id`

Veja `docs/retrieval_validation_report.md` no pacote fonte para os resultados registrados.
