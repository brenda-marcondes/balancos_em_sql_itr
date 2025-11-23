# Extração e Importação de Demonstrações Financeiras para Banco de Dados SQL

Este projeto automatiza a extração, organização e armazenamento de dados financeiros provenientes de arquivos Excel compactados em arquivos ZIP. Ele é ideal para quem precisa integrar dados financeiros em bancos de dados para análises e relatórios estruturados.

## Funcionalidades

- **Extração automática** de arquivos ZIP do diretório atual.
- **Leitura e processamento** de arquivos Excel (`.xlsx`), acessando todas as abas (sheets).
- **Concatenação das abas relevantes** dos demonstrativos financeiros:
  - Balanço Patrimonial
  - Demonstração do Resultado do Exercício (DRE)
  - Fluxo de Caixa
- **Criação dinâmica de bancos de dados MySQL** baseados na data extraída do arquivo.
- **Armazenamento dos dados organizados em tabelas SQL**, facilitando consultas futuras.

## Tecnologias Utilizadas

- Python
  - pandas
  - sqlalchemy
  - zipfile
  - os
- MySQL (via SQLAlchemy e PyMySQL)

## Como Usar

1. Coloque os arquivos ZIP contendo os arquivos Excel na mesma pasta do script.
2. Configure o acesso ao MySQL no script (usuário, host, senha).
3. Execute o script Python para extrair, processar e carregar os dados no banco MySQL.
4. As tabelas criadas serão: `balanco`, `dre` e `fluxo`, dentro de um banco nomeado pela data do demonstrativo.

## Estrutura do Código

- Extração dos arquivos ZIP.
- Leitura dos arquivos Excel e carregamento das abas em DataFrames.
- Concatenar abas específicas para cada tipo de demonstrativo.
- Criar banco de dados com base na data do arquivo.
- Criar engine SQLAlchemy para conexão com o banco.
- Salvar DataFrames como tabelas SQL no banco criado.

## Pré-requisitos

- Python 3.x
- Pacotes Python: pandas, sqlalchemy, pymysql
- MySQL instalado e em execução
- Usuário MySQL com permissões para criar bancos e tabelas

## Exemplo de Comando para Rodar

```bash
python seu_script.py
