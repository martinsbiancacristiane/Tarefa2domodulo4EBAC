📄 Descrição do Projeto
Este projeto realiza a análise exploratória dos dados de vacinação contra a COVID-19 para o estado do Acre (AC), extraídos do Sistema de Informação do Programa Nacional de Imunizações (SIPNI). O objetivo é processar os dados brutos e gerar métricas essenciais, com foco especial na população menor de 18 anos.

O código-fonte principal para esta análise está no notebook Mod04_Tarefa_aula_03_a_05_(base).ipynb (ou o nome do seu notebook).

📊 Resultados e Métricas Chave
O script de análise executa os seguintes cálculos e transformações:

Total de Registros: Contagem total de doses aplicadas na base.

Pacientes Únicos: Contagem de indivíduos distintos (paciente_id).

Primeiras Doses: Contagem de pacientes únicos que receberam a primeira dose.

Foco Pediátrico: Contagem de pacientes únicos com menos de 18 anos vacinados.

Estabelecimentos: Número total de unidades de saúde (CNES) ativas na campanha.

Entrega Final (Tabela Consolidada)
O produto final do script é o arquivo CSV: estabelecimentos_vacinacao_menores_AC.csv.

Este arquivo consolida e lista todos os estabelecimentos de saúde que aplicaram vacinas em menores de 18 anos no Acre, apresentando a contagem total de doses (Qt_Vacinas_Menores_18) por cada unidade.

🛠️ Tecnologias Utilizadas
Python: Linguagem de programação principal.

Pandas: Biblioteca fundamental para manipulação e análise dos DataFrames.

📁 Estrutura do Repositório
.
├── registros de vacinacao covid ACRE (1).csv  <-- Fonte de dados original
├── estabelecimentos_vacinacao_menores_AC.csv  <-- Arquivo de saída final
└── Mod04_Tarefa_aula_03_a_05_(base).ipynb    <-- Notebook com o código de análise
