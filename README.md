# Pipeline Clima

Um pipeline ETL (Extract, Transform, Load) para coletar e processar dados de clima de São Paulo usando Apache Airflow.

## 📋 Descrição

Este projeto coleta dados climáticos em tempo real de São Paulo através da API OpenWeatherMap, transforma os dados e os armazena em um banco de dados PostgreSQL. O pipeline é orquestrado automaticamente pelo Apache Airflow, sendo executado a cada hora.

## 🏗️ Arquitetura

### Etapas do Pipeline (ETL)

1. **Extract (Extração)**: Busca dados de clima da API OpenWeatherMap
2. **Transform (Transformação)**: Processa e formata os dados coletados
3. **Load (Carregamento)**: Salva os dados no banco PostgreSQL

### Tecnologias Utilizadas

- **Apache Airflow**: Orquestração do pipeline
- **Python 3.12+**: Linguagem principal
- **PostgreSQL**: Banco de dados
- **pandas**: Processamento de dados
- **requests**: Requisições HTTP
- **Docker**: Containerização da aplicação

## 🚀 Como Executar

### Pré-requisitos

- Docker e Docker Compose instalados
- Chave de API do OpenWeatherMap (obter em https://openweathermap.org/api)

### Instalação

1. Clone ou configure o projeto no seu ambiente
2. Configure as variáveis de ambiente no arquivo `.env`:
   ```
   API_KEY=sua_chave_aqui
   ```

3. Inicie os serviços com Docker Compose:
   ```bash
   docker-compose up -d
   ```

4. Acesse o Airflow em: `http://localhost:8080`

## 📁 Estrutura do Projeto

```
pipeline_clima/
├── dags/                    # DAGs do Airflow
│   └── weather_dag.py      # Pipeline principal
├── src/                     # Código-fonte
│   ├── extract_data.py     # Função de extração
│   ├── transform_data.py   # Função de transformação
│   └── load_data.py        # Função de carregamento
├── config/                  # Configurações
│   └── airflow.cfg         # Config do Airflow
├── data/                    # Dados
│   └── weather_data.json   # Dados brutos coletados
├── logs/                    # Logs de execução
├── docker-compose.yaml     # Configuração Docker
├── pyproject.toml          # Dependências do projeto
└── README.md               # Este arquivo
```

## ⏰ Agendamento

O pipeline é executado automaticamente a cada hora (`0 */1 * * *`) e coleta dados climáticos de São Paulo.

## 📊 Dados Coletados

- Temperatura
- Umidade
- Pressão
- Velocidade do vento
- Condições climáticas
- E outros dados fornecidos pela API OpenWeatherMap

## 🔧 Dependências Principais

- pandas (>=3.0.1)
- requests (>=2.32.5)
- python-dotenv (>=1.2.2)
- sqlalchemy (>=2.0.48)
- psycopg2-binary (>=2.9.11)

## 📝 Notas

- Os dados são salvos temporariamente em formato Parquet durante o processamento
- O banco de dados armazena os dados na tabela `sp_weather`
- O Airflow gerencia retentativas automáticas em caso de falha

## 📧 Contato

Desenvolvido como projeto de pipeline de dados.
