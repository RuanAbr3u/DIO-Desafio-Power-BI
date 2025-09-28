# 💼 Desafio de Projeto – Power BI Analyst

## 📌 Visão Geral

Este projeto faz parte do Módulo 3 do curso **Power BI Analyst** e tem como objetivo aplicar conhecimentos de **modelagem de dados**, **integração com MySQL na Azure**, e **visualização com Power BI**. A proposta é transformar dados brutos em insights estratégicos para análise corporativa.

## 🗂️ Estrutura do Projeto

📁 `Desafio de Projeto`  
├── 📁 `BD - Banco de dados`  
│   ├── `script_bd_company.sql` – Criação da base de dados  
│   └── `insercao_de_dados_e_consultas_sql.sql` – Inserção de dados e consultas  

## 🛠️ Tecnologias Utilizadas

- **MySQL Azure** – Hospedagem e gerenciamento do banco de dados  
- **Power BI** – Conexão, transformação e visualização dos dados  
- **MySQL Workbench** – Interface para execução de scripts e queries  
- **GitHub** – Versionamento e compartilhamento do projeto  

## 🔄 Etapas Realizadas

### 1. Criação da Base de Dados
- Instância MySQL criada na Azure  
- Execução do script `script_bd_company.sql` para estruturação das tabelas  

### 2. Inserção e Consulta de Dados
- População das tabelas com `insercao_de_dados_e_queries_sql.sql`  
- Consultas para validação e análise inicial  

### 3. Integração com Power BI
- Conexão direta com o banco MySQL Azure  
- Transformações no Power Query:
  - Conversão de tipos  
  - Junção de tabelas (`employee`, `department`, `dependent`)  
  - Criação de colunas calculadas  
  - Tratamento de valores nulos  

### 4. Modelagem Estrela
- Tabela fato: salários e colaboradores  
- Tabelas dimensão: departamentos, gerentes, localização  

### 5. Visualizações Criadas
- 📊 Salário por departamento  
- 👩‍💼 Distribuição por sexo  
- 🌍 Mapa de localização  
- 📈 Comparativo de salários (máximo, mínimo, média)  
- 📌 Número de colaboradores  

## 📷 Exemplo de Dashboard

> O dashboard final apresenta uma visão consolidada dos dados da empresa, com gráficos interativos e KPIs que facilitam a tomada de decisão.
![Dashboard Power BI](Imagens\Dashboard_000.png)


## 📎 Referência

Este projeto foi baseado no repositório público da [Juliana Zanelatto](https://github.com/julianazanelatto/power_bi_analyst), disponível [aqui](https://github.com/julianazanelatto/power_bi_analyst/tree/main/M%C3%B3dulo%203/Desafio%20de%20Projeto).
