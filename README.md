# Olympic Games Data Lake 🏅

Data Lake local que armazena, processa e estrutura dados provenientes dos Jogos Olímpicos. Este projeto abrange os dados históricos oficiais (1896-2022) e da última edição dos jogos (Paris 2024).

O pipeline de dados (**ETL contido no Jupyter Notebook Orquestrador `build_datalake.ipynb` na raiz do projeto**) obedece as exigências da "Medallion Architecture" e possui a seguinte finalidade:

## 📂 Estrutura das Camadas

### 1. 🟤 Camada Raw (Dados Brutos)
Camada porta de entrada do Data Lake. Contém os arquivos no seu estado puro e em formato nativo `.csv` como extraídos da origem, sendo totalmente imutáveis. Ficam armazenados aqui tanto os arquivos agrupados de medalhas quanto as volumetrias granulares de atletas e eventos.
- **Conteúdo Principal**: `olympics_historico.csv`, `olympics_paris2024.csv`, `Olympic_Athlete_Bio.csv`, `Olympic_Athlete_Event_Results.csv`, `athletes.csv` e `medallists.csv`.

### 2. 🥈 Camada Bronze (Dados Processados e Integrados)
Os dados brutos aqui foram formatados, homogeneizados (padronização das informações de chaves para compatibilizar dados históricos antigos com as atualizações de Paris 2024) e salvos no formato analítico otimizado **Parquet**.
Além da normalização dos arquivos de medalhas, a pipeline consolida o histórico de todos os participantes individuais (Atletas) e as categorias de esportes disputadas (Eventos/Modalidades). Não existem arquivos `.csv` nesta área.
- **Conteúdo Principal**: 
  - `medalhas_1896_2024.parquet`: Agregado final de medalhas.
  - `atletas_por_sexo.parquet`: Dados biográficos com o gênero padronizado.
  - `modalidades_1896_2024.parquet`: Histórico transacional das contribuições e vitórias por esporte.
  - Todos acompanhados de seus respectivos metadados dinâmicos `.json` construídos no momento da gravação.

### 3. 🥇 Camada Gold (Análise e Regras de Negócio)
Camada final voltada aos Analistas de Dados / Usuários Finais para tomada de decisão. Cada pasta contém seu próprio Jupyter Notebook independente, que consome os parquets otimizados da camada Bronze, aplica a regra de negócio e salva a tabela matriz sumarizada (`.csv`), o relatório visual gráfico (`.png`) e um card de metadado (`.json`) descrevendo o dataset de saída garantindo total rastreabilidade.
- **`analise_medalhas/`**: Gera o ranking top 10 das nações mais vitoriosas da história, seu sumário numérico e artefato gráfico.
- **`analise_genero/`**: Focado no tracking histórico do protagonismo feminino através dos anos (comparação Homens x Mulheres), gerando os plotters baseados em edições.
- **`analise_modalidades/`**: Mapeia os esportes mais populares desde o nascimento dos jogos modernos e quais distribuíram a maioria das medalhas. 

## 🛠️ Tecnologias e Artefatos
- Python
- Ecossistema de dados (`pandas`, `pyarrow`, `seaborn`, `matplotlib`)
- Orquestração de pipeline baseada puramente em Jupyter Notebooks.
- Formato colunar Analítico (Parquet) e Metadata Catalog dinâmico estruturado em JSON.

---

> *Para entender a representação sintática e a validação do dicionário dos arquivos `.json` salvos pelo Data Lake, você pode analisar o mapeamento no arquivo `metadata_schema.json` na raiz da pasta.*
