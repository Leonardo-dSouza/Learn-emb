# Sistema de Busca Semântica de NCM com ChromaDB e Ollama

Este projeto implementa um sistema de busca semântica para códigos NCM (Nomenclatura Comum do Mercosul) utilizando embeddings gerados pelo Ollama e armazenamento vetorial com ChromaDB.

## 📋 Funcionalidades

- Download automático de dados oficiais de NCM
- Geração de embeddings com modelos Ollama
- Armazenamento e consulta vetorial com ChromaDB
- Busca semântica por descrições de produtos
- Interface para visualização de embeddings

## 🚀 Como executar

### Pré-requisitos
- Python 3.8+
- Ollama instalado e executando
- Modelo de embeddings do Ollama (padrão: nomic-embed-text)

### Instalação

1. Clone o repositório:
```bash
git clone <url-do-repositorio>
cd <diretorio-do-projeto>
```

2. Instale as dependências:
```bash
pip install -r requirements.txt
```

3. Configure as variáveis de ambiente (opcional):
```bash
cp .env.example .env
# Edite o .env conforme necessário
```

4. Execute o projeto:
```bash
python main.py
```

## ⚙️ Configuração

As configurações podem ser ajustadas no arquivo `.env`:

```env
# Provider Ollama
OLLAMA_URL=http://localhost:11434/api/embeddings
EMBEDDING_MODEL=nomic-embed-text

# ChromaDB config
CHROMA_COLLECTION=ncm_85

# API NCM
NCM_API_URL=https://portalunico.siscomex.gov.br/classif/api/publico/nomenclatura/download/json

# Arquivo de saída
OUTPUT_CSV=data/ncm_85.csv
```

## 🗂️ Estrutura do Projeto

```
.
├── chroma.db/                 # Diretório do banco ChromaDB
├── config/                    # Configurações do projeto
│   ├── __init__.py
│   └── settings.py           # Variáveis de ambiente
├── data/                     # Dados
│   └── ncm_85.csv            # Dados da NCM (capítulo 85)
├── db/                       # Módulo de banco de dados
│   └── chromadb.py           # Funções do ChromaDB
├── util/                     # Utilitários
│   └── data.py               # Funções de processamento de dados
├── main.py                   # Script principal
└── requirements.txt          # Dependências do projeto
```

## 🔧 Uso

### Busca Semântica
O sistema permite buscar códigos NCM por similaridade semântica:
```python
results = search_in_collection(collection, "Capacitores", 3)
```

### Visualização de Embeddings
Para debug e análise, é possível visualizar os embeddings gerados:
```python
show_full_embeddings(limit=3)
```

## 📊 Dados

Os dados são obtidos automaticamente da API oficial do Siscomex e filtrados para o capítulo 85 (máquinas, aparelhos e material elétrico).

## 🛠️ Tecnologias Utilizadas

- **ChromaDB**: Banco de dados vetorial
- **Ollama**: Geração de embeddings
- **Python 3.8+**: Linguagem principal
- **Pandas**: Processamento de dados
- **Requests**: Comunicação com APIs

## 📝 Notas

- Certifique-se de que o Ollama está executando antes de rodar o projeto
- A primeira execução pode demorar devido ao download dos dados e geração dos embeddings
- O banco de dados Chroma é persistido localmente para execuções futuras

## 📄 Licença

Este projeto é destinado para fins educacionais e de demonstração. Verifique os termos de uso da API do Siscomex para uso em produção.