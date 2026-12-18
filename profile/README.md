# Situs Data

> **Spatial Intelligence & Predictive Analytics**  
> Inteligência espacial auditável e modelos preditivos para decisões urbanas e imobiliárias (**GovTech** & **PropTech / B2B**).

---

### Quem Somos

A **Situs Data** (*situs*, do latim *lugar/posição*) transforma dados públicos territoriais em **analytics espacial reprodutível** e **modelagem preditiva**. Nosso foco é apoiar gestores públicos, urbanistas, pesquisadores e o mercado imobiliário/corporativo com transparência estatística, linhagem de dados e rigor metodológico.

---

### Origem do Projeto

O projeto nasce da participação do fundador — selecionado entre os **15 talentos de Santa Catarina** — na imersão presencial do programa **SCTEC** no polo de inovação de Florianópolis (**Sapiens Parque, FIESC e ACATE**), conforme noticiado pelo [De Olho na Ilha](https://www.deolhonailha.com.br/florianopolis/noticias/sctec-15-talentos-imersao-presencial-polo-inovacao-florianopolis-sapiens-acate/). A programação contou com a participação de lideranças do ecossistema, incluindo o secretário de Estado da Ciência, Tecnologia e Inovação, **Fábio Wagner Pinto**, e o cofundador e conselheiro da Softplan e vice-presidente de Talentos da ACATE, **Moacir Marafon**.

---

### Nosso Primeiro Projeto de Vitrine

#### **Situs Corridor: SC-401** (`Florianópolis / SC`)
* **Visão / Tese de Longo Prazo:** *"Modelagem Preditiva Espaço-Temporal da Gentrificação Tecnológica e Pressão sobre a Infraestrutura Viária e Habitacional no Corredor Norte de Florianópolis (Eixo SC-401)"*.
* **O que já está construído (Fases 1 e 2):**
  * Pipeline reprodutível em **PostgreSQL 17 + PostGIS 3.5** (`EPSG:31982`) com isolamento lógico (`raw_data`, `geo_core`, `analytics_eda`).
  * Auditoria e rastreabilidade de lotes via hash `SHA-256`.
  * Análise Exploratória de Dados Espaciais (**AEDE**): estatísticas descritivas por bairro/buffer, **I de Moran Global** e indicadores locais (**LISA**).
  * Análise de sensibilidade de escala (**MAUP** — setores censitários vs. grade regular).
  * Modelo *baseline* de alvo único (`trips_within_500m`) avaliado com **validação cruzada em blocos espaciais**.
  * Painel interativo em **Streamlit** para exploração dos indicadores.

---

### Princípios Metodológicos (*Guardrails*)

* **SRID Canônico (`EPSG:31982`):** cálculos de área e distância em metros (`SIRGAS 2000 / UTM zone 22S`).
* **Auditoria e Proveniência:** nenhum dado entra na camada analítica sem inspeção prévia e registro no manifesto (`SHA-256`).
* **Associação ≠ Causalidade:** resultados exploratórios e *baselines* não implicam inferência causal prematura.
* **Privacidade (LGPD):** bases públicas trabalhistas (RAIS / Novo CAGED) permanecem estritamente agregadas e não identificadas (`is_identified = FALSE`).
* **Transparência sobre Fontes:** dados **GTFS** representam oferta horária programada (`feed_version`), não tráfego observado em tempo real.
* **Sensibilidade de Escala (MAUP):** redistribuições espaciais documentam explicitamente a hipótese de uniformidade intrassetorial.

---

### Stack Técnica

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-336791?style=flat-square&logo=postgresql&logoColor=white)
![PostGIS](https://img.shields.io/badge/PostGIS-3.5-2C8EBB?style=flat-square)
![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Prototype-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Pytest](https://img.shields.io/badge/Testing-pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

* **Engenharia & Banco Espacial:** PostgreSQL 17, PostGIS 3.5, SQL, GeoPandas, Shapely, SQLAlchemy.
* **CLI & Qualidade:** Typer, Pydantic, pytest, `uv`.
* **Visualização:** Streamlit.

---

### Frentes de Atuação

* **Situs Gov (`GovTech`):** planejamento urbano, acessibilidade por transporte coletivo (GTFS), priorização de infraestrutura e suporte técnico a políticas públicas.
* **Situs Market (`PropTech / B2B`):** inteligência de localização, análise multiescala e suporte analítico para incorporadoras, fundos e negócios orientados a território.

---

<p align="center">
  <b>Situs Data</b> — <i>Dados territoriais auditáveis e analytics preditivo.</i><br>
  Florianópolis, Santa Catarina, Brasil
</p>
