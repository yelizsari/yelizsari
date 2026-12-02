### Hi, I'm Yeliz 👋

Data scientist and analyst with five years in retail and logistics. I've built two data warehouses from scratch, each time moving the company's data from Oracle to AWS and rebuilding every table with SQL stored procedures. In fashion retail I worked on CRM and e-commerce analytics, customer and campaign analysis and churn prediction; in logistics, on delivery performance and automated reporting. Lately I've been building LLM applications with retrieval, tool use and human review.

**Tools:** SQL and stored procedures · Python · Oracle · AWS (Redshift, Glue, Lambda, Athena) · GCP (BigQuery, Looker) · dbt · DuckDB · Airflow · Claude API and MCP

**Featured projects**

- [**retail-onboarding-agent**](https://github.com/yelizsari/retail-onboarding-agent): Human-in-the-loop agent that maps messy retailer sales exports onto a canonical schema, runs data-quality rules and writes the onboarding report. Heuristic and Claude mappers with pydantic validation, an MCP server for review inside Claude, and an eval on public and simulated data (0 silent errors in 170 columns).
- [**retail-data-platform**](https://github.com/yelizsari/retail-data-platform): Retail data warehouse built from scratch with DuckDB and dbt. Layered staging → core → marts models (SCD2, incremental), 120 data quality tests, an Airflow DAG and CI.
- [**retail-churn-model**](https://github.com/yelizsari/retail-churn-model): End-to-end churn project for a multi-brand fashion retailer. Synthetic data simulator (~8M transactions), BG/NBD and LightGBM, calibration and SHAP, campaign targeting, A/B test and uplift.
- [**rag-asistan**](https://github.com/yelizsari/rag-asistan): Claude-based customer assistant. BM25 retrieval with a measured eval set plus tool use (order lookup, return eligibility, shipping cost), tested and running in CI.

<sub>🇹🇷 Perakende ve lojistikte beş yıllık veri bilimi ve analitik deneyimi. İki kez sıfırdan veri ambarı (Oracle → AWS), müşteri analitiği ve LLM uygulamaları.</sub>
