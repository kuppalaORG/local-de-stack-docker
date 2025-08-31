# local-de-stack-docker

This repository provides a fully containerized, production-like local Data Engineering environment built with Docker Compose. It includes all essential components for batch data processing and analysis:
	•	HDFS + Hadoop (for distributed storage and resource management)
	•	Hive + PostgreSQL Metastore (for SQL-on-Hadoop support with schema persistence)
	•	Apache Spark (for distributed data processing)
	•	Hue UI (for interactive Hive queries and table management)
	•	JupyterLab (with PySpark and data engineering notebooks)

All services are pre-wired, volumes are persisted, and no local installation is required—perfect for learning, experimenting, and building projects.
