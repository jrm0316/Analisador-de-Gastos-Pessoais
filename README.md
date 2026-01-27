Sobre o projeto
- Este projeto é um sistema em Python para registro, armazenamento e análise de gastos pessoais.
- Ele permite inserir despesas manualmente ou via arquivos CSV, armazenar os dados em um banco SQLite e gerar relatórios financeiros.
- Além disso, o sistema integra um modelo de linguagem (ChatGPT) para realizar análises interpretativas sobre os dados já processados, fornecendo insights financeiros e recomendações em linguagem natural.
- A IA não substitui regras de negócio nem cálculos, atuando apenas como camada de análise sobre dados estruturados.

Funcionalidades
- Criação automática de banco de dados SQLite
- Inserção de despesas manualmente via terminal
- Importação de despesas a partir de arquivos CSV (com detecção automática de delimitador)
- Persistência de dados em banco relacional
- Filtros por mês e ano para visualização de despesas
- Cálculo de totais diretamente no backend
- Análise de gastos com auxílio do ChatGPT, incluindo:
- total por categoria
- médias mensais
- maior e menor despesa
- insights e recomendações financeiras

Tecnologias utilizadas
- Python
- SQLite3
- Pandas
- CSV / File I/O
- OpenAI API (ChatGPT)
- Programação estruturada e modular
- Terminal / CLI

Como executar o projeto
1. Clone o repositório
  git clone https://github.com/jrm0316/Analisador-de-Gastos-Pessoais.git
  cd nome-do-repositorio

2. Crie e ative um ambiente virtual (opcional, mas recomendado)
  python -m venv .venv
  source .venv/bin/activate  # Linux/Mac
  .venv\Scripts\activate     # Windows

3. Instale as dependências
  pip install pandas openai

4. Configure sua chave da OpenAI
No código, substitua:

openai.api_key = "SUA_CHAVE_AQUI"

Ou utilize variável de ambiente para maior segurança.

5. Execute o sistema
python main.py

Fluxo de funcionamento
Entrada (Manual / CSV)
        ↓
Processamento em Python
        ↓
Persistência no SQLite
        ↓
Consultas e cálculos backend
        ↓
IA analisa os dados prontos

Aprendizados com o projeto
- Manipulação de arquivos CSV em diferentes formatos
- Criação e uso de banco de dados SQLite em Python
- Escrita de queries dinâmicas com filtros
- Organização de um sistema CLI
- Integração prática com um LLM em um cenário real
- Uso responsável de IA como camada de interpretação
- Separação clara entre lógica de negócio e IA
