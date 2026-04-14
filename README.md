1. Subir Kafka
docker compose up -d

2. Criar ambiente Python
python -m venv .venv
.venv\Scripts\activate

3. Instalar dependências
pip install -r requirements.txt

4. Executar pipeline
python producer.py           # Terminal 1
python consumer_bronze.py    # Terminal 2
python silver_iceberg.py     # Terminal 3 (após producer/consumer)
python gold_brazil.py        # Terminal 3 (após silver)

5. Rodar testes
python -m pytest tests/ -v