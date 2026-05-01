Pipeline de Dados com IoT
📌 Descrição
Este projeto tem como objetivo construir um pipeline de dados para processar leituras de temperatura de dispositivos IoT, armazenando em PostgreSQL e visualizando através de um dashboard interativo.
🚀 Tecnologias utilizadas
·	Python
·	PostgreSQL
·	Pandas
·	SQLAlchemy
·	Streamlit
·	Plotly
⚙️ Etapas do Projeto
1.	Coleta de dados (CSV)
2.	Processamento com Python
3.	Armazenamento no PostgreSQL
4.	Criação de Views SQL
5.	Visualização com Streamlit
🧱 Estrutura
iot-pipeline/
·	data/
·	load_data.py
·	dashboard.py
▶️ Como executar
1. Instalar dependências
pip install pandas psycopg2-binary sqlalchemy streamlit plotly
2. Executar carga de dados
python load_data.py
3. Executar dashboard
python -m streamlit run dashboard.py
🧠 Views criadas
1. Média por dispositivo
Calcula a média de temperatura por dispositivo IoT
2. Leituras por hora
Mostra a quantidade de leituras ao longo do dia
3. Máx e mín por dia
Apresenta a variação diária de temperatura
📊 Insights
·	Distribuição uniforme das leituras ao longo do dia
·	Diferença de temperatura entre dispositivos
·	Estabilidade térmica ao longo do tempo
📁 Dataset
Gerado para fins acadêmicos baseado em leituras IoT
